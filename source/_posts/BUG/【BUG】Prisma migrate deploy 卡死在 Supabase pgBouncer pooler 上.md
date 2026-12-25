---
title: 【BUG】Prisma migrate deploy 卡死在 Supabase pgBouncer pooler 上：prisma.config.ts 覆盖 directUrl 的坑
date: 2026-06-11 15:30:00
categories:
  - BUG
tags:
  - Prisma
  - Supabase
  - PostgreSQL
  - pgBouncer
  - 数据库迁移
series: 数据库踩坑笔记
cover:
---

## 一、问题描述

笔者在给一个 Next.js + Prisma + Supabase 的导航站项目新加一张 `FriendLink`（友情链接）表，按部就班地：

```bash
# 生成迁移文件，Prisma 会读取 schema.prisma 与上次快照的 diff
npx prisma migrate dev --name add_friend_links
```

本地开发库一切正常。但部署到线上数据库时，执行：

```bash
# 把所有待应用的迁移按顺序推到目标数据库
npx prisma migrate deploy
```

控制台输出却**停在了下面这一行**，光标一直闪、CPU 占用为 0、半小时都没动静，也没有任何报错：

```
warn The configuration property `package.json#prisma` is deprecated and will be removed in Prisma 7. Please migrate to a Prisma config file (e.g., `prisma.config.ts`).
For more information, see: https://pris.ly/prisma-config

Loaded Prisma config from prisma.config.ts.

warn The Prisma config file in prisma.config.ts overrides the deprecated `package.json#prisma` property in package.json.
  For more information, see: https://pris.ly/prisma-config

Prisma config detected, skipping environment variable loading.
Prisma schema loaded from prisma\schema.prisma
Datasource "db": PostgreSQL database "postgres", schema "public" at "aws-1-ap-south-1.pooler.supabase.com:6543"
```

注意最后一行——`aws-1-ap-south-1.pooler.supabase.com:**6543**`。这就是问题所在。

## 二、原因分析

### （一）Supabase 的两个端口分别干什么

Supabase 给每个项目暴露了两套 PostgreSQL 入口，端口完全不同：

| 端口 | 角色 | 协议 | 适用场景 |
| ---- | ---- | ---- | ---- |
| 6543 | Transaction Pooler（pgBouncer 事务模式） | 共享物理连接，按事务复用 | 短查询、Serverless、Edge Functions |
| 5432 | Session Pooler / Direct（pgBouncer 会话模式或直连） | 整个会话独占连接 | 长事务、迁移、`LISTEN/NOTIFY`、prepared statement |

**事务模式 pgBouncer 致命限制**：每条 SQL 都可能被路由到不同的后端物理连接，所以以下三类操作会失败：

- **Prepared statements**（预编译语句）—— Prisma 的 query engine 默认会用，所以 `DATABASE_URL` 里通常要带 `?pgbouncer=true` 来禁用预编译。
- **Advisory lock**（PostgreSQL 的咨询锁）—— `pg_advisory_lock()` 是会话级的，跨连接拿不到。
- **长事务、临时表**等。

而 `prisma migrate deploy` 干的第一件事就是**申请一把 advisory lock**（防止并发迁移把 `_prisma_migrations` 表搞乱）。锁拿不到就死等，**不报错**——这正是笔者看到的"挂死"现象。

### （二）为什么 `schema.prisma` 里写了 `directUrl` 还不生效

这是最隐蔽的一步。笔者的 `schema.prisma` 是这样写的：

```prisma
// schema.prisma
// 这里看似已经正确分离了 runtime 连接和 CLI 连接
datasource db {
  provider  = "postgresql"
  url       = env("DATABASE_URL")  // 运行时（6543）
  directUrl = env("DIRECT_URL")    // 迁移用（5432）
}
```

按 Prisma 6 之前的文档，CLI 命令（`migrate`、`db push`、`introspect`）会自动改用 `directUrl`，看起来万无一失。**但是**，项目里同时存在一个 `prisma.config.ts`：

```ts
// prisma.config.ts —— 出问题的写法
import "dotenv/config";
import { defineConfig, env } from "prisma/config";

export default defineConfig({
  schema: "prisma/schema.prisma",
  migrations: {
    path: "prisma/migrations",
  },
  engine: "classic",
  datasource: {
    // 这里只读了 DATABASE_URL（6543 pooler）！
    url: process.env.DATABASE_URL || env("DATABASE_URL"),
  },
});
```

**关键机制**：从 Prisma 7 起，`prisma.config.ts` 中的 `datasource` 块会**完全覆盖** `schema.prisma` 里的同名字段，不是合并、不是补充。也就是说：

- `schema.prisma` 里的 `directUrl` 直接**被忽略**；
- CLI 工具拿到的连接串只剩下 `DATABASE_URL`（也就是 6543 那个 pooler）；
- 于是迁移走错连接，advisory lock 永远拿不到，进程死等。

这条覆盖关系在 Prisma 文档里写得不显眼，很容易被坑。

### （三）为什么本地 `migrate dev` 没事，线上 `migrate deploy` 出问题

笔者之前 `migrate dev` 没出过事，是因为本地 `.env` 里 `DATABASE_URL` 直接指向本机的 `localhost:5432`，根本没有 pooler 这一层；而生产 `.env` 才指向 Supabase 的 6543。同一份代码，因为环境变量不同，问题只在线上复现——经典"在我机器上是好的"。

## 三、解决方案

### （一）让 prisma.config.ts 读 DIRECT_URL

把 CLI 用的连接串显式切到 `DIRECT_URL`：

```ts
// prisma.config.ts —— 修正后的写法
import "dotenv/config";
import { defineConfig, env } from "prisma/config";
import { config } from "dotenv";

