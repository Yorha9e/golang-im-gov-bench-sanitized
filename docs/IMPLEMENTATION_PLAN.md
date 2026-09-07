# Golang IM Neo System 分阶段实施计划与任务拆分总纲

本文档是经过**19 项缺陷排查、代码级交叉审查（code-critic）以及 MOA 多模型交叉辩论**后的最终定稿落地路线。所有任务均严格遵循**“Gate-0 首日实施门禁”**与**单一真实来源（SSOT）**契约。

---

## 阶段 0：Gate-0 门禁实施与工程初始化（Day 1，绝对铁律）

在进入正式编码前，必须完成以下 **5 项 Gate-0 修正与环境初始化**，彻底杜绝底层协议与持久化隐患。

### 任务清单：
1. **初始化 Go 工程骨架与依赖**
   - `go mod init golang-im-neo-system`
   - 安装核心依赖：`gin`, `gorilla/websocket`, `google.golang.org/protobuf`, `gorm.io/gorm`, `gorm.io/driver/sqlite`, `golang-jwt/jwt/v5`, `pelletier/go-toml/v2`, `uber/zap`, `golang.org/x/crypto/bcrypt`, `google/uuid`。
2. **编写并编译 Protobuf 协议 (`proto/message.proto` & `message.options`)**
   - 落实 **Gate 0-1**：补齐 `stanza_id` 字段；
   - 落实 **Gate 0-2**：落实 `UNIQUE(cov_id, stanza_id)` 库层幂等规范；
   - 落实 **Gate 0-5**：提供 ESP32 专属 Nanopb `.options`（`from_uid`, `to_uid`, `content`, `stanza_id`, `extra`, `payload` 全面定长封顶，彻底 Zero-malloc）。
3. **确立 `config.toml` 配置体系与 SuperAdmin 种子注入**
   - 定义 `[server]`, `[security]`, `[database]`, `[admin]` 配置区块；
   - 实现启动时自动检测管理员账号，通过 bcrypt 哈希注入数据库。
4. **建立内存会话发号器与持久化水线机制 (CovSeq Allocator)**
   - 落实 **Gate 0-5**：实施“先落库（写入会话水线水位 +1000），再内存发号（Sync-DB-First）”原则，确保断电重启永不回退。
5. **确立持久化与安全埋点**
   - 落实 **Gate 0-3**：启用 `PRAGMA synchronous = FULL`，确保批量事务物理落盘；
   - 落实 **Gate 0-4**：网关慢连接背压熔断机制与全局 `SetReadLimit(64KB)`。

---

## 阶段 1：中心化聊天核心骨架（MVP 闭环）

**目标**：跑通用户注册登录、WebSocket 鉴权握手、中心代理转发、异步落盘与基础命令行客户端通信。

### 任务拆分：
1. **存储底座层 (`internal/store/`)**
   - 建立 GORM 模型（User, UserSession, Friendship, Conversation, Message, MediaAsset）。
   - 实现单写连接池 (`MaxOpenConns = 1`) + 读连接池 (`MaxOpenConns = 20`)。
   - 实现异步批量落盘队列（Channel 容量 10,000，批量 Worker 100条/50ms）。
   - 实现**批量事务零行回查（`RowsAffected == 0` / `RETURNING`）并重放旧 ACK**的幂等机制。
2. **账户与安全层 (`internal/logic/auth/` + `internal/middleware/`)**
   - 实现用户注册（bcrypt 加盐哈希）、登录（双 Token 签发：AT 2h + RT 14d）。
   - 实现 HTTP `JWTAuthMiddleware` 与 `AdminAuthMiddleware`。
   - 实现 **WebSocket 一次性 Ticket 握手接口**（`POST /api/v1/auth/ticket`，防 URL 泄露 JWT）。
3. **接入与网关层 (`internal/handshake/` + `internal/gateway/`)**
   - 实现 WebSocket 升级逻辑与 Origin 校验。
   - 实现 32 分片并发连接池（`ShardedBucketManager`）。
   - 实现读写泵分离（`readPump` / `writePump`），30s Ping/Pong 心跳。
   - 落实 **Gate 0-4**：实现 `select default` 非阻塞慢连接熔断踢出机制。
4. **路由与调度层 (`internal/router/`)**
   - 实现 `CentralRelayStrategy`（私聊/公聊路由分发）。
   - 落实好友私聊拦截器（基于内存 LRU 缓存）。
   - 落实 **Gate 0-1**：落实 `cov:<min_uid>:<max_uid>` 冒号规范字典序解析。
