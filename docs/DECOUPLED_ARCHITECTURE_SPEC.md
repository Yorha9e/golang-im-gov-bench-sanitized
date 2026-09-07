# Golang IM Neo System 彻底解耦分层架构与中间件设计规范

本文档针对**握手层、网关层、路由与调度层、业务逻辑层、存储层**的职责边界、依赖倒置（Go Interface 隔离）、并发模型与中间件链条进行工业级深度解耦设计。

---

## 1. 架构核心思想：高内聚、低耦合、依赖倒置

为了避免传统单体中将网络连接、Token 鉴权、消息分发、业务校验和数据库读写揉在一个文件（God Object）中的痛点，本系统严格遵循 **Clean Architecture / 端口适配器（Hexagonal）模式**：

1. **单向依赖流**：`握手/接入层 -> 网关层 -> 路由与调度层 -> 业务逻辑层 -> 存储层`。下层绝不反向依赖上层，上层通过 Go 接口（Interface）与下层交互。
2. **纯净的长连接对象**：网关层只维护通信管道，不感知具体业务（如“是否互为好友”、“是否已封禁”由业务层判定）。
3. **零锁竞争连接池**：连接生命周期被网关层隔离在分片桶（Sharded Buckets）内，外部业务层只能通过 `GatewayEmitter` 接口投递消息。

---

## 2. 5 大解耦分层详细设计

```text
  ┌──────────────────────────────────────────────────────────────────┐
  │ 1. 握手与协议升级层 (Handshake Layer)                              │
  │    - HTTP/HTTPS 路由拦截                                         │
  │    - 跨域预检与 Origin 校验                                       │
  │    - Token 握手预检中间件 (Handshake Pre-Auth)                    │
  │    - WebSocket 协议协商与升级 (HTTP 101 Switching Protocols)      │
  └───────────────────────────────┬──────────────────────────────────┘
                                  │ (构建纯净 Session 并交接 net.Conn)
                                  ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │ 2. 网关接入层 (Gateway Layer)                                     │
  │    - 连接分片池 (Sharded ConnManager: 32 Buckets, 分段锁)        │
  │    - 读写泵隔离 (ReadPump & WritePump)                            │
  │    - 心跳探测 (Ping/Pong 保活与半闭连接清理)                       │
  │    - 慢连接隔离机制 (Write Buffer Full 丢弃/主动剔除)             │
  │    - Marshal-Once 单次序列化广播优化引擎                          │
  └───────────────────────────────┬──────────────────────────────────┘
                                  │ (透传 Protobuf 信封与上下文 SessionContext)
                                  ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │ 3. 路由与策略调度层 (Router & Dispatcher Layer)                  │
  │    - 消息类型分发器 (CHAT / PRIVATE_CHAT / CONTROL / SIGNALING)   │
  │    - 路由策略插槽 (Strategy Pattern):                            │
  │      ├── CentralRelayStrategy: 中心代理转发与落盘流水线           │
  │      └── P2PStrategy: 预留 STUN / WebRTC 信令透传中转             │
  │    - 请求级中间件管道 (Router Interceptor Chain)                  │
  └───────────────────────────────┬──────────────────────────────────┘
                                  │ (领域方法调用)
                                  ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │ 4. 业务逻辑层 (Business Logic Layer)                             │
  │    - AuthService: 注册登录、bcrypt 哈希、JWT 签发                 │
  │    - UserService: 昵称展示、资料修改、头像上传                    │
  │    - FriendService: 好友申请、同意、拒绝、拉黑、权限校验          │
  │    - AdminService: 纯后端 RBAC、封号、踢人下线、系统广播          │
  │    - GroupService: (预留) 群成员管理与群消息鉴权                  │
  │    - MediaService: (预留) 静态资源管理、B站视频解析与缓存         │
  └───────────────────────────────┬──────────────────────────────────┘
                                  │ (实体对象持久化请求)
                                  ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │ 5. 异步存储持久化层 (Async Store Layer)                          │
  │    - Repository 抽象接口 (隔离具体 SQL 细节)                     │
  │    - AsyncBatchWorker: 内存缓冲队列 (Channel) 削峰防抖           │
  │    - 批量事务写入 (Batch Transaction Insert)                      │
  │    - SQLite 3 (WAL 模式调优, PRAGMA 优化)                         │
  └──────────────────────────────────────────────────────────────────┘
```

