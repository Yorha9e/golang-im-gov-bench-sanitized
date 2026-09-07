# Golang IM Neo System 端点 Stub 状态与多媒体系统全链路审计报告

> 本文档针对系统的所有 HTTP RESTful 路由、WebSocket 信令通道以及多媒体（图片、语音、视频、头像、动态卡片）的全链路实现进行了逐行代码级审计，明确列出当前处于 **Stub（桩代码/未挂载/边界缺失）** 状态的端点及多媒体接线关键约束。

---

## 1. 系统全量端点 Stub 与未挂载状态清单

```
                                  【端点状态分类全景】
                                           │
         ┌─────────────────────────────────┴─────────────────────────────────┐
         ▼                                                                   ▼
┌─────────────────────────────────┐                 ┌─────────────────────────────────┐
│        已完整生产就绪端点        │                 │       处于 Stub / 未挂载端点    │
├─────────────────────────────────┤                 ├─────────────────────────────────┤
│ • /api/v1/auth/* (注册/登录/票据)│                 │ 1. GET /api/v1/messages/history │
│ • /api/v1/friends/* (好友全套)   │                 │    (私聊历史漫游未挂载)          │
│ • /api/v1/groups/* (群聊全套)    │                 │ 2. GET /api/v1/messages/hall/*  │
│ • /api/v1/media/* (多媒体上传/读)│                 │    (大厅历史漫游未开放)          │
│ • /api/v1/profile/* (主页与动态) │                 │ 3. TURN 媒体中继中转端口        │
│ • /api/v1/admin/* (运维管理后台) │                 │    (纯 P2P 旁路，复杂NAT可能受限)│
│ • WS 二进制核心收发与单调递增ACK │                 │ 4. ESP32 独立硬件接入端口       │
└─────────────────────────────────┘                 │    (已预留物理定长裁剪契约)     │
                                                    └─────────────────────────────────┘
```

### 1.1 🔴 私聊单聊历史漫游端点 (`GET /api/v1/messages/history`) —— 路由未挂载
- **契约定义**: `TECH_SELECTION_AND_CONTRACTS.md §2.3` 与 `FRONTEND_HANDOFF_SPEC.md §2.3` 均定义了该接口。
- **底层现状**: 
  - 数据库层已经完整实现了异步落盘（每一条私聊消息均以 `cov:u1:u2` 为会话 ID 异步写入了 `messages` 表）；
  - 但后端 Gin 引擎在 `internal/app/app.go` 中**尚未注册 `/api/v1/messages` 路由组**。
- **影响**: 前端进入私聊会话拉取历史时会遭遇 HTTP 404。

### 1.2 🔴 全服公共大厅历史消息端点 (`GET /api/v1/messages/hall/history`) —— 未开放
- **底层现状**: 大厅消息在底层以 `cov:hall:public` 真实写入了 `messages` 表，但目前后端没有提供任何 HTTP 端点供前端拉取大厅历史。
- **影响**: 用户刷新页面或新上线后，只能看到当前连接期间实时收到的公聊，无法回溯历史消息。

### 1.3 🟡 WebRTC TURN 媒体中继端口 (UDP 3478) —— 纯 P2P 旁路模式
- **底层现状**:
  - WebSocket 上的信令通道（`SIGNALING_OFFER`, `SIGNALING_ANSWER`, `SIGNALING_CANDIDATE`）已 100% 真实实现，在双方互为好友时无锁转发；
  - 但目前系统未内置 TURN 转发服务，依赖公共 STUN 打洞；在严格的对称型 NAT（Symmetric NAT）跨外网场景下可能会打洞失败。

### 1.4 ⚪ ESP32 硬件设备专属端口 —— 协议预留状态
- **底层现状**: 协议层与网关层已支持针对 `device_class == "hardware"` 的 256 字节定长裁剪，但目前未开放独立的嵌入式协议端口（统一走 `/ws`）。

---

## 2. 多媒体系统（图片、语音、视频、头像）全链路深度审计

针对 `internal/logic/media/` 与 `frontend/src/api/media.ts`，以下为多媒体全生命周期的审计结论：

### 2.1 表单上传字段名对齐 (Form Key Discrepancy)
- **后端读取**: `internal/logic/media/http.go:44` 显式读取 `c.PostForm("media_type")` 与 `c.PostForm("access_level")`；
- **前端现状**: 前端表单字段必须使用 `media_type`，若传 `type` 会被后端拒绝并报 `10001: media_type is required`。

### 2.2 媒体文件扩展名白名单 (Extension Whitelist)
后端 `config.toml` 中对上传格式进行了严格的白名单校验：
- **头像 (`avatar`)**:
  - 限制大小: $\le 2\text{MB}$ (`max_avatar_bytes = 2097152`)；
  - 允许扩展名: `.jpg, .jpeg, .png, .gif, .webp`；
- **普通文件/音视频 (`image`, `voice`, `video`)**:
  - 限制大小: $\le 20\text{MB}$ (`max_file_bytes = 20971520`)；
  - 允许扩展名: `.jpg, .jpeg, .png, .gif, .webp, .aac, .mp3, .wav, .mp4, .webm`（注意：若录音采用 `.webm` 格式，`config.toml` 与 `contentTypeForExt` 必须包含 `.webm`，否则会被 40002 拦截）。

### 2.3 权限隔离机制 (Access Isolation & Public vs Private)
- **公开资源 (`access_level: "public"`)**:
  - 任何人均可免登录直接通过 `GET /api/v1/media/:mid` 流式直读（支持图片、头像、公开群聊多媒体、动态图片）；
- **私有资源 (`access_level: "private"`)**:
  - 必须携带有效 JWT 且**只能是上传者本人读取**（非上传者访问返回 `403 forbidden: only uploader may access`）；
  - **关键结论**: 在聊天会话（私聊/群聊）中发送的图片、语音、视频，上传时**必须指定 `access_level: "public"`**，以确保接收方能够正常拉取并渲染。

### 2.4 SHA256 毫秒级秒传与去重 (Dedup Mechanism)
- 后端在流式写入时通过 `io.TeeReader` 实时计算 SHA256；
- 若同一用户上传了相同哈希的文件，后端直接复用已有 `MediaAsset` 记录，零磁盘重复占用，实现毫秒级响应。

### 2.5 视频与 B 站多媒体卡片 (Video & Bilibili Stream)
- **本地视频**: 支持上传 `.mp4` / `.mov`，直读流式播放；
- **B 站视频**: 支持在动态中解析 12 位 BV 号（`^BV[a-zA-Z0-9]{10}$`），通过 `GET /api/v1/posts/:post_id/card` 返回包含标题、封面与跳转外链的富文本卡片。

---

## 3. 建议的补全与对齐计划

1. **后端注册私聊与大厅历史接口 (`/api/v1/messages/history`)**；
2. **在 `config.toml` 和后端 `contentTypeForExt` 中补充 `.webm` 支持**（确保 Web 端原生录音直接上传）；
3. **前端多媒体上传字段统一使用 `media_type` 并默认指定 `public` 权限**。