// 显式加载 .env，避免 CI 环境下读不到
config({ path: ".env" });

export default defineConfig({
  schema: "prisma/schema.prisma",
  migrations: {
    path: "prisma/migrations",
  },
  engine: "classic",
  datasource: {
    // CLI 命令（migrate / db push / introspect）必须走直连
    // Supabase 的 6543 是 transaction-mode pgBouncer，不支持 advisory lock 和 prepared statements
    // 运行时 Prisma Client 仍然会读 schema.prisma 里的 DATABASE_URL（6543 池子），互不影响
    url: process.env.DIRECT_URL || env("DIRECT_URL"),
  },
});
```

`.env` 文件保持双 URL（这是 Supabase 官方推荐的模板）：

```bash
# 运行时连接：6543 transaction pooler，必须加 ?pgbouncer=true 禁用 prepared statements
DATABASE_URL="postgresql://USER:PWD@aws-1-ap-south-1.pooler.supabase.com:6543/postgres?pgbouncer=true"

# CLI 用的直连：5432 session pooler，不要加 pgbouncer 参数
DIRECT_URL="postgresql://USER:PWD@aws-1-ap-south-1.pooler.supabase.com:5432/postgres"
```

改完再跑一次：

```bash
npx prisma migrate deploy
```

Datasource 那行端口应该变成 `5432`，紧接着输出：

```
Applying migration `20260610112207_add_friend_links`
The following migration(s) have been applied:
└─ 20260610112207_add_friend_links/
   └─ migration.sql
All migrations have been successfully applied.
```

### （二）如果还是卡住——清理迁移锁残留

如果之前的失败留下了"半成品"，`_prisma_migrations` 表里会有一条 `finished_at IS NULL` 的记录，Prisma 会把它当作"正在进行中的迁移"而拒绝继续。

用 Supabase SQL Editor 或任意 PG 客户端连到 5432 端口执行：

```sql
-- 查看是否有遗留的"进行中"迁移
SELECT migration_name, started_at, finished_at, rolled_back_at
FROM "_prisma_migrations"
WHERE finished_at IS NULL;

-- 如果有，且确认是上次卡死留下的，删掉它
DELETE FROM "_prisma_migrations"
WHERE migration_name = '20260610112207_add_friend_links'
  AND finished_at IS NULL;
```

或者用 Prisma 自带的状态修复命令（更稳妥，不用直接动表）：

```bash
# 把指定迁移标记为"已回滚"，下次 migrate deploy 会重试它
npx prisma migrate resolve --rolled-back 20260610112207_add_friend_links
```

### （三）为什么不能图省事让运行时也走 5432

有人可能会想："那干脆 `DATABASE_URL` 也改成 5432 不就完事了？"——**不要这么做**，原因有二：

1. **Serverless / Edge 环境**（Vercel、Cloudflare Workers）会频繁冷启动，每个 lambda 都新建连接，5432 直连的连接数会被瞬间打满，触发 `too many connections` 错误。这正是 Supabase 出 pooler 的初衷。
2. **6543 pooler 的连接复用对短查询性能更好**，Web 业务的典型请求就是几条短 SQL，是 pooler 的最佳场景。

正确分工是：**运行时 6543、CLI 迁移 5432**，两条互不干扰。

## 四、踩坑总结

| 现象 | 真正的根因 | 检查点 |
| ---- | ---- | ---- |
| `migrate deploy` 卡在 Datasource 行无输出 | CLI 用了 6543 pgBouncer，拿不到 advisory lock | 输出里 Datasource 端口是 6543 还是 5432 |
| 报错 `prepared statement "s0" already exists` | 同上，且没加 `?pgbouncer=true` | `DATABASE_URL` 末尾参数 |
| `schema.prisma` 写了 `directUrl` 却仍走 6543 | `prisma.config.ts` 的 `datasource` 覆盖了 schema 配置 | 项目根目录有没有 `prisma.config.ts` |
| 本地 `migrate dev` 正常，线上 `migrate deploy` 失败 | 本地 `.env` 是 localhost，没经过 pooler | 对比两套环境的 `DATABASE_URL` |

一句话记住：**有 `prisma.config.ts` 就别指望 `schema.prisma` 里的 `directUrl` 还在工作，必须在 config 文件里显式指定 `DIRECT_URL`。**

## 五、参考资料

- [Prisma — Configuration file (prisma.config.ts)](https://www.prisma.io/docs/orm/reference/prisma-config-reference)
- [Prisma — Configuring Prisma with PgBouncer](https://www.prisma.io/docs/orm/prisma-client/setup-and-configuration/databases-connections/pgbouncer)
- [Supabase — Connecting to your database](https://supabase.com/docs/guides/database/connecting-to-postgres)
- [PostgreSQL — Advisory Lock 文档](https://www.postgresql.org/docs/current/explicit-locking.html#ADVISORY-LOCKS)
