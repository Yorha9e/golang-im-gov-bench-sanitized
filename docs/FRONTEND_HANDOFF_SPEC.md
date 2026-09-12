# Golang IM Neo System 前端开发与接口接线全景交接文档

> 本文档用于向独立的前端开发 Session / 工程师交接全套后端 RESTful API、WebSocket 二进制 Protobuf 协议、数据结构契约及 UI 组件蓝图。

---

## 1. 运行环境与端口服务 (Server Environment)

- **服务运行地址**: `http://127.0.0.1:8080` (HTTP API 与 WebSocket 统一端口)
- **配置文件**: `config.toml`
- **启动命令**: `go run ./cmd/server`
- **静态资源挂载**: 服务端默认将 `web/` 目录托管为静态资源，根路由 `GET /` 直接返回 `web/index.html`。
- **跨域支持 (CORS)**: 后端所有 `/api/v1/*` 接口已配置通用跨域支持，支持现代前端（Vite / React / Vue / 原生）在任意端口（如 `localhost:3000` / `localhost:5173`）进行跨域调用与联调。

---

## 2. 后端 RESTful 接口全景清单 (已全部通过集成测试验证)

所有接口统一返回标准 JSON 结构：
```json
{
  "code": 0,          // 0 表示成功，非 0 为业务错误码
  "msg": "success",   // 描述信息
  "data": {}          // 业务数据载荷
}
```

### 2.1 账户与鉴权模块 (`/api/v1/auth`)
> **特别说明**: 目前系统**未开放修改密码端点**。超级管理员密码在首次开机时由 `config.toml` 注入或清库重设。普通用户修改密码功能将在后续作为独立特性补充。

1. **用户注册**：`POST /api/v1/auth/register`
   - 请求体: `{"username": "alice", "password": "password123"}` (密码需 ≥ 8 位)
   - 响应数据: `{"user_id": "u_c1dd3a4b", "username": "alice"}`
2. **用户登录**：`POST /api/v1/auth/login`
   - 请求体: `{"username": "alice", "password": "password123", "device_class": "interactive", "device_name": "Web Chrome"}`
   - 响应数据: `{"access_token": "eyJ...", "refresh_token": "rt_...", "user_id": "u_c1dd3a4b", "session_id": "s_...", "role": "user"}`
3. **刷新 Token**：`POST /api/v1/auth/refresh`
   - 请求体: `{"refresh_token": "rt_...", "session_id": "s_..."}`
   - 响应数据: `{"access_token": "eyJ..."}`
4. **获取 WebSocket 握手票据 (Ticket)**：`POST /api/v1/auth/ticket`
   - Header: `Authorization: Bearer <access_token>`
   - 响应数据: `{"ticket": "tkt_ba93d7ba109df08467d5f2431abf0a89"}` (有效期 30 秒，一次性核销，防 URL 泄露 Token)

---

### 2.2 用户发现与通讯录广场 (`/api/v1/users`) (Header 带 JWT)
1. **全员发现与模糊搜索**：`GET /api/v1/users?page=1&limit=20&keyword=ali`
   - Header: `Authorization: Bearer <access_token>`
   - Query 参数: `page` (默认 1), `limit` (默认 20, 上限 50), `keyword` (支持用户名与昵称模糊匹配)
   - 响应数据:
     ```json
     {
       "code": 0,
       "msg": "success",
       "data": {
         "total": 150,
         "page": 1,
         "limit": 20,
         "users": [
           {
             "user_id": "u_05cc5f23",
             "username": "alice",
             "nickname": "Alice Wonderland",
             "avatar_url": "/api/v1/media/m_xxx",
             "signature": "探索极客 IM 的奥秘",
             "role": "user",
             "created_at": "2026-09-07T..."
           }
         ]
       }
     }
     ```

---

