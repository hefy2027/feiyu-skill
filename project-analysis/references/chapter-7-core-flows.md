# 章节 7：核心业务流程分析指南

> **⚠️ 工作流检查点 — 你正在执行 Step 2（加载本文件）。接下来必须严格执行：**
> 1. **Step 3**：按下方「迭代式分析策略」三轮完整执行（不可只做第一轮就结束）
> 2. **Step 4**：基于调研结果写入本章内容（仅写 1 章）
> 3. **Step 5**：自检 — 本章为复杂章节，必须执行专项自检（见文末）
> 4. **Step 6**：**必须**通过 MCP 反馈列出已覆盖流程，询问用户是否有遗漏
>
> ❌ 禁止：只画 3-5 个流程就结束 | 跳过第二轮/第三轮扫描 | 跳过 MCP 确认

## 分析要点

1. **覆盖范围：** 必须覆盖所有主要业务链路，不能只列少数几个流程就收尾
2. **流程图类型选择：** 使用时序图（sequenceDiagram）展示跨模块/跨服务交互，用流程图（flowchart）展示分支逻辑和状态变更
3. **流程深度：** 每个流程必须体现核心实现细节（涉及哪些内部层级、调用了哪些外部服务、使用了什么中间件），而非仅画一个粗粒度的请求-响应框架
4. **文字描述：** 每个流程图必须附带分点式文字说明，解释触发方式、前置条件、关键步骤、涉及模块和输出结果，不要用段落式大段文字

## 迭代式分析策略（核心方法）

本章节必须采用"扫描 → 编写 → 再扫描 → 追加"的迭代方式进行，具体步骤：

### 第一轮：全量接口扫描 + 首批编写

- 从所有入口层（Controller/Router/Handler/Consumer/Scheduler）列出全部接口端点
- 逐个评估每个端点是否涉及多步骤编排、外部服务调用、分支逻辑或状态变更
- 对所有非简单 CRUD 的端点编写流程图（企业级项目通常 8-15 个流程，而非仅 3-5 个）
- 简单 CRUD（如直接查询/简单状态更新）不需要单独流程图，用表格汇总即可
- 将第一批写入报告文件

### 第二轮：功能模块交叉检查 + 补充遗漏

- 回到章节 3（功能清单），逐个检查每个核心功能模块是否在本章有对应的流程图
- 对于没有覆盖到的模块，判断其是否涉及多步骤/多组件协作/外部调用/分支逻辑，如果是则补充流程图
- 特别关注以下容易遗漏的场景（适用于任何项目类型）：
  - 涉及状态变更的操作（如对象在多个状态间流转）
  - 涉及外部系统/服务交互的操作
  - 涉及异步/后台/定时执行的操作
  - 同一功能存在多种模式或策略的操作
  - 涉及数据转换/格式化管道的操作
- 将遗漏的流程补充到报告中

### 第三轮：相似流程变体检查

- 检查已写流程中是否存在"同一操作的不同模式/变体"（如同一功能的同步/异步版本、本地/远程版本、PUSH/PULL 模式等）
- 如果变体逻辑差异较大，应单独画流程图
- 如果变体逻辑基本一致，可合并说明

### 结束判断

当所有入口端点都已检查过、上述分类清单无明显遗漏、且无更多有意义的变体流程时，才算完成。

## 常见不足

- ❌ 只画了最核心的 1-3 个流程就收尾，遗漏了大量同等重要的链路
- ❌ 流程图过于粗粒度，只有"前端→后端→数据库"三层，缺少中间层级和外部调用细节
- ❌ 类似流程只画一个，忽略了不同模式/变体之间的差异

## 分析方法（每轮扫描通用）

- 从入口层追踪完整调用链（入口 → 业务编排 → 领域服务 → 数据/外部调用）
- 特别注意 if-else/switch 分支，这些分支往往是业务复杂度所在
- 扫描定时任务、消息消费者、事件监听器等非 HTTP 入口
- 检查分布式锁、事务边界、缓存策略等中间件使用

## 调研动作清单

1. `Glob` 所有入口文件（按语言选择，见下方入口文件 Glob 表）
2. `Read` 3-5 个最重要的入口类/文件，追踪调用链到业务层
3. `Read` 项目中行数最多的 3-5 个业务文件，识别核心业务方法
4. `Grep` 搜索异步/定时/消息入口（按语言选择，见下方搜索模式表）
5. `Grep` 搜索分布式锁、事务、缓存等中间件使用
6. `Read` 关键业务方法的完整实现，追踪分支逻辑

