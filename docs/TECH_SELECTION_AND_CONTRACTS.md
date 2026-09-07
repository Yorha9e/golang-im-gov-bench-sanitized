# Golang IM Neo System 接口契约与 Nanopb 规范 (终审定稿版)

本文档是系统所有对外 RESTful 接口、WebSocket 长连接协议、以及嵌入式 Nanopb 约束的**唯一真实来源 (SSOT)**。

---

## 1. Nanopb 物理定长契约 (`proto/message.options`) —— 彻底实现 Zero-malloc

针对 ESP32-C3 极限制约，对 `proto/message.proto` 的所有变长字段强制物理定长约束，完全消除 `pb_callback_t` 和 `malloc`：

```protobuf
// proto/message.options
proto.WsMessage.from_uid     max_size:36
proto.WsMessage.to_uid       max_size:36
proto.WsMessage.content      max_size:512
proto.WsMessage.payload      max_size:256
proto.WsMessage.extra        max_size:128
proto.WsMessage.stanza_id    max_size:64
```

- **网关层设备适配器 (Gateway Device Adapter)**：
  - 当下发目标为 `Hardware`（ESP32）连接时，服务端对 `content` 执行安全截断（上限 256 字节，超出追加 `...[长消息截断]`），绝不下发超大变长数据包。

---

## 2. 统一 RESTful 接口契约与安全性闭环

统一响应格式：
```json
{
  "code": 0,          // 0 表示成功，非 0 为业务错误码
  "msg": "success",
  "data": {}
}
```

### 2.1 账户与双 Token 会话
- **POST `/api/v1/auth/register`**：用户注册
  - 请求：`{ "username": "alice", "password": "secure_password" }`
  - 响应：`{ "code": 0, "data": { "user_id": "u20250329abc", "username": "alice" } }`
- **POST `/api/v1/auth/login`**：用户登录
  - 请求：`{ "username": "alice", "password": "...", "device_class": "interactive", "device_name": "Chrome" }`
  - 响应：`{ "code": 0, "data": { "access_token": "eyJ...", "refresh_token": "rt_...", "user_id": "u20250329abc", "session_id": "s_123" } }`
- **POST `/api/v1/auth/refresh`**：换取新 AccessToken（带 Session 校验与轮换防并发保护）
  - 请求：`{ "refresh_token": "rt_...", "session_id": "s_123" }`
  - 响应：`{ "code": 0, "data": { "access_token": "eyJ..." } }`
- **POST `/api/v1/auth/ticket`**：申请 WebSocket 一次性握手票据（防 JWT 在 URL query 泄露）
  - Header: `Authorization: Bearer <access_token>`
  - 响应：`{ "code": 0, "data": { "ticket": "tkt_30s_expiry_random_string" } }`

### 2.2 好友管理接口 (带双向权限校验)
- **GET `/api/v1/friends`**：查询我的好友列表
  - Header: `Authorization: Bearer <access_token>`
  - 走单列索引 `WHERE user_id = ? AND status = 'accepted' AND deleted_at IS NULL`，极速响应。
- **POST `/api/v1/friends/apply`**：发起申请（带 UPSERT 状态复活逻辑，防死锁）
  - 请求：`{ "target_username": "bob", "remark": "我是 Alice" }`
- **POST `/api/v1/friends/respond`**：审批申请
  - 请求：`{ "target_user_id": "u_bob", "action": "accept" }` (`accept` / `reject`)
- **DELETE `/api/v1/friends/:friend_id`**：删除好友（软删除双方记录）

### 2.3 历史消息拉取 (严格好友与参与者鉴权)
- **GET `/api/v1/messages/history`**：增量拉取历史
  - 参数：`cov_id=cov:u1:u2&since_seq=100&limit=50`
  - **安全拦截（修复 F10 漏洞）**：必须首先核验当前登录人是否为该会话的成员（`u1` 或 `u2`），且若为单聊会话必须核验双方当前是否互为好友，否则坚决拒绝返回 `403 Forbidden`！

### 2.4 管理员专有接口 (RBAC 拦截 `admin` 与 `superadmin`)
- **POST `/api/v1/admin/users/:user_id/ban`**：封禁用户（递增 `token_version` 并广播网关掐断连接）
- **POST `/api/v1/admin/sessions/:session_id/kick`**：精准踢掉单个会话（不影响 ESP32 硬件设备）
- **POST `/api/v1/admin/broadcast`**：全服系统公告广播

### 2.5 长连接握手接入
- **GET `/ws?ticket=tkt_...`**：升级 WebSocket
  - 服务端握手层只验证并一次性核销 Ticket，提取绑定好的 `HandshakeContext{UserID, Username, Role, SessionID, DeviceClass}`，无缝交接给网关。

---

## 3. 全量业务错误码表 (Standard Error Codes)

| 错误码 | 标识常量 | 说明与客户端处理指引 |
| :--- | :--- | :--- |
| **0** | `SUCCESS` | 操作成功 |
| **10001** | `ERR_PARAM_INVALID` | 请求参数缺失或校验失败 |
| **10002** | `ERR_UNAUTHORIZED` | 认证令牌无效或已过期，需重新登录 |
| **10003** | `ERR_FORBIDDEN` | 权限不足（非管理员或试图越权访问他人会话） |
| **20001** | `ERR_USER_NOT_FOUND` | 用户不存在 |
| **20002** | `ERR_USER_EXISTED` | 用户名已存在 |
| **20003** | `ERR_PASSWORD_INCORRECT` | 密码错误 |
| **20004** | `ERR_USER_BANNED` | 用户账号已被封禁 |
| **30001** | `ERR_FRIEND_NOT_FOUND` | 好友关系不存在或非好友，私聊阻断 |
| **30002** | `ERR_FRIEND_BLOCKED` | 已被对方拉黑 |
| **30003** | `ERR_FRIEND_ALREADY` | 已经是好友或已有待处理申请 |
| **40001** | `ERR_MEDIA_TOO_LARGE` | 文件超过大小限制 |
| **40002** | `ERR_MEDIA_TYPE_NOT_ALLOWED`| 文件格式不支持 |
| **40003** | `ERR_BILIBILI_INVALID_BVID` | BV 号格式错误（必须匹配 `^BV[a-zA-Z0-9]{10}$`） |
| **50001** | `ERR_INTERNAL_SERVER` | 服务端内部异常（已记录 Zap 堆栈） |
| **50002** | `ERR_GATEWAY_BUFFER_FULL` | 客户端接收过慢，网关写缓冲满已熔断 |