### 2.3 好友系统模块 (`/api/v1/friends`) (Header 带 JWT)
1. **获取好友列表**：`GET /api/v1/friends`
   - 响应: `{"friends": [{"user_id": "u_2", "username": "bob", "avatar_url": "", "signature": "", "remark": ""}]}`
2. **获取待处理申请列表**：`GET /api/v1/friends/pending`
   - 响应: `{"requests": [{"user_id": "u_2", "username": "bob", "remark": "我是Bob", "created_at": "..."}]}`
3. **发起好友申请**：`POST /api/v1/friends/apply`
   - 请求体: `{"target_username": "bob", "remark": "你好，交个朋友"}`
4. **审批好友申请**：`POST /api/v1/friends/respond`
   - 请求体: `{"target_user_id": "u_bob_id", "action": "accept"}` (`accept` 或 `reject`)
5. **解除好友关系**：`DELETE /api/v1/friends/:friend_id`

---

### 2.4 消息漫游与历史记录 (`/api/v1/messages`) (Header 带 JWT)
> **特别说明**: 服务端已实现发送者资料自动回填（Hydration），单条消息直接携带 `from_username`、`from_avatar`、`from_role`，无需客户端自行解析。

1. **统一历史消息漫游**：`GET /api/v1/messages/history?cov_id=cov:public:hall&before_seq=0&limit=50`
   - Query 参数: `cov_id` (会话唯一键), `before_seq` (游标seq, 0表示最新), `limit` (默认 50, 上限 100)
   - 响应数据:
     ```json
     {
       "code": 0,
       "msg": "success",
       "data": {
         "messages": [
           {
             "seq": 101,
             "from_uid": "u_58f2d6aa",
             "from_username": "yoru",
             "from_avatar": "/api/v1/media/m_xxx",
             "from_role": "user",
             "to_uid": "",
             "content": "hello world",
             "extra": "{}",
             "timestamp": 1788950000,
             "stanza_id": "stz_abc123",
             "content_type": 1
           }
         ],
         "has_more": false
       }
     }
     ```
2. **私聊历史别名路由**：`GET /api/v1/messages/private/:target_user_id/history?before_seq=0&limit=50`
3. **大厅历史别名路由**：`GET /api/v1/messages/hall/history?before_seq=0&limit=50`

---

### 2.5 群聊管理模块 (`/api/v1/groups`) (Header 带 JWT)
1. **创建群聊**：`POST /api/v1/groups`
   - 请求体: `{"name": "极客开发者交流群", "avatar_url": "", "notice": "欢迎交流 Go 与 IM 技术"}`
   - 响应: `{"id": "81a15be3-bcf2-4a05-a996-acd04f8d9827", "name": "...", "owner_id": "..."}`
2. **我加入的群列表**：`GET /api/v1/groups`
3. **群信息详情**：`GET /api/v1/groups/:group_id`
4. **群成员列表**：`GET /api/v1/groups/:group_id/members`
5. **邀请/加群**：`POST /api/v1/groups/:group_id/members` -> `{"user_id": "u_bob_id"}`
6. **主动退群**：`POST /api/v1/groups/:group_id/leave`
7. **踢出群成员**：`DELETE /api/v1/groups/:group_id/members/:user_id` (群主/管理员权限)
8. **群内禁言/解禁**：`POST /api/v1/groups/:group_id/mute` -> `{"user_id": "u_xxx", "duration_seconds": 3600}` (`0` 为解除禁言)
9. **群历史消息漫游**：`GET /api/v1/groups/:group_id/history?before_seq=0&limit=50` (带群成员鉴权)

---

### 2.4 多媒体与头像上传 (`/api/v1/media`) (Header 带 JWT)
1. **上传媒体文件/图片/头像**：`POST /api/v1/media/upload` (`multipart/form-data`)
   - 表单字段: `file` (文件实体), `type` (`avatar` | `image` | `voice` | `video`), `access_level` (`public` | `private`)
   - 限制: 头像 ≤ 2MB，白名单格式 `.jpg,.jpeg,.png,.gif,.webp`
   - 响应: `{"mid": "m_20260907_5039210a", "url": "/api/v1/media/m_20260907_5039210a"}` (支持 SHA256 毫秒级秒传)