## 多语言入口文件 Glob 表

| 语言/框架 | HTTP 入口 | 异步/定时/MQ 入口 |
|-----------|----------|------------------|
| **Java/Spring** | `**/*Controller.java` | `**/*Listener.java`, `**/*Consumer.java`, `**/*Job.java`, `**/*Task.java`, `**/*Scheduler.java` |
| **Go** | `**/*handler*.go`, `**/routes*.go`, `cmd/*/main.go` | `**/*consumer*.go`, `**/*worker*.go`, `**/*cron*.go`, `**/*subscriber*.go` |
| **Python/FastAPI** | `**/routers/*.py`, `**/endpoints/*.py` | `**/tasks/*.py`, `**/workers/*.py`, `**/consumers/*.py`, `celery*.py` |
| **Python/Django** | `**/views.py`, `**/viewsets.py` | `**/tasks.py`, `**/management/commands/*.py`, `**/signals.py` |
| **Node/NestJS** | `**/*.controller.ts` | `**/*.processor.ts`, `**/*.consumer.ts`, `**/*.cron.ts`, `**/*.gateway.ts` |
| **Node/Express** | `**/routes/*.{js,ts}` | `**/workers/*.{js,ts}`, `**/jobs/*.{js,ts}`, `**/consumers/*.{js,ts}` |
| **.NET** | `**/Controllers/*.cs` | `**/*HostedService.cs`, `**/*BackgroundService.cs`, `**/*Consumer.cs`, `**/*Handler.cs` |
| **Rust** | `**/handlers/*.rs`, `**/routes/*.rs` | `**/workers/*.rs`, `**/consumers/*.rs`, `**/jobs/*.rs` |

## 多语言异步/定时/中间件搜索模式表

| 语言/框架 | 定时任务搜索 | MQ 消费者搜索 | 事务/锁搜索 |
|-----------|-------------|-------------|-----------|
| **Java/Spring** | `@Scheduled`, `@XxlJob`, `@EnableScheduling`, `Quartz` | `@RabbitListener`, `@KafkaListener`, `@JmsListener`, `@RocketMQMessageListener` | `@Transactional`, `@Lock`, `RedissonLock`, `Redisson` |
| **Go** | `cron.New`, `time.Tick`, `gocron`, `robfig/cron` | `sarama.Consumer`, `kafka.NewReader`, `amqp.Consume`, `nats.Subscribe` | `BEGIN`, `Commit`, `Rollback`, `redis.Lock`, `redsync` |
| **Python** | `@celery.task`, `@periodic_task`, `schedule.`, `APScheduler`, `crontab` | `@app.task`, `pika.basic_consume`, `Consumer.subscribe` | `@atomic`, `transaction.atomic`, `redis_lock`, `with lock:` |
| **Node.js** | `@Cron`, `node-cron`, `agenda.define`, `bull.process`, `setInterval` | `channel.consume`, `consumer.run`, `@EventPattern`, `@MessagePattern` | `transaction`, `prisma.$transaction`, `MULTI`, `acquireLock` |
| **.NET** | `IHostedService`, `BackgroundService`, `CronJob`, `Hangfire`, `Quartz.NET` | `IConsumer<`, `[Consumer]`, `MassTransit`, `RabbitMQ.Client` | `[Transaction]`, `BeginTransaction`, `IDistributedLock` |
| **Rust** | `tokio::spawn`, `tokio-cron-scheduler`, `cron::Schedule` | `lapin::Consumer`, `rdkafka::StreamConsumer`, `async_nats::Subscriber` | `sqlx::Transaction`, `deadpool`, `redis::cmd("SETNX")` |

## 前端项目流程分析适配

前端项目的"流程"与后端不同，重点关注：

