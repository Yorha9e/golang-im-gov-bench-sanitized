# Golang IM Neo System 需求对齐与系统架构设计文档 (终审合入版)

## 1. 需求基准对齐清单 (含 19 项漏洞修复对齐)

| 序号 | 核心需求 | 详细设计与实现标准 (经 Critic 修复闭环) | 阶段规划 |
| :--- | :--- | :--- | :--- |
| **1** | **中心化代理转发与生命周期** | 服务端全权接管 WebSocket 读写生命周期（Ping/Pong 30s 心跳、慢连接背压熔断、消息持久化与状态同步）。采用**单写连接 + 批量事务写入**，**严格在事务成功提交后回显 ACK**，彻底消灭“假 ACK”与断电丢数据。 | 阶段一（核心） |
| **2** | **预留 P2P 扩展接口** | 统一复用同一条长连接作为信令通道。抽象 `RelayStrategy` 接口（默认 `CentralRelayStrategy`，预留 `P2PStrategy`）。信令消息（`SIGNALING_*`）走**纯内存旁路转发，绝不触发持久化**。 | 阶段一（接口预留）<br>阶段四（实现） |
| **3** | **好友系统（增删改查）** | **物理双向双行存储**（A->B 与 B->A 各占一行）。采用**部分唯一索引 (`WHERE deleted_at IS NULL`)** 与 **UPSERT / 状态复活逻辑**，彻底杜绝删好友后无法重新申请的死锁，单列索引极速查询好友列表。 | 阶段二 |
| **4** | **个人主页多媒体展示与 B 站解析** | 用户动态流、文字与公开媒体。资源区分 `public` 与 `private`。B 站视频提交**严格做 `^BV[a-zA-Z0-9]{10}$` 正则白名单校验（防 SSRF）**，后台异步抓取并做 24h 强本地缓存，主页展示 100% 读本地库。 | 阶段四（最后做） |
| **5** | **管理员账户与纯后端鉴权** | `config.toml` 注入 `Root / SuperAdmin` 账号。鉴权中间件支持权限层级 (`role == "admin" || role == "superadmin"`)。支持向内存发布封禁黑名单，做到微秒级切断。 | 阶段二 |
| **6** | **群聊功能** | 服务端统一多播扇出（Fan-out），向所有在线成员投递（**包括回推发送者本人一份用于时间线同步**），客户端基于 `stanza_id` 幂等合并去重。 | 阶段四（高级功能） |
| **7** | **用户资产存储** | `Username` 即显示名（合一设计）；密码基于 `bcrypt`（Cost=10）加盐哈希；多媒体通过独立 HTTP 接口上传并生成全局唯一不可变主键 `mid`，消息帧仅传元数据容器。 | 阶段一/阶段二 |
| **8** | **极端跨端适配：ESP32-C3 (8MB Flash / 400KB SRAM)** | **设备大类共存矩阵**：`Interactive`（桌面）与 `Hardware`（ESP32）共存不互踢。提供 Nanopb 全字段定长 `.options`（`from_uid`, `to_uid`, `content`, `stanza_id`, `extra`, `payload` 全面显式封顶，做到真正的 **Zero-malloc 栈上解码**）。网关层对下发给 ESP32 的长消息自动安全截断至 256 字节。 | 阶段三专项适配 |
| **9** | **账户安全与双 Token 机制** | 短期 `access_token` (2h) + 长期 `refresh_token` (14d)。握手 context 严格绑定 `SessionID` 与 `DeviceClass`，支持细粒度精准踢出单个设备。长连接握手优先支持**一次性临时 Ticket 核销**，防 Token 泄漏在访问日志中。 | 阶段一（基础） |

---

## 2. 核心协议定义 (`proto/message.proto`) —— 单一真实来源 (SSOT)

```protobuf
syntax = "proto3";
package proto;
option go_package = "./proto";

enum MsgType {
  UNKNOWN = 0;
  HEARTBEAT_PING = 1;     // 客户端心跳
  HEARTBEAT_PONG = 2;     // 服务端心跳回执
  CHAT = 3;               // 公共大厅广播消息
  PRIVATE_CHAT = 4;       // 私聊消息
  SYSTEM_NOTICE = 5;      // 系统全局广播/通知
  ACK = 6;                // 消息确认回执 (带 stanza_id 与 seq)

  // 好友事件推送
  FRIEND_APPLY_NOTIFY = 10;   // 收到好友申请
  FRIEND_ACCEPT_NOTIFY = 11;  // 好友申请通过通知

  // 预留信令通道（供未来 STUN / WebRTC P2P 使用）
  SIGNALING_OFFER = 20;
  SIGNALING_ANSWER = 21;
  SIGNALING_CANDIDATE = 22;

  // 预留群聊通道
  GROUP_CHAT = 30;
}

message WsMessage {
  MsgType type = 1;
  int64 seq = 2;          // 会话内单调递增序号 (服务端分配；客户端发消息时置0，ACK及下发帧携带)
  string from_uid = 3;    // 发送方 UserID (网关鉴权后强制覆写，禁止客户端冒名)
  string to_uid = 4;      // 接收方 UserID / GroupID
  string content = 5;     // 文本内容 (裸 UTF-8，禁止尾随换行)
  int64 timestamp = 6;    // 服务端物理时间戳 (毫秒 ms)
  bytes payload = 7;      // 二进制透传载荷 (预留信令 SDP / ICE，ESP32定长 256 字节)
  string extra = 8;       // 扩展属性 (JSON: 阅后即焚参数、媒体元数据，定长 128 字节)
  string stanza_id = 9;   // ★ 关键字段：客户端生成的防重/ACK关联 ID (UUID/NanoID，定长 64 字节)
}
```

---

## 3. 会话发号器与可靠性闭环 (Restart-Safe Allocator)

1. **持久化水线机制 (Persistent Watermark)**：
   - 内存发号器为每个会话维持原子计数器，但在数据库中以 **步长 1000** 批量预分配水线；
   - 服务端崩溃重启后，直接从 `watermark + 1000` 重新开始发号，**永远只向前跳号，绝不后退**，彻底消除客户端主键冲突与整批回滚。
2. **入库后回显 ACK 铁律**：
   - 消息投递到异步 Channel 缓冲区 -> 批量事务写入 SQLite WAL -> **事务成功提交的一瞬间，批量推回 ACK(stanza_id, seq, timestamp)**。
   - 客户端收到 ACK 才置为“发送成功”，杜绝假 ACK。
3. **去重滑动窗口 (Deduplication Window)**：
   - 内存维护每个活跃会话最近 100 条 `stanza_id -> seq`；
   - 客户端超时重发时，若命中缓存，直接重放旧 ACK，坚决不二次发号、不重复入库、不重复转发。