---

### 层级 1：握手与协议升级层 (Handshake Layer)
- **代码位置**：`internal/handshake/`
- **输入**：标准 HTTP 请求 `GET /ws?token=...`
- **职责**：
  1. **跨域校验**：提供安全的 `CheckOrigin` 策略，支持通配放行或特定域名。
  2. **握手鉴权 (Pre-Auth)**：解析请求中的 JWT Token，若 Token 缺失、格式错误、过期或用户处于封禁状态，**在 HTTP 层面直接返回 401/403 拒绝协议升级**，杜绝未授权连接消耗底层 Socket 句柄。
  3. **连接升级 (Upgrade)**：调用 `websocket.Upgrader` 完成 HTTP 101 握手。
  4. **握手解耦移交**：成功后，组装结构体 `HandshakeContext{UserID, Username, Role, Conn, DeviceType}`，移交给网关层注册，握手层生命周期随即结束。

### 层级 2：网关接入层 (Gateway Layer)
- **代码位置**：`internal/gateway/`
- **核心结构**：`Client`（对应单条连接）、`Manager`（连接池）、`Bucket`（分片桶）
- **核心职责**：
  1. **双工协程隔离**：
     - **`readPump()`**：监听 Socket 读取二进制数据，解包为 `proto.WsMessage`；强行注入上下文身份（强制设定 `from_uid = client.UserID` 防冒用）；投递给路由层。
     - **`writePump()`**：独立监听 `client.sendChan`，负责写出二进制网络帧并刷新缓冲区；定期向客户端推送底层 WebSocket `PingMessage`。
  2. **分段锁连接池 (`ShardedBucketManager`)**：
     - 内存包含 32 个 `Bucket`，每个 Bucket 自带 `sync.RWMutex`；
     - 客户端通过 `hash(userID) % 32` 定位所属桶，并发注册、注销、发送互不影响。
  3. **广播性能优化 (Marshal-Once)**：
     - 针对全服/群广播，网关层提供 `Broadcast(msgBytes []byte)` 方法，消息由上层**单次序列化**为二进制后传入，网关层只负责内存拷贝分发，CPU 零重复编解码开销。
  4. **对外暴露接口 (GatewayEmitter)**：
     ```go
     type GatewayEmitter interface {
         SendToUser(userID string, msg []byte) bool
         Broadcast(msg []byte)
         KickUser(userID string, reason string)
         IsOnline(userID string) bool
     }
     ```

### 层级 3：路由与策略调度层 (Router & Dispatcher Layer)
- **代码位置**：`internal/router/`
- **核心接口**：`RelayStrategy`（策略模式）
- **核心职责**：
  1. **消息信封分发**：根据 `WsMessage.Type` 将消息分发至具体 Handler：
     - `CHAT` -> 公共聊天分发器
     - `PRIVATE_CHAT` -> 私聊分发器
     - `HEARTBEAT_PING` -> 立即回复 `HEARTBEAT_PONG`
     - `ACK` -> 确认处理
     - `SIGNALING_*` -> 信令策略调度器
  2. **策略解耦 (Strategy Pattern)**：
     ```go
     type RelayStrategy interface {
         RoutePrivate(ctx *MessageContext) error
         RouteBroadcast(ctx *MessageContext) error
     }
     ```
     - **`CentralRelayStrategy`**（当前默认）：校验权限 -> 检查接收方在线状态 -> 投递网关发送通道 -> 异步推入落盘队列。
     - **`P2PStrategy`**（预留）：校验双方 P2P 能力 -> 通过统一信道透传 SDP / Candidate 信令 -> 客户端协商建立直连通道。

### 层级 4：业务逻辑层 (Business Logic Layer)
- **代码位置**：`internal/logic/`
- **模块细分**：
  - `auth/`：负责密码 bcrypt 加密、验证、JWT 构造与解析。
  - `user/`：用户资料修改、头像格式/大小校验与落地。
  - `friend/`：处理好友申请流转、好友列表组装、好友私聊合规性判断。
  - `admin/`：管理员专属业务、封禁踢人、系统统计。
- **解耦特性**：
  - 业务层完全不依赖 HTTP（Gin）或 WebSocket（Gorilla），入参均为纯 Go Struct，返回值均为纯数据与 Error。
  - 既可以被 HTTP Controller 调用，也可以被 WebSocket Router 调用，具备极高的复用性与可测试性。