| 流程类型 | 分析方式 | 搜索关键字 |
|---------|---------|-----------|
| **页面导航流程** | 从路由守卫/中间件追踪权限控制和重定向逻辑 | `beforeEach`, `useNavigate`, `canActivate`, `middleware` |
| **数据请求流程** | 从页面组件追踪 API 调用→状态更新→UI 渲染链路 | `useQuery`, `useSWR`, `useEffect.*fetch`, `onMounted.*api` |
| **表单提交流程** | 追踪校验→提交→反馈完整链路 | `handleSubmit`, `onFinish`, `validate`, `@submit` |
| **状态管理流程** | 分析复杂状态变更（如购物车、多步骤表单） | `dispatch`, `commit`, `setState`, `patchState` |
| **实时通信流程** | WebSocket/SSE 连接建立→消息处理→断线重连 | `WebSocket`, `EventSource`, `socket.io`, `onmessage` |

## 调研失败回退策略

| 情况 | 回退方案 |
|------|---------|
| 搜索异步入口无结果 | 查看 docker-compose 或 k8s 中是否有独立的 worker/consumer 服务 |
| Service 层行数极少无法识别核心方法 | 项目可能采用薄 Service + 富 Domain 模式，改为分析 Domain/Model 层 |
| 前端项目无明显业务流程 | 关注页面间数据流转和复杂交互（如拖拽排序、多步表单、实时协作） |

**何时跳过：** 无复杂业务逻辑的项目（如纯配置分发、静态页面服务、纯展示型网站）

---

## 章节 7 专项自检：三轮扫描（写入后强制执行）

章节 7 是最容易遗漏的章节，写入后**必须**执行 **三轮扫描**。

⚠️ **三轮扫描 ≠ 三次不同的检查项**。每一轮都是对核心业务流程的**完整审视**，每轮结束后问自己：
- "核心流程是否已经完整？"
- "所有代码实现是否都已经看过？"
- "是否还有未覆盖的业务场景？"

如果答案为"否"或"不确定"，则补充调研和输出，然后进入下一轮。

### 执行强制规则

每一轮必须有**实际的工具调用**作为证据（Glob/Read/Grep），不允许仅在脑中"想一想"就算通过。

```
┌─────────────────────────────────────────────────────┐
│ 第一轮（初始输出后立即执行）                            │
├─────────────────────────────────────────────────────┤
│ 0. ⚠️ 重读本文件的「三轮扫描」section                  │
│ 1. Glob 所有业务入口文件（Controller/gRPC/MQ/Job）    │
│ 2. 逐一对照已写流程，标记未覆盖的入口                  │
│ 3. Read 未覆盖入口的关键代码                          │
│ 4. 如有遗漏 → 补充写入 → 进入第二轮                   │
│    如无遗漏 → 仍然进入第二轮（不可跳过）               │
└─────────────────────────┬───────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────┐
│ 第二轮（换视角重新审视）                               │
├─────────────────────────────────────────────────────┤
│ 0. ⚠️ 重读本文件的「三轮扫描」section                  │
│ 1. Glob: 找到核心业务 Service 文件（非工具类/非配置类） │
│    定位标准：被 Controller 直接调用的 Service、         │
│    或章节 3 中列出的核心模块对应的 Service 实现          │
│ 2. Grep: 搜索这些文件的 public 方法签名               │
│    例: Grep "public .+\\(" path=<file>              │
│ 3. 逐一比对：每个公开方法是否在已写流程中有覆盖        │
│ 4. 如有遗漏 → Read 该方法实现 → 补充写入 → 进入第三轮 │
│    如无遗漏 → 仍然进入第三轮（不可跳过）               │
└─────────────────────────┬───────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────┐
│ 第三轮（用户视角 + 功能清单交叉）                       │
├─────────────────────────────────────────────────────┤
│ 0. ⚠️ 重读本文件的「三轮扫描」section                  │
│ 1. Read: 读取报告文件中章节3的内容，提取功能模块列表    │
│ 2. 列出对照表：功能模块 → 是否有流程覆盖 → 差距        │
│ 3. 对差距项 Grep/Read 相关代码确认是否需要流程图        │
│ 4. 如有遗漏 → 补充写入                               │
└─────────────────────────┬───────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────┐
│ 三轮完成后 → MCP 反馈向用户确认                        │
└─────────────────────────────────────────────────────┘
```

**关键原则：** 三轮不可合并、不可跳过、每轮必须有实际的 Glob/Read/Grep 调用。即使第一轮就认为"已完整"，仍必须执行第二轮和第三轮——换不同视角审视往往能发现遗漏。

**三轮全部通过后：** 通过 MCP 反馈工具列出已覆盖的流程清单，询问用户"业务核心流程是否已完整，是否有遗漏？"