---

### 2.5 个人主页与动态流 (`/api/v1/profile` & `/api/v1/posts`)
1. **公开查看任意用户个人主页**：`GET /api/v1/profile/:username` (无需鉴权，公开直读)
   - 响应: 包含用户基本信息、签名、头像及按时间倒序的动态列表 `posts`
2. **修改个人资料**：`PUT /api/v1/profile` (Header 带 JWT)
   - 请求体: `{"nickname": "Alice", "signature": "热爱开源技术", "avatar_url": "/api/v1/media/mid_xxx"}`
3. **发布动态**：`POST /api/v1/profile/posts` (Header 带 JWT)
   - 请求体: `{"media_type": "image", "content": "今天天气真好", "media_url": "/api/v1/media/mid_xxx", "bilibili_bvid": ""}`
   - `media_type` 支持: `text` / `image` / `video` / `bilibili` (BV号严格校验 `^BV[a-zA-Z0-9]{10}$`)
4. **删除个人动态**：`DELETE /api/v1/profile/posts/:post_id` (Header 带 JWT，仅作者可删)
5. **链接预览卡片与跳转接口**：`GET /api/v1/posts/:post_id/card` (公开访问，返回标题、封面与 target_url)

---

### 2.6 管理员专有管理后台 (`/api/v1/admin`) (需 Admin/SuperAdmin 角色)
1. **系统监控与运行指标 (Stats Dashboard)**：`GET /api/v1/admin/stats`
   - Header: `Authorization: Bearer <access_token>`
   - 响应数据:
     ```json
     {
       "code": 0,
       "msg": "success",
       "data": {
         "server": {
           "uptime_seconds": 1234,
           "start_time": "2026-09-07T10:00:00Z",
           "go_version": "go1.26.5",
           "num_goroutine": 42,
           "memory": {
             "alloc_bytes": 10485760,
             "total_alloc_bytes": 20971520,
             "sys_bytes": 31457280,
             "num_gc": 5
           }
         },
         "gateway": {
           "online_connections": 12,
           "shard_count": 32
         },
         "store": {
           "batch_queue_len": 0,
           "batch_queue_cap": 10000,
           "db_open_conns": 1,
           "db_in_use_conns": 0,
           "db_idle_conns": 1
         },
         "counts": {
           "users_total": 150,
           "users_banned": 2,
           "groups_total": 10,
           "messages_total": 5420
         }
       }
     }
     ```
2. **全服用户管理列表 (User Management)**：`GET /api/v1/admin/users?page=1&limit=20&keyword=...&status=...`
   - Header: `Authorization: Bearer <access_token>`
   - Query 参数: `page` (默认 1), `limit` (默认 20, 上限 100), `status` (可选: `1`=正常, `2`=已封禁), `keyword` (模糊搜索)
   - 响应数据:
     ```json
     {
       "code": 0,
       "msg": "success",
       "data": {
         "total": 150,
         "page": 1,
         "limit": 20,
         "users": [
           {
             "user_id": "u_05cc5f23",
             "username": "alice",
             "nickname": "Alice Wonderland",
             "role": "user",
             "status": 1,
             "token_version": 1,
             "created_at": "2026-09-07T..."
           }
         ]
       }
     }
     ```
3. **封禁用户**：`POST /api/v1/admin/users/:user_id/ban` (递增 token_version 并立即掐断长连接)
4. **精准踢下线**：`POST /api/v1/admin/sessions/:session_id/kick` (单会话精准踢出，不影响 ESP32 硬件)
5. **全服系统公告**：`POST /api/v1/admin/broadcast` -> `{"content": "系统升级维护提醒"}`

