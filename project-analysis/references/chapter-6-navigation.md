# 章节 6：代码导航指南分析指南

> **⚠️ 工作流检查点 — 你正在执行 Step 2（加载本文件）。接下来必须严格执行：**
> 1. **Step 3**：按下方「调研动作清单」逐条执行 Glob/Read/Grep（不可跳过任何一条）
> 2. **Step 4**：基于调研结果写入本章内容（仅写 1 章）
> 3. **Step 5**：自检（短章节回读，长章节验证统计数据）
> 4. **Step 6**：如果是章节 7/8，通过 MCP 确认覆盖完整性
>
> ❌ 禁止：未执行 Step 3 就直接写入 | 用前面章节的记忆替代调研 | 合并多章写入

## 分析要点

1. **分端导航表：** 多端项目按端（后端/前端/运维等）分别建表，每张表列出"我想做 X → 去 Y 目录找 Z 文件"，覆盖所有常见修改场景
2. **关键文件快速索引：** 列出项目中最核心的 5-10 个文件（含行数和职责说明），帮助新人快速抓住重点
3. **新功能开发模式：** 完整的全栈开发步骤（后端 + 前端），每步给出具体操作指导（创建什么文件、修改哪里、用什么模式），包括可选步骤（如实时推送、定时调度）

## 分析方法

- 逐一映射后端目录结构和各文件职责
- 逐一映射前端目录结构（views/components/api/stores/composables）
- 识别入口文件（路由注册、依赖注入、配置加载）
- 总结开发约定和命名规范

## 调研动作清单

1. `Glob` 全项目目录结构，建立目录功能映射
2. `Read` 核心入口文件（按语言选择，见下方表格）
3. 结合前面章节发现的文件，汇总导航表
4. 选取 3-5 个代码量最大的文件，`Read` 确认其职责
5. 识别新功能开发时需要修改的文件模板

## 多语言核心入口与配置注册表

| 语言/框架 | 路由注册入口 | DI/模块注册入口 | 配置加载入口 |
|-----------|-------------|----------------|-------------|
| **Java/Spring** | `@RequestMapping` 所在类 | `@Configuration` 类, `@Bean` | `application.yml`, `@ConfigurationProperties` |
| **Go (Gin/Echo/Chi)** | `router.go` 或 `routes.go` | `wire.go`（wire DI）或 `main.go` 手动注入 | `config.go`, `config.yaml` |
| **Python/FastAPI** | `main.py` 中 `app.include_router()` | 依赖注入通过 `Depends()` | `config.py`, `.env` |
| **Python/Django** | `urls.py`（各 app + 根） | `INSTALLED_APPS` in `settings.py` | `settings.py` |
| **Node/NestJS** | `*.controller.ts` + `app.module.ts` imports | `*.module.ts` providers/imports | `ConfigModule`, `.env` |
| **Node/Express** | `routes/index.js` 或 `app.use()` 汇总处 | 手动 require 或 DI 容器 | `config/` 目录, `.env` |
| **.NET** | `Program.cs` 中 `app.Map*` 或 Controller | `Program.cs` 中 `builder.Services.Add*` | `appsettings.json` |
| **Rust/Actix** | `main.rs` 中 `.service()` 或 `configure()` | 手动构造或 `actix-web::Data` | `config.toml`, `.env` |
| **Vue (Nuxt)** | `pages/` 文件系统路由 + `nuxt.config.ts` | `plugins/`, `composables/` | `nuxt.config.ts`, `.env` |
| **React (Next)** | `app/` 或 `pages/` 文件系统路由 | Context providers in `layout.tsx` | `next.config.js`, `.env.local` |

## 多语言新功能开发模式模板

开发导航的"新功能开发模式"部分应按项目实际技术栈调整。以下为各语言的典型步骤：

### 后端 API 服务（通用步骤）

| 步骤 | Java/Spring | Go | Python/FastAPI | Node/NestJS | .NET |
|------|------------|-----|---------------|------------|------|
| 1. 定义数据模型 | 创建 Entity 类 | 定义 struct + 数据库 tag | 创建 Pydantic Model | 创建 `*.entity.ts` | 创建 Entity class |
| 2. 数据访问层 | 创建 Mapper/Repository 接口 | 创建 repository 方法 | 创建 CRUD 函数 | 创建 `*.repository.ts` | 创建 Repository |
| 3. 业务逻辑 | 创建 Service 类 | 创建 service 方法 | 创建 service 函数 | 创建 `*.service.ts` | 创建 Service |
| 4. 接口层 | 创建 Controller + 注解 | 创建 handler + 注册路由 | 创建 router + endpoint | 创建 `*.controller.ts` | 创建 Controller + 特性 |
| 5. DTO/验证 | 创建 DTO + `@Valid` | 创建 request struct + binding | Pydantic schema | 创建 `*.dto.ts` + class-validator | 创建 DTO + DataAnnotation |
| 6. 可选：权限 | `@PreAuthorize` | middleware | `Depends(auth)` | `@UseGuards` | `[Authorize]` |

### 前端页面（通用步骤）

| 步骤 | Vue 3 | React/Next | Angular |
|------|-------|-----------|---------|
| 1. 创建页面 | `pages/Xxx.vue` 或路由配置 | `app/xxx/page.tsx` | `ng generate component` |
| 2. API 调用 | `api/xxx.ts` + `useXxx` composable | `hooks/useXxx.ts` 或 React Query | `xxx.service.ts` |
| 3. 状态管理 | `stores/xxx.ts`（Pinia） | Zustand/Redux slice 或 Context | NgRx store 或 Signal |
| 4. 表单/交互 | `v-model` + VeeValidate | React Hook Form / Formik | Reactive Form |
| 5. 路由注册 | `router/index.ts` 添加路由 | 文件系统路由自动 | `app-routing.module.ts` |

## 调研失败回退策略

| 情况 | 回退方案 |
|------|---------|
| 项目结构非标准无法映射 | 从最大文件入手，追踪 import 链建立依赖地图 |
| 前端使用非主流框架 | 查找路由配置文件和组件注册处，从上往下推导 |
| 无法确定开发步骤 | 查看 git log 最近几次 feature commit，从实际改动推断模式 |

## 常见不足

- 只用一张表笼统列出所有导航项，未区分前后端
- 开发步骤过于简略，没有具体操作指导
- 未覆盖非 HTTP 场景的开发模式（如添加定时任务、添加 MQ 消费者）