5. **基础命令行客户端 (`cmd/client/`)**
   - 实现简单的注册、登录、连接长连接、发送公聊与私聊消息，验证 ACK 与去重逻辑。

### 里程碑验收（DoD - Definition of Done）：
- [ ] 双开命令行客户端，私聊消息收发延迟 < 10ms，无全局锁竞争；
- [ ] 服务器断电/`kill -9` 模拟测试：重启后不丢已 ACK 的消息，发号器不重复，客户端无主键冲突；
- [ ] ESP32-C3 模拟连接（通过 256 字节截断裁剪）正常接收消息不 OOM。

---

## 阶段 2：用户资产与好友管理体系

**目标**：实现完整的双向好友系统、用户头像与静态资源服务、纯后端 RBAC 管理员管理接口。

### 任务拆分：
1. **好友系统 (`internal/logic/friend/`)**
   - 实现好友申请、审批、拒绝、删除接口；
   - 落实**部分唯一索引（`WHERE deleted_at IS NULL`）与 UPSERT 状态复活**，杜绝互删后无法重加的死锁；
   - 实现好友申请与同意的 WebSocket 实时推送通知（`FRIEND_APPLY_NOTIFY`）。
2. **资源与多媒体层 (`internal/logic/media/`)**
   - 实现独立 HTTP 文件上传接口（`multipart/form-data`），生成全局唯一 `mid`；
   - 严格限制头像大小（≤ 2MB）与格式白名单；
   - 落实 `access_level` 私有与公有资源访问隔离，私密附件必须鉴权。
3. **管理员后台接口 (`internal/logic/admin/`)**
   - 实现封禁用户（`token_version` 递增、网关精准掐断）、系统全局广播；
   - 实现细粒度 Session 精准踢出（踢桌面不踢 ESP32-C3）。

### 里程碑验收：
- [ ] 好友流转闭环（申请、通过、拒绝、删除、重新申请复活）全部通过；
- [ ] 上传头像并即时生效；
- [ ] 管理员在后台封禁用户，对方在 100ms 内被断开所有连接且无法重连。

---

## 阶段 3：极端跨端适配与 ESP32-C3 极简工程

**目标**：完成 ESP32-C3 硬件端原型接入，验证极限制约下的稳定性。

### 任务拆分：
1. **Nanopb 交叉编译与代码生成**
   - 基于 `proto/message.proto` 与 `message.options` 编译生成 ESP32-C3 静态定长 C 代码。
2. **ESP32-C3 通信原型工程**
   - 基于 Arduino / ESP-IDF + `esp_websocket_client` 实现轻量连接。
   - 验证单帧严格在 256 字节内，端到端收发私聊与心跳保活。
   - 验证**设备大类共存矩阵**：桌面端登录不会踢掉 ESP32 连接。

### 里程碑验收：
- [ ] ESP32-C3 设备接入网络并稳定收发 Protobuf 二进制消息；
- [ ] ESP32-C3 设备常驻运行 24 小时无内存泄漏与堆碎片化重启。

---

## 阶段 4：群聊、个人主页与 P2P 直连扩展

**目标**：实现高级功能（群聊扇出、个人主页多媒体展示与 B 站解析），预留并激活 P2P STUN 信令通道。

### 任务拆分：
1. **群聊服务 (`internal/logic/group/`)**
   - 实现群组创建、加群、退群与成员角色管理；
   - 实现服务端多播扇出（Fan-out），包括**回推发送者本人一份**用于时间线同步；
   - 落实群聊历史拉取的群成员鉴权分支。
2. **个人主页与 B 站解析 (`internal/logic/media/`)**
   - 实现个人动态图文发布接口；
   - 实现 B 站 BV 号提交接口，后台 Worker 异步解析标题、封面 URL 与播放地址，强缓存入库（**坚决防 SSRF**）。
3. **P2P 信令通道激活 (`internal/router/`)**
   - 扩展 `P2PStrategy`，在统一长连接信道透传 WebRTC SDP / ICE Candidate 信令；
   - 实现客户端打洞直连与失败回退中心化策略。

### 里程碑验收：
- [ ] 百人群聊压力测试无单点阻塞；
- [ ] 个人主页成功展示 B 站解析卡片；
- [ ] 双端在同一局域网下成功建立 WebRTC P2P 直连通信。

---

## 总结与准备

本计划将每个阶段的交付物、技术栈依赖、以及 Gate-0 绝对铁律完全对齐。我们现在可以正式从 **阶段 0（初始化工程与编译 Protobuf）** 或 **阶段 1（编写底层网关与存储代码）** 开始动起手来。

请问你希望从哪个阶段或哪个具体模块开始动工？