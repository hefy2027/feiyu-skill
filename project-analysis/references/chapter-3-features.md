# 章节 3：功能清单分析指南

> **⚠️ 工作流检查点 — 你正在执行 Step 2（加载本文件）。接下来必须严格执行：**
> 1. **Step 3**：按下方「调研动作清单」逐条执行 Glob/Read/Grep（不可跳过任何一条）
> 2. **Step 4**：基于调研结果写入本章内容（仅写 1 章）
> 3. **Step 5**：自检（短章节回读，长章节验证统计数据）
> 4. **Step 6**：如果是章节 7/8，通过 MCP 确认覆盖完整性
>
> ❌ 禁止：未执行 Step 3 就直接写入 | 用前面章节的记忆替代调研 | 合并多章写入

## 分析要点

1. **核心功能：** 用表格逐项列出每个功能点（功能模块 / 功能点 / 说明），**粒度为功能点级别（如"新增方案"、"编辑方案"）而非端点路径级别**
2. **辅助功能：** 同样用表格列出次要能力（认证、日志、监控、健康检查等）
3. **功能统计：** 核心模块数、功能点总数、辅助模块数、前端页面数、API 路由数

> **⚠️ 与章节 10 分工规则：**
> - 本章列出"功能点"——系统能做什么（如"新增方案"、"复制方案"、"报价上传"）
> - 章节 10 列出"端点路径"——技术接口怎么调用（如"POST /scheme-manage/add-scheme"、"PUT /scheme/copy"）
> - 本章**不需要写出** HTTP 方法、URL 路径、请求参数等技术细节，那些是章节 10 的职责

## 分析方法

- 扫描后端路由/接口定义，按模块分组提取每个功能点的业务含义
- 每个模块下的不同操作应作为独立功能点列出（如"新增"、"编辑"、"删除"是 3 个独立功能点）
- 分析前端页面/组件结构，单独列出前端独有功能
- 注意非 HTTP 入口（定时任务、消息消费者、gRPC 服务）也需要作为功能点列出

## 调研动作清单

1. `Glob` 所有 Controller / Router / Handler 文件
2. `Read` 每个 Controller/Router，提取所有路由注册
3. `Grep` 搜索路由注册模式（按语言选择，见下方搜索模式表）
4. 如有前端：`Glob` views/pages 目录，逐个识别页面功能
5. `Grep` 搜索定时任务、消息消费者等非 HTTP 入口（按语言选择）

## 多语言路由搜索模式表

| 语言/框架 | 路由注册搜索关键字 | 文件 Glob 模式 |
|-----------|-------------------|---------------|
| **Java/Spring** | `@RestController`, `@RequestMapping`, `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping` | `**/*Controller.java` |
| **Java/JAX-RS** | `@Path`, `@GET`, `@POST`, `@PUT`, `@DELETE` | `**/*Resource.java` |
| **Go/Gin** | `r.GET`, `r.POST`, `r.PUT`, `r.DELETE`, `r.Group` | `**/*handler*.go`, `**/*router*.go` |
| **Go/Echo** | `e.GET`, `e.POST`, `e.PUT`, `e.DELETE`, `e.Group` | `**/*handler*.go`, `**/*route*.go` |
| **Go/Chi** | `r.Get`, `r.Post`, `r.Put`, `r.Delete`, `r.Route` | `**/*handler*.go`, `**/*route*.go` |
| **Python/FastAPI** | `@app.get`, `@app.post`, `@router.get`, `@router.post`, `APIRouter` | `**/*router*.py`, `**/*endpoint*.py` |
| **Python/Django** | `urlpatterns`, `path(`, `re_path(`, `@api_view` | `**/urls.py`, `**/views.py` |
| **Python/Flask** | `@app.route`, `@bp.route`, `Blueprint` | `**/*view*.py`, `**/*route*.py` |
| **Node/Express** | `router.get`, `router.post`, `app.get`, `app.post` | `**/*route*.{js,ts}`, `**/*controller*.{js,ts}` |
| **Node/NestJS** | `@Controller`, `@Get`, `@Post`, `@Put`, `@Delete` | `**/*.controller.ts` |
| **Node/Koa** | `router.get`, `router.post`, `@request` | `**/*router*.{js,ts}` |
| **.NET/ASP.NET** | `[HttpGet]`, `[HttpPost]`, `[Route]`, `[ApiController]`, `MapGet`, `MapPost` | `**/*Controller.cs`, `**/Program.cs` |
| **PHP/Laravel** | `Route::get`, `Route::post`, `Route::resource` | `**/routes/*.php` |
| **Ruby/Rails** | `resources :`, `get '`, `post '`, `namespace :` | `**/routes.rb`, `**/config/routes/**` |
| **Rust/Actix** | `.route(`, `.resource(`, `#[get]`, `#[post]`, `web::get` | `**/*handler*.rs`, `**/*route*.rs` |
| **Rust/Axum** | `Router::new`, `.route(`, `get(`, `post(` | `**/*router*.rs`, `**/*handler*.rs` |

## 前端项目功能扫描指引

对于前端主导项目或有前端的多端项目，额外执行：

| 前端框架 | 路由扫描 | 页面/组件 Glob | 状态管理 |
|---------|---------|---------------|---------|
| **Vue** | `Grep: path:.*component:`, `routes` | `**/views/**/*.vue`, `**/pages/**/*.vue` | `**/stores/**`, `**/store/**` |
| **React** | `Grep: <Route`, `path=`, `element=` | `**/pages/**/*.{tsx,jsx}`, `**/views/**/*.{tsx,jsx}` | `**/store/**`, `**/slices/**`, `**/context/**` |
| **Angular** | `Grep: loadChildren`, `RouterModule` | `**/*.component.ts` | `**/*.service.ts`, `**/state/**` |
| **Next.js** | 文件系统路由：`Glob: **/app/**/page.{tsx,jsx}` 或 `**/pages/**/*.{tsx,jsx}` | 同左 | `**/store/**`, `**/hooks/**` |
| **Nuxt** | 文件系统路由：`Glob: **/pages/**/*.vue` | 同左 | `**/composables/**`, `**/stores/**` |
| **Svelte/Kit** | `Glob: **/routes/**/+page.svelte` | 同左 | `**/stores/**`, `**/*.store.{js,ts}` |

## 调研失败回退策略

| 情况 | 回退方案 |
|------|---------|
| Grep 搜索路由注解无结果 | 改为 Glob 搜索常见路由目录名（routes/、api/、endpoints/），Read 目录下文件 |
| 项目使用非标准路由注册 | 从入口文件（main/app/index）追踪 import 链，定位路由初始化位置 |
| 无法确定技术栈 | 先执行章节 1 的 pom/package/go.mod 读取确认技术栈后再来 |
| 前端路由无法枚举 | 寻找 sidebar/menu/navigation 组件，从菜单配置反推页面清单 |

## 常见不足

- 只列了几个主要模块，遗漏了大量辅助接口
- 没有区分核心功能和辅助功能
- 缺少功能统计数据
- 遗漏了定时任务、MQ 消费者等非 HTTP 功能入口
