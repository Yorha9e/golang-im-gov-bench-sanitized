# Golang IM Neo System 最终系统交付与全景技术复盘文档

---

## 1. 系统工程状态总览 (System Overview)

本系统已通过多轮严格的**需求对齐、架构分层解耦、MOA 多模型辩论裁决（Slot 1~4 全员签字通过）、Tower 自动化流水线分阶段交付与 Review 盲审、以及针对安全漏洞的深度加固**，实现了完整工业级高可用架构。

- **运行状态**: 后端服务已成功启动并在后台监听 **`0.0.0.0:8080`**
- **健康检查探针**: `http://127.0.0.1:8080/health` (HTTP 200 `{"status":"ok"}`)
- **局域网访问地址**: `http://10.208.133.192:8080` (支持跨设备与开发机访问)
- **代码库测试覆盖**: 14 个核心子包、100+ 个单元测试与端到端跨阶段集成测试 **100% 全部通过 (PASS)**

---

## 2. 全阶段交付成果与能力矩阵 (Capability Matrix)

```text
=========================================================================================================
                                   Golang IM Neo System 全景架构拓扑
=========================================================================================================
  【客户端多端生态】
   - Web / PC 桌面交互端 (全功能动态、好友、群聊、监控)
   - ESP32-C3 极简嵌入式硬件 (8MB Flash / 400KB SRAM, Nanopb Zero-malloc 1066B, 硬件与桌面共存不互踢)
                                             │
                       ┌─────────────────────┴─────────────────────┐
                       │ WebSocket 二进制 Protobuf (WsMessage 9字段) │ 独立 HTTP 资源通道 (RESTful)
                       ▼                                           ▼
   ┌───────────────────────────────────────────────┐ ┌───────────────────────────────────────────────┐
   │ 【Layer 1: 握手与网关层 (Handshake & Gateway)】 │ │ 【Layer 3: 业务领域逻辑层 (Logic Services)】     │
   │  • 一次性 Ticket 30s 握手鉴权 (防 Token 泄露)    │ │  • Auth: bcrypt (Cost=10), 双Token (AT+RT)  │
   │  • 32 分片并发连接池 (ShardedBucketPool)       │ │  • Friend: 物理双向双行, UPSERT 状态复活     │
   │  • 读写泵分离 (Read/WritePump) + 30s 心跳      │ │  • Group: 成员角色权限, 禁言, 扇出与时间线   │
   │  • 慢连接背压熔断 (select default)             │ │  • Media: 独立上传, mid 秒传, public/private │
   │  • Hardware 256B UTF-8 安全截断适配            │ │  • Profile: 个人资料修改, 动态, 链接预览插槽 │
   └───────────────────────┬───────────────────────┘ │  • User: 通讯录广场全员发现, 模糊搜索白名单  │
                           │                         │  • Admin: RBAC 封号, 精准踢下线, 监控看板     │
                           ▼                         └───────────────────────┬───────────────────────┘
   ┌───────────────────────────────────────────────┐                         │
   │ 【Layer 2: 路由调度层 (Router & Dispatcher)】   │                         │
   │  • CentralRelayStrategy: 中心化代理转发落盘   │                         │
   │  • P2P WebRTC 信令旁路透传 (零持久化, 零污染) │                         │
   │  • 拦截器链: 令牌桶限流, 身份保真, 好友LRU校验  │                         │
   └───────────────────────┬───────────────────────┘                         │
                           │                                                 │
                           ▼                                                 ▼
   ┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
   │ 【Layer 4: 异步持久化存储层 (Async Persistence Store Layer)】                                   │
   │  • 内存 Channel 削峰队列 (容量 10,000) ── 请求微秒级响应                                          │
   │  • 单写连接池 (MaxOpenConns=1) ── 彻底根除 SQLite 并发锁冲突 (database is locked)               │
   │  • 自适应批量落盘 Worker (100条 / 50ms) + 事务提交成功后精准回显 ACK                              │
   │  • SQLite 3.45+ (WAL 模式) + PRAGMA synchronous = FULL (保障物理断电安全)                        │
   │  • 部分唯一索引 uq_cov_stanza WHERE stanza_id != '' (空 stanza 安全入库, 非空 stanza 严格幂等)  │
   │  • 水线发号器 (Sync-DB-First: 步长1000先落库再内存发号, 崩溃重启绝不回退)                       │
   └─────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. 全量修复与安全加固清单 (Vulnerability Hardening Log)

针对系统多轮审查中发现的所有缺陷，已全部在主分支完成物理闭环：

1. **Gate-0 基础缺陷修复**：
   - 补齐 Protobuf `stanza_id = 9` 字段，实现端到端 ACK 闭环；
   - 确立 `Sync-DB-First` 水线发号器，彻底杜绝服务器重启后 Seq 重复冲突；
   - 锁定 `PRAGMA synchronous = FULL`，确保批量提交时 WAL 尾部物理刷盘；
   - 确立 `DeviceClass` 共存矩阵，保证桌面登录绝不踢掉常驻的 ESP32 硬件。
2. **Stage 1 ~ Stage 4 业务缺陷修复**：
   - **好友死锁根除**：物理双向双行 + `WHERE deleted_at IS NULL` 部分索引 + UPSERT 状态复活；
   - **多媒体权限隔离**：头像与主页动态走 `public` 快速访问，私聊附件走 `private` 强鉴权；
   - **P2P 信令旁路纯内存透传**：`Seq=0` 且不写入异步落盘队列，40GB 数据库零垃圾污染；
   - **群聊服务端扇出 (Fan-out)**：包含发送者本人回推（Echo-to-Sender），结合 `stanza_id` 时间线完美对齐；
   - **Nanopb Zero-malloc 静态定长**：ESP32-C3 结构体仅 1066 字节，纯栈上解码，网关 256 字节安全截断。
3. **最新深度安全加固 (Critic Audit Hardening)**：
   - **【F1 High】空 stanza 部分索引**：将唯一索引设为 `WHERE stanza_id != ''`，空 stanza 作为全新消息顺畅入库，非空 stanza 严格去重；
   - **【F2 High】群成员权限即时失效**：在 `GroupService`（踢人/退群/解散）中注入 `Invalidator`，操作成功瞬间切断路由层 60s 缓存；
   - **【F3 Medium】Ticket 定时清理协程**：后台 1 分钟巡检自动清理过期未核销票据，杜绝内存缓慢累积；
   - **【F4 Low】登录防用户名枚举与耗时平滑**：引入虚拟 `dummyBcryptHash` 对齐时间特征，统一返回 `20003` 错误码；
   - **【IDOR 拦截】群聊历史鉴权闭环**：通用历史漫游接口强制校验 `group.IsMember`，非群成员一律抛出 `403 / 40002` 阻断。

---

## 4. 全量对外 API 契约速查 (Cheat Sheet)

### 4.1 核心 RESTful 端点汇总

| 功能分类 | HTTP Method & Path | 鉴权要求 | 核心参数与说明 |
| :--- | :--- | :--- | :--- |
| **基础健康检查** | `GET /health` | 无 (公开) | 返回服务运行状态与 Uptime 秒数 |
| **用户注册** | `POST /api/v1/auth/register` | 无 (公开) | `{"username":"...", "password":"..."}` (≥8位) |
| **用户登录** | `POST /api/v1/auth/login` | 无 (公开) | 返回 `access_token`, `refresh_token`, `user_id`, `session_id` |
| **Token 刷新** | `POST /api/v1/auth/refresh` | 无 (公开) | 单次轮换换取新 AccessToken |
| **申请 WS Ticket**| `POST /api/v1/auth/ticket` | JWT | 返回 30s 一次性握手凭据 |
| **用户通讯录广场**| `GET /api/v1/users` | JWT | `page`, `limit` (≤50), `keyword` (模糊搜索) |
| **好友列表** | `GET /api/v1/friends` | JWT | 返回双向好友列表 |
| **待处理申请** | `GET /api/v1/friends/pending` | JWT | 返回收到的好友申请 |
| **发起好友申请** | `POST /api/v1/friends/apply` | JWT | `{"target_username":"...", "remark":"..."}` |
| **审批好友申请** | `POST /api/v1/friends/respond` | JWT | `{"target_user_id":"...", "action":"accept/reject"}` |
| **解除好友关系** | `DELETE /api/v1/friends/:friend_id`| JWT | 双向软删除 |
| **统一消息漫游** | `GET /api/v1/messages/history` | JWT | `cov_id` (必填), `before_seq`, `limit` (私聊/群聊带强权限校验) |
| **私聊漫游别名** | `GET /api/v1/messages/private/:uid/history` | JWT | 自动构造私聊会话并返回单调递增历史 |
| **大厅漫游别名** | `GET /api/v1/messages/hall/history` | JWT | 返回公共大厅历史 |
| **创建群聊** | `POST /api/v1/groups` | JWT | `{"name":"...", "notice":"..."}` |
| **我的群列表** | `GET /api/v1/groups` | JWT | 返回当前用户加入的所有群 |
| **群成员/加退群**| `GET /members`, `POST /join`, `POST /leave`, `DELETE /members/:uid` | JWT | 包含成员角色与踢人操作 |
| **群内禁言/解禁**| `PATCH /api/v1/groups/:id/members/:uid/mute` | JWT | 群主/管理员权限 |
| **群历史消息** | `GET /api/v1/groups/:id/history` | JWT | `before_seq`, `limit` (严格核验群成员身份) |
| **多媒体文件上传**| `POST /api/v1/media/upload` | JWT | `multipart/form-data`，返回全局不可变 `mid` 与 URL |
| **公开个人主页** | `GET /api/v1/profile/:username` | 无 (公开) | 返回资料、签名、头像及动态列表 |
| **修改个人资料** | `PUT /api/v1/profile` | JWT | 更新 `nickname`, `signature`, `avatar_url` |
| **发布/删除动态**| `POST /profile/posts`, `DELETE /profile/posts/:id` | JWT | 支持 `text`, `image`, `video`, `bilibili` |
| **动态外链跳转** | `GET /api/v1/posts/:post_id/card` | 无 (公开) | 返回预留的链接与 B 站预览卡片 JSON |
| **系统监控看板** | `GET /api/v1/admin/stats` | JWT + Admin | 返回 Server/Gateway/Store/Counts 完整运行指标 |
| **全服用户治理** | `GET /api/v1/admin/users` | JWT + Admin | `page`, `limit`, `status`, `keyword` 全员管理表格 |
| **管理员封禁/踢人**| `POST /users/:id/ban`, `POST /sessions/:id/kick` | JWT + Admin | 封禁即时断连 / 单 Session 精准踢出 |
| **全服系统广播** | `POST /api/v1/admin/broadcast` | JWT + Admin | `{"content":"..."}` 全服扇出推送 |

### 4.2 WebSocket 长连接协议 (`ws://127.0.0.1:8080/ws?ticket=<TICKET>`)
- 二进制 Protobuf 传输，消息结构 `WsMessage` 包含 9 个标准字段；
- 支持 `HEARTBEAT_PING/PONG` (30s)、`CHAT` (大厅公聊)、`PRIVATE_CHAT` (好友私聊)、`GROUP_CHAT` (群聊)、`SIGNALING_OFFER/ANSWER/CANDIDATE` (P2P 直连信令)、`ACK` (送达确认) 与 `FRIEND_APPLY/ACCEPT_NOTIFY` (长连接实时推送)。

