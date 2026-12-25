---
title: 【后端】对象间状态互相影响怎么实现：基于DAG的传播方案拆解
categories: 后端
date: 2026-07-28 14:53:51
tags:
  - 状态传播
  - DAG
  - 拓扑排序
  - 异步执行
  - 后端架构
  - 依赖计算
cover:
---
## 一、问题背景

不同类型的对象之间普遍存在状态依赖。比如类 A 的某个状态变了，会带着它"包含"或"引用"的类 B 的某个状态一起动；类 B 动了又会影响类 C 层级的某个汇总状态；再往上可能还有类 D 级的统计。整个链路一层套一层，纯靠调用方手动维护就是灾难：写新功能时容易漏，改一处逻辑要 grep 半天看哪里有引用，单元测试也覆盖不到所有传播路径。

所以项目里干脆搞了一个通用的状态传播服务：调用方只管触发"我这个状态变了"，剩下的——哪些下游要重算、按什么顺序重算——全部交给框架。

## 二、整体思路

整个传播服务的设计其实就围绕三件事展开：

- 状态之间谁依赖谁，预先算成一张 DAG 缓存下来；
- 计算顺序用 Kahn 拓扑排序保证，被依赖的先算；
- 所有传播任务 FIFO 进入一个单线程 executor，避免读到陈旧值。

伪代码长这样：

```java
// 伪代码：流程一览
void propagateStatusChange(List<PropagationChange> changes) {
    // 1. 提交到单线程串行 executor
    serialExecutor.execute(() -> {
        // 2. 校验 + 构建源节点
        // 3. BFS 收集所有受影响节点
        // 4. Kahn 拓扑排序
        // 5. 按拓扑序逐个重算 + 立即持久化
    });
}
```

下面按执行流程一点点拆。

## 三、用到的数据结构

### （一）传播请求：PropagationChange

描述"哪个对象的哪个状态变成了什么值"，是传播服务的输入。

```java
// 简化示意：描述一次状态变化
public class PropagationChange {
    private String objectId;     // 对象 ID
    private String className;    // 类型标识（类 A / 类 B / ...）
    private String statusName;   // 状态名（可空，表示对象本身变化）
    private String statusValue;  // 新状态值
}
```

注意 `statusName` 是可以为空的：为空时代表"这个对象本身发生了某种变化（但具体哪个状态不重要）"，主要用于触发下游的级联重算。

### （二）传播节点：PropagationNode

在通用图节点基础上扩展了几个业务字段——"我现在是什么状态值""我的上下游边是哪些"。

```java
// 简化示意：传播节点
public class PropagationNode {
    private String id;                // 节点唯一标识：objectId:statusName
    private String objectId;          // 对象 ID
    private String className;         // 类型标识（类 A / 类 B / ...）
    private String statusName;        // 状态名
    private String statusValue;       // 当前状态值（内存态）
    private List<GraphEdge> upstreamEdges;    // 入边
    private List<GraphEdge> downstreamEdges;  // 出边
}
```

`id` 用 `objectId + ":" + statusName` 拼接，确保同一个对象的同一个状态只有一份节点。

### （三）DAG 模板：预计算

状态之间的依赖关系不是每次运行都现算，而是项目启动时（或模板刷新时）就已经算好，缓存到 `TemplateManager` 里。

```java
// 简化示意：状态依赖 DAG 由模板预计算
public class TemplateManager {
    // 给定一个节点（类 A.statusName），返回它的直接下游边
    public List<GraphEdge> getDownstreamEdges(String dagNodeId);
    // 给定类型标识（类 A / 类 B / ...），返回它的状态定义列表
    public ObjectTypeDef findObjectTypeDef(String className);
}
```

这样做的好处是：传播运行时只需查缓存，O(1) 拿到下游，不用每次去解析规则。

## 四、完整执行流程

整个传播过程可以分成 7 步，下面分步看。

### （一）入口层：异步提交

`propagateStatusChange` 本身只做一件事：把任务扔到一个单线程的 `serialExecutor` 里，立刻返回。