---

### 2.7 公开系统健康探针 (`/health`)
- **健康检查**：`GET /health` (公开无需鉴权)
- 响应: `{"code": 0, "msg": "success", "data": {"status": "ok", "uptime_seconds": 1234}}`

---

## 3. WebSocket 二进制长连接与 Protobuf 规范

### 3.1 握手与连接流程
1. 前端先调 HTTP `POST /api/v1/auth/ticket` 拿到一次性 `ticket`；
2. 建立 WebSocket 连接：`const ws = new WebSocket("ws://127.0.0.1:8080/ws?ticket=" + ticket);`
3. 设置接收模式为二进制：`ws.binaryType = 'arraybuffer';`

### 3.2 消息信封契约 (`WsMessage`)
```protobuf
enum MsgType {
  UNKNOWN = 0;
  HEARTBEAT_PING = 1;     // 客户端每 30 秒发送保活
  HEARTBEAT_PONG = 2;     // 服务端心跳回执
  CHAT = 3;               // 公聊大厅广播
  PRIVATE_CHAT = 4;       // 点对点私聊 (to_uid 填目标 user_id)
  SYSTEM_NOTICE = 5;      // 全局系统通知
  ACK = 6;                // 消息送达回执 (回显 stanza_id + seq)
  FRIEND_APPLY_NOTIFY = 10;   // 收到好友申请通知
  FRIEND_ACCEPT_NOTIFY = 11;  // 好友申请通过通知
  SIGNALING_OFFER = 20;       // P2P WebRTC Offer
  SIGNALING_ANSWER = 21;      // P2P WebRTC Answer
  SIGNALING_CANDIDATE = 22;   // P2P ICE Candidate
  GROUP_CHAT = 30;            // 群聊消息 (to_uid 填 group_id)
}

message WsMessage {
  MsgType type = 1;
  int64 seq = 2;              // 客户端发送置 0，服务端下发/ACK 携带正式单调递增序号
  string from_uid = 3;        // 发送方 UserID (由网关强行覆写，客户端填空即可)
  string to_uid = 4;          // 目标 UserID 或 GroupID (公聊留空)
  string content = 5;         // 文本内容
  int64 timestamp = 6;        // 毫秒时间戳 (Date.now())
  bytes payload = 7;          // 二进制载荷 (预留信令 SDP)
  string extra = 8;           // JSON 扩展 (如媒体元数据 {"mid":"...","url":"..."})
  string stanza_id = 9;       // 客户端本地生成的 UUID (用于关联 ACK 乐观更新与去重)
}
```

---

## 4. 前端组件与交互设计建议 (UI/UX 模块划分)

建议前端按以下 **5 个核心视图组件** 进行模块化构建：

1. **`AuthModal` (认证与用户状态)**
   - 登录 / 注册 Tab 切换；
   - 自动获取 Ticket 并维护 WebSocket 心跳重连。
2. **`Sidebar` (联系人与会话导航栏)**
   - 包含 **公共大厅**、**私聊好友**、**我的群聊**、**待处理申请（带红点）** 四个分类；
   - 快捷发起好友申请、创建群聊弹窗。
3. **`ChatPanel` (主聊天窗口)**
   - 顶部：会话标题、在线状态、群成员按钮；
   - 中间：消息滚屏流（气泡区分发送方/接收方、时间线对齐、ACK 状态标记、图片点击放大）；
   - 底部：文本输入、图片上传按钮、表情。
4. **`ProfileView` (个人主页与动态广场)**
   - 个人资料卡片（修改个性签名、换头像）；
   - 动态发布器（发表图文动态、输入 B 站 BV 号生成预览卡片）；
   - 动态流时间线（展示用户发布的历史动态与跳转外链卡片）。
5. **`GroupManagerModal` (群管理弹窗)**
   - 查看群成员列表、邀请好友入群、群主禁言/解禁、群主转让与踢人。