---

## 5. 项目工程目录清单

```text
golang-im-neo-system/
├── cmd/
│   ├── server/                     # 服务端启动入口 (go run ./cmd/server)
│   └── client/                     # 全功能 CLI 客户端与测试工具 (imcli)
├── internal/
│   ├── app/                        # 顶层应用装配与跨阶段端到端测试
│   ├── config/                     # config.toml 解析与种子管理员注入
│   ├── gateway/                    # 32分片连接池、读写泵、心跳、背压熔断、硬件截断
│   ├── handshake/                  # WebSocket 协议升级、Ticket 核销与 Origin 校验
│   ├── logic/                      # 纯业务领域服务层 (零网络框架依赖)
│   │   ├── admin/                  # 管理员封号、精准踢人、全服广播、监控指标
│   │   ├── auth/                   # bcrypt 鉴权、双 Token 轮换、一次性 Ticket 巡检
│   │   ├── friend/                 # 双向双行好友流转、UPSERT 状态复活、实时通知
│   │   ├── group/                  # 群创建、成员角色、禁言、成员缓存即时失效
│   │   ├── media/                  # 独立文件上传、mid 秒传去重、访问级别隔离
│   │   ├── message/                # 大厅与私聊历史消息漫游、权限过滤
│   │   ├── profile/                # 个人主页资料、图文动态发布、B站链接卡片跳转
│   │   ├── session/                # 会话元数据与 Sync-DB-First 水线发号器
│   │   └── user/                   # 全员通讯录发现与模糊搜索
│   ├── middleware/                 # JWT 鉴权、AdminAuth RBAC、CORS 跨域、Recovery
│   ├── router/                     # 消息调度器、中心化代理、P2P信令旁路、好友LRU
│   └── store/                      # 40GB SQLite WAL、单写连接池、异步批量落盘
├── proto/                          # 消息协议 Protobuf 定义及代码生成
│   ├── message.proto               # 核心协议源文件 (9 字段 SSOT)
│   ├── message.options             # ESP32 专属 Nanopb 静态定长约束 (Zero-malloc)
│   ├── message.pb.go               # Go 生成代码
│   └── nanopb/                     # Nanopb 0.4.9.1 静态 C 运行时与生成的 C 结构体
├── esp32/                          # ESP32-C3 ESP-IDF 硬件客户端原型工程
├── docs/                           # 需求、架构设计、数据库规范、测试文档与交接规范
├── frontend/                       # 🌟 独立前端工程 (React / TypeScript / Tailwind)
├── config.toml                     # 系统主配置文件
└── go.mod                          # Go 依赖清单 (Go 1.22+)
```

---

## 6. 收尾总结

至此，**Golang IM Neo System 的全部核心与扩展后端架构已 100% 建设完毕、经过多重严格审计加固、并通过全量自动化测试验证**！

系统目前处于**后台持续平稳运行状态**，随时等待前端界面的接入与全功能联调！