```java
// 简化示意：入口层
public void propagateStatusChange(List<PropagationChange> propagationList) {
    // 提交到单线程串行 executor：FIFO 串行执行
    serialExecutor.execute(() -> {
        log.info("开始执行传播任务，参数：{}", toJson(propagationList));
        try {
            doPropagate(propagationList);
        } catch (Exception e) {
            // 异步任务异常不会冒泡到调用方，必须显式记录
            log.error("状态传播失败，propagationList={}", toJson(propagationList), e);
        }
    });
}
```

入口层做的工作不多，但几个选择值得拎出来：

- **FIFO 串行**：多个传播任务按提交顺序排队执行，不会并发。
- **CallerRunsPolicy 背压**：队列满时由调用方线程兜底执行，等于天然背压。
- **异常隔离**：执行线程里的异常不会冒泡到调用方，必须自己 catch + 记日志，不然就静默丢错了。

### （二）参数校验

校验比较朴素：只校验必填项，不做业务校验。

```java
// 简化示意：参数校验
if (propagationList == null || propagationList.isEmpty()) {
    return;
}
for (PropagationChange change : propagationList) {
    if (isEmpty(change.getObjectId())) {
        throw new CommonException("objectId 不能为空");
    }
    if (isEmpty(change.getClassName())) {
        throw new CommonException("className 不能为空");
    }
}
```

`statusName` 和 `statusValue` 是允许空的，前者表示"对象本身变化"，后者表示"清空状态"。

### （三）构建源节点

校验通过后，把每个 `PropagationChange` 包成一个 `PropagationNode`，作为传播的起点。

```java
// 简化示意：构建源节点
nodeCache.clear();  // 清空本轮缓存
List<PropagationNode> sourceNodes = new ArrayList<>();
for (PropagationChange change : propagationList) {
    PropagationNode sourceNode = getOrCreateNode(
        change.getObjectId(),
        change.getClassName(),
        change.getStatusName(),
        change.getStatusValue()
    );
    sourceNodes.add(sourceNode);
}
```

`getOrCreateNode` 内部用 `objectId:statusName` 当 key 做去重，同一个节点的多次出现只创建一次。

### （四）BFS 收集受影响节点

从所有源节点出发，沿着 DAG 往下游 BFS 一遍，把"所有可能被影响到的节点"全部收集起来。

```java
// 简化示意：BFS 收集
Set<PropagationNode> affectedNodes = new LinkedHashSet<>();
Queue<PropagationNode> queue = new LinkedList<>();

// 1. 先把源节点放进去，同时展开它们的下游
for (PropagationNode sourceNode : sourceNodes) {
    expandDownstreamEdges(sourceNode);  // 把下游节点创建出来
    queue.offer(sourceNode);
    affectedNodes.add(sourceNode);
}

// 2. BFS 向下扩散
while (!queue.isEmpty()) {
    PropagationNode current = queue.poll();
    for (PropagationNode downstream : getDirectDownstreamNodes(current)) {
        if (affectedNodes.add(downstream)) {
            queue.offer(downstream);
            expandDownstreamEdges(downstream);  // 继续展开
        }
    }
}
```

`expandDownstreamEdges` 做了三件事：

- 根据 DAG 模板查到当前节点的所有下游边；
- 通过关联关系查到下游对象 ID；
- 把下游节点创建/查出来，挂在 `nodeCache` 里，并建立双向边。

BFS 收集的好处是：**只处理受影响的子图，不遍历整张 DAG**。如果一张图有几万个节点，但本次只触发了一条小链路，那只需要处理这条小链路。

### （五）Kahn 拓扑排序

收集到受影响节点后，需要一个明确的计算顺序——"被依赖的先算，依赖别人的后算"，否则下游算的时候会读到旧值。