### 层级 5：异步存储持久化层 (Async Store Layer)
- **代码位置**：`internal/store/`
- **核心职责**：
  1. **Repository 接口解耦**：
     - 暴露 `UserRepository`、`FriendshipRepository`、`MessageRepository` 接口，屏蔽底层 GORM 与 SQLite 细节。
  2. **异步削峰管道 (`AsyncBatchWriter`)**：
     - `SaveMessageAsync(msg *model.Message)` 仅仅是向内部定长 Channel 发送指针；
     - 后台 `batchWorker` 独立轮询，聚批写入 SQLite，开启 WAL 事务；
     - 确保 40G 消息写入时主业务链路 0 阻塞。

---

## 3. 中间件管道体系设计 (Middleware Pipelines)

系统在两处关键链路设置中间件拦截机制：**HTTP 控制面管道** 与 **WebSocket 消息级管道**。

### 3.1 HTTP / RESTful 接口中间件链路
所有 RESTful API 经过标准的 Gin 中间件链路：

1. **`RecoveryMiddleware`**：全局捕获 Panic，记录堆栈日志，向前端统一返回 500 JSON。
2. **`CorsMiddleware`**：规范处理跨域请求（CORS），处理 `OPTIONS` 预检与 Header 放行。
3. **`TraceLogMiddleware`**：基于 Zap 的请求审计日志，记录请求 Method、Path、耗时、状态码、客户端 IP。
4. **`JWTAuthMiddleware`**：
   - 提取 `Authorization: Bearer <token>`；
   - 校验有效性并将 `UserID`, `Username`, `Role` 写入 `gin.Context`；
   - 未登录直接返回 `401 Unauthorized`。
5. **`AdminAuthMiddleware`**（管理员专属拦截器）：
   - 在 JWT 校验通过的基础上，核验 `Role == "admin"`；
   - 非管理员调用直接拦截并返回 `403 Forbidden`。

### 3.2 WebSocket 长连接消息拦截中间件链 (Interceptor Chain)
WebSocket 连接不仅建立时鉴权，每条收到的 `WsMessage` 在被 Router 处理前同样经过拦截器链：

```go
type Interceptor func(ctx *MessageContext, next func() error) error
```

1. **`RateLimitInterceptor`（限流拦截）**：
   - 针对单个 UserID 使用令牌桶算法限流（例如每秒最多发送 10 条消息）；
   - 超频时直接丢弃并向发送端下发 SYSTEM 警示帧，防止客户端恶意刷屏打爆服务端。
2. **`SecurityIdentityInterceptor`（防伪造拦截）**：
   - 强制将从二进制解析出的 `from_uid` 覆盖为当前长连接绑定的 `Session.UserID`；
   - 杜绝恶意客户端篡改二进制协议冒名顶替他人发消息。
3. **`UserStatusInterceptor`（状态封禁拦截）**：
   - 检查当前用户是否已被管理员封禁或禁言；
   - 若被封禁，中断后续转发逻辑，并通知网关主动踢其下线。
4. **`FriendshipCheckInterceptor`（私聊关系拦截）**：
   - 对于 `PRIVATE_CHAT` 类型的消息，调用好友服务校验双方是否存在合法好友关系；
   - 若已被对方拉黑或非好友，阻断转发并回送“对方不是你的好友”提示。

---

## 4. 目录结构物理映射

结合上述解耦规范，工程的 `internal/` 目录结构确立如下：

```text
internal/
├── handshake/         # [层级1] 握手升级、Pre-Auth、Origin 校验
├── gateway/           # [层级2] 分片连接池、读写泵、心跳、单次序列化广播
├── router/            # [层级3] 消息调度器、Relay/P2P策略插槽、消息拦截器
├── logic/             # [层级4] 纯业务领域服务 (Auth/User/Friend/Admin)
│   ├── auth/
│   ├── user/
│   ├── friend/
│   └── admin/
├── store/             # [层级5] 数据模型、Repository 接口、SQLite WAL、异步批量写
├── middleware/        # HTTP 级中间件 (JWT, AdminAuth, CORS, Logger, Recovery)
└── config/            # config.toml 映射与启动注入
```
