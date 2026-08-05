# 章节 10：API 接口清单分析指南

> **⚠️ 工作流检查点 — 你正在执行 Step 2（加载本文件）。接下来必须严格执行：**
> 1. **Step 3**：按下方「调研动作清单」逐条执行，逐个提取每个端点（章节 3 只列了模块概览，本章必须列出具体端点）
> 2. **Step 4**：基于调研结果写入本章内容（仅写 1 章）
> 3. **Step 5**：自检（对照实际端点数验证完整性，确保无遗漏）
>
> ❌ 禁止：未执行 Step 3 就直接写入 | 用前面章节的记忆替代调研 | 合并多章写入

## 分析要点

> **⚠️ 分工规则：** 本章负责"详细端点清单"——逐个列出每个 REST/gRPC/Job 端点的路径、方法、参数概要。
> 章节 3 只负责模块级概览（不列端点），本章才是端点的完整枚举。

1. **接口清单：** 所有 REST 端点（方法、路径、说明、是否认证），按模块分组，**必须列出每一个端点**
2. **gRPC 接口：** 所有 proto 中定义的 service/rpc 方法（方法名、请求/响应类型）
3. **定时任务/消息消费者：** 非 HTTP 入口也需列出（任务名、触发方式、频率）
4. **实时通信：** 若有 SSE/WebSocket 等实时协议，列出事件类型和数据格式
5. **认证授权：** 哪些接口公开、哪些需要认证
6. **接口统计：** 总数、按方法分类、认证/公开比例

## 分析方法

- 从路由注册文件中逐一提取所有接口（方法、路径、中间件）
- 按功能模块分组展示
- 检查认证中间件的覆盖范围，区分公开和需认证接口
- 若有 SSE/WebSocket，从事件定义中提取事件类型和数据结构

## 调研动作清单

1. `Glob` 所有 Controller / Router / Handler 文件（按语言选择）
2. `Grep` 搜索所有路由注解/注册（按语言选择，见下方搜索模式表）
3. `Read` 认证/权限配置文件，判断接口认证状态
4. `Grep` 搜索 WebSocket/SSE/GraphQL 相关代码
5. 对于 gRPC 项目：`Glob` 所有 `.proto` 文件，提取 service 和 rpc 定义

## 多语言 API 路由搜索模式表

| 语言/框架 | 路由注解/注册搜索 | 认证中间件搜索 | 文件 Glob |
|-----------|-----------------|--------------|----------|
| **Java/Spring** | `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`, `@RequestMapping` | `@PreAuthorize`, `@Secured`, `SecurityConfig`, `antMatchers` | `**/*Controller.java` |
| **Java/JAX-RS** | `@Path`, `@GET`, `@POST`, `@PUT`, `@DELETE`, `@Produces` | `@RolesAllowed`, `SecurityContext` | `**/*Resource.java` |
| **Go/Gin** | `r.GET(`, `r.POST(`, `r.PUT(`, `r.DELETE(`, `router.Group` | `AuthMiddleware`, `JWTMiddleware`, `authRequired` | `**/*handler*.go`, `**/*route*.go` |
| **Go/Echo** | `e.GET(`, `e.POST(`, `e.PUT(`, `e.DELETE(`, `e.Group` | `middleware.JWT`, `middleware.KeyAuth` | 同上 |
| **Go/Chi** | `r.Get(`, `r.Post(`, `r.Put(`, `r.Delete(`, `r.Route(` | `jwtauth.Verifier`, `chi.URLParam` | 同上 |
| **Python/FastAPI** | `@app.get`, `@app.post`, `@router.get`, `@router.post`, `@router.put`, `@router.delete` | `Depends(get_current_user)`, `Security(`, `OAuth2PasswordBearer` | `**/routers/*.py`, `**/endpoints/*.py` |
| **Python/Django REST** | `@api_view`, `@action`, `ViewSet`, `ModelViewSet` | `permission_classes`, `IsAuthenticated`, `@permission_required` | `**/views.py`, `**/viewsets.py` |
| **Python/Flask** | `@app.route`, `@bp.route`, `methods=[` | `@login_required`, `@jwt_required`, `flask_login` | `**/routes*.py`, `**/views*.py` |
| **Node/Express** | `router.get(`, `router.post(`, `router.put(`, `router.delete(`, `app.use(` | `passport.authenticate`, `authMiddleware`, `verifyToken` | `**/routes/*.{js,ts}` |
| **Node/NestJS** | `@Get(`, `@Post(`, `@Put(`, `@Delete(`, `@Patch(` | `@UseGuards(AuthGuard)`, `@ApiBearerAuth`, `JwtAuthGuard` | `**/*.controller.ts` |
| **.NET** | `[HttpGet]`, `[HttpPost]`, `[HttpPut]`, `[HttpDelete]`, `[Route]` | `[Authorize]`, `[AllowAnonymous]`, `RequireAuthorization` | `**/Controllers/*.cs` |
| **Rust/Actix** | `#[get(`, `#[post(`, `#[put(`, `#[delete(`, `.route(` | `HttpAuthentication`, `AuthMiddleware` | `**/handlers/*.rs` |
| **Rust/Axum** | `get(`, `post(`, `put(`, `delete(`, `.route(` | `Extension(claims)`, `AuthLayer` | `**/routes/*.rs`, `**/handlers/*.rs` |
| **PHP/Laravel** | `Route::get(`, `Route::post(`, `Route::resource(`, `Route::apiResource(` | `->middleware('auth')`, `->middleware('api')`, `Gate::` | `**/routes/*.php` |
| **GraphQL** | `type Query`, `type Mutation`, `@Query`, `@Mutation`, `@Resolver` | `@UseGuards`, `context.user`, `@Auth` | `**/*.graphql`, `**/*.resolver.{ts,js}`, `**/schema.py` |

## 非 REST 接口类型搜索表

| 接口类型 | 搜索关键字 | 如何列入清单 |
|---------|-----------|-------------|
| **gRPC** | `.proto` 文件中的 `service` 和 `rpc` 定义 | 列出每个 rpc 方法名、请求/响应类型 |
| **WebSocket** | `@WebSocket`, `ws.on`, `socket.io`, `@SubscribeMessage`, `WebSocketGateway` | 列出事件名和数据格式 |
| **SSE** | `text/event-stream`, `SseEmitter`, `EventSource`, `@Sse` | 列出事件类型和数据格式 |
| **GraphQL** | `type Query { }`, `type Mutation { }` | 按 Query/Mutation 分组列出 |
| **内部 RPC（如 Dubbo）** | `@DubboService`, `@DubboReference`, `@RpcService` | 列出接口名和方法 |

## 调研失败回退策略

| 情况 | 回退方案 |
|------|---------|
| 搜索路由注解无结果 | 检查是否使用文件系统路由（Next.js/Nuxt/SvelteKit），直接从文件结构推断 |
| 认证状态难以确定 | 查找全局中间件配置，假设默认全部需认证，标注已确认的公开接口 |
| 项目同时有 REST + gRPC + GraphQL | 分三个小节分别列出，统计也分开汇总 |

## 何时跳过

无 API 接口的项目（如纯 CLI 工具、桌面应用、嵌入式固件等）