```java
// 简化示意：Kahn 拓扑排序
private List<PropagationNode> topologicalSortByKahn(Set<PropagationNode> subgraph) {
    // 1. 计算每个节点的入度（只算子图内的入边）
    Map<String, Integer> inDegree = new HashMap<>();
    for (PropagationNode node : subgraph) {
        int degree = 0;
        for (GraphEdge edge : node.getUpstreamEdges()) {
            PropagationNode upstream = nodeCache.get(edge.getTargetNodeId());
            if (upstream != null && subgraph.contains(upstream)) {
                degree++;
            }
        }
        inDegree.put(node.getId(), degree);
    }

    // 2. 入度为 0 的节点入队
    Queue<PropagationNode> queue = new LinkedList<>();
    for (PropagationNode node : subgraph) {
        if (inDegree.get(node.getId()) == 0) {
            queue.offer(node);
        }
    }

    // 3. 不断取出队首，把它的下游入度减 1，新的 0 入队
    List<PropagationNode> result = new ArrayList<>();
    while (!queue.isEmpty()) {
        PropagationNode current = queue.poll();
        result.add(current);
        for (GraphEdge edge : current.getDownstreamEdges()) {
            PropagationNode downstream = nodeCache.get(edge.getTargetNodeId());
            if (downstream != null && subgraph.contains(downstream)) {
                int newDegree = inDegree.get(downstream.getId()) - 1;
                inDegree.put(downstream.getId(), newDegree);
                if (newDegree == 0) {
                    queue.offer(downstream);
                }
            }
        }
    }
    return result;
}
```

Kahn 算法有个很合用的性质：**排序结果的节点数如果少于入参节点数，就说明图里有环**。依赖图来自模板预计算，正常情况下不会成环，但如果哪次模板配错了，排序结果会少几个节点——算是个"自检"信号。

### （六）按拓扑序批量重算

拿到排序结果后，从前往后逐个重算。

```java
// 简化示意：按拓扑序重算
for (PropagationNode node : sortedNodes) {
    // 源节点不重算（它的新值是上游传进来的）
    if (sourceNodes.contains(node)) {
        continue;
    }

    // 没配计算规则的，直接跳过
    String calculationType = getCalculationType(node.getClassName(), node.getStatusName());
    if (calculationType == null) {
        continue;
    }

    // 用策略模式算新值
    String newValue = calculateNewValue(node);

    // 真的变了才写库
    if (newValue != null && !newValue.equals(node.getStatusValue())) {
        String oldValue = node.getStatusValue();
        node.setStatusValue(newValue);     // 先更新内存

        // 立即持久化，让后续节点能读到最新值
        executeUpsert(node, newValue, oldValue);
    }
}
```

这段逻辑里有几个判断值得拎出来：

- **源节点不重算**：源节点的新值是外部传进来的，不是从依赖算出来的；
- **没规则的跳过**：没配计算规则的状态，不在传播范围里；
- **变了才写库**：值没变的话，省一次数据库 IO。

### （七）增量持久化

每次算出新值后，**立刻 upsert 到数据库**，而不是攒一批再写。

```java
// 简化示意：立即持久化
private void executeUpsert(PropagationNode node, String newValue, String oldValue) {
    // 1. 查一下这条状态在数据库里存不存在
    List<JSONObject> existList = dataAccess.queryCascadeObjects(
        node.getObjectId(), "owns_status", statusFilter(node.getStatusName())
    );

    if (CollectionUtils.isNotEmpty(existList)) {
        // 2a. 存在 → 修改
        JSONObject update = new JSONObject();
        update.put("status_value", newValue);
        dataAccess.modifyObject(existList.get(0).getString("id"), update);
    } else {
        // 2b. 不存在 → 新增
        JSONObject insert = new JSONObject();
        insert.put("status_name", node.getStatusName());
        insert.put("status_value", newValue);
        dataAccess.createObject("status", insert, node.getObjectId());
    }
    dataAccess.saveData();
}
```

立即持久化还有一个好处：**下一个节点算的时候，能从数据库读到刚刚的更新**。即便中途出异常重启，也只丢失"还没算到的下游"，已经写库的值不会丢，下次重启时从断点接着算就行。

## 五、几个设计选择背后的考量

### （一）为什么用单线程串行？

状态传播是典型的"读-算-写"链路：算节点 A 的新值 → 写库 → 算节点 B（要读 A）→ 写库 → 算节点 C（要读 B）……

如果多个传播任务并发跑，**任务 2 可能在任务 1 还没把 A 写库前就开始算 B**，于是 B 读到了陈旧的 A 值，算出来就错了。

加分布式锁能解决，但代码复杂度会上一个台阶。单线程串行的思路更直接：

- 同一时刻只有一个传播任务在跑；
- 多任务按 FIFO 排队，谁也不抢谁；
- 不用加锁，代码逻辑明显简化。

代价是吞吐量受限——所有传播共用一条通道。如果状态传播特别频繁，可以考虑按 DAG 拆成多个分区并行，或者用乐观锁。但对中等规模的系统来说，单线程串行通常够了。

### （二）为什么异步执行 + CallerRunsPolicy 背压？

调用方触发 `propagateStatusChange` 是热路径（保存对象时就会触发），不能让调用方等整个传播跑完——传播可能涉及几万个节点，等完接口就卡死了。

所以入口层只负责"扔任务"：

```java
serialExecutor.execute(() -> { ... });
```

`serialExecutor` 的拒绝策略用 `CallerRunsPolicy`：

- 队列未满 → 任务入队，单线程异步执行；
- 队列已满 → 调用方线程自己跑。

`CallerRunsPolicy` 等于天然的背压：上游传得太快把队列塞满，调用方就被迫自己执行传播任务，自己给自己减速。

### （三）为什么用 DAG 模板预计算？

如果每次传播都现场解析"谁依赖谁"，开销非常大：要遍历所有状态规则、解析表达式、拼 SQL 查依赖对象。

所以项目里把"状态依赖 DAG"在模板初始化时算好，缓存起来。传播运行时只是查表，O(1) 拿到下游。

代价是**模板刷新延迟**：新加的状态规则要等模板刷新才能生效。这种 trade-off 在配置驱动的系统里很常见。

### （四）为什么用策略模式计算状态值？

不同状态的计算逻辑差很多：有的状态要从所有关联对象里求和/求平均（多值），有的只是单值映射，有的是 Aviator 表达式，还有的要根据结果是 true/false 再二次判断。

代码里用了两层策略：

```java
// 简化示意：策略模式
public String calculateStatusValue(String objectId, String className, String statusName) {
    StatusDef status = findStatus(className, statusName);
    if (status == null || status.getStatusRule() == null) {
        return null;
    }

    // 第一层：按状态类型（多值 / 单值）选策略
    StatusCalculationStrategy statusStrategy = "多值".equals(status.getStatusType())
        ? multiValueCalculateStrategy
        : singleValueCalculateStrategy;

    // 第二层：按计算类型选策略
    CalculationTypeStrategy calcStrategy = calculationStrategyMap.get(
        status.getStatusRule().getCalculationType()
    );
    if (calcStrategy == null) {
        return null;
    }

    // 状态策略调用计算策略完成最终计算
    return statusStrategy.calculate(status.getStatusRule(), objectId, className, statusName, status, calcStrategy);
}
```

两层策略的好处很直接：新增计算类型时，只需注册新的 `CalculationTypeStrategy` 到 `calculationStrategyMap`；不改动现有的多值/单值流程；用 Map 替代 if-else，扩展性也更好。

## 六、几个可以补的坑

代码看完后我自己也琢磨了一下，有几处现在没做但其实可以补：

- **环检测**：依赖图来自模板预计算，没做运行时环检测。如果模板配错（比如两个状态互相依赖），Kahn 排序结果的节点数会少于入参节点数——加个 `assert result.size() == subgraph.size()` 就能早点发现。
- **失败隔离**：现在如果某个节点计算抛异常，整个传播就停了。改成"出错节点记日志、跳过，继续传播其余节点"会更健壮。
- **按层并行**：子图很大、节点间无依赖时，可以按拓扑层并行算（同一层入度为 0 的节点一起算），而不必全串行。考虑到现在节点数不多，暂时没动。
- **可观测性**：入口和出口各打了一行日志就够了。接 Micrometer/SkyWalking 统计每次传播的节点数、耗时、出错率，会更便于排障。

## 七、小结

整套实现拆开看，每个选择其实都是在解决一个具体问题：

- DAG + 拓扑排序 → 解决"先算谁后算谁"；
- 单线程串行 → 解决"读到陈旧值"；
- 异步 + CallerRunsPolicy → 解决"调用方阻塞 + 队列被打爆"；
- 策略模式 → 解决"多种计算逻辑并存且要扩展"；
- 立即持久化 → 解决"中途挂了重算时上下文完整"。

这套思路不只用在状态传播——规则引擎、工作流、配置中心的依赖计算里也都能看到类似影子。看到类似场景时，脑子里能立刻冒出来"先建 DAG、再拓扑、再决定串并行"这个套路，就够用了。
