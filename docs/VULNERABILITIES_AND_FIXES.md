# Golang IM Neo System 架构缺陷深度复盘与关键修正方案

本文档记录了对系统整体架构、数据库设计、网络契约以及 8 项核心需求进行严格比对后，挖掘出的 **8 大潜在致命漏洞** 及对应的**工业级修正标准**。

---

## 漏洞 1：`covId` 隔离体系与 `current_seq` 原子发号器的并发与锁冲突

- **潜在问题**：
  若在数据库 `conversations` 表中同步执行 `UPDATE ... SET current_seq = current_seq + 1` 来获取发号序号，不仅使单写连接池（`MaxOpenConns = 1`）在多会话并发时发生锁竞争等待，还会摧毁“内存通道异步批量入库”带来的微秒级网络响应。
- **修正方案**：
  **内存会话发号器 (In-Memory CovSeq Allocator)**：
  1. 服务端启动时，从数据库加载各会话的当前最大 `seq`；
  2. 运行时发号全部基于内存原子计数器（`sync.Map` 或带锁结构体管理 `atomic.Int64`），发号耗时 < 1µs；
  3. 新消息分配好 `seq` 后立即打入网关发送通道和 ACK 帧，同时异步投递给批量持久化队列落盘。

---

## 漏洞 2：好友表 `user_a_id < user_b_id` 单行设计导致查询性能恶化

- **潜在问题**：
  单行记录双向关系导致查询好友列表必须执行 `WHERE user_a_id = ? OR user_b_id = ?`，在 SQLite 下 `OR` 条件极易导致索引失效并退化为全表扫描；且双方独立设置的备注名、免打扰、置顶属性无法优雅拓展。
- **修正方案**：
  **物理双向双行存储 (Canonical Directed Rows)**：
  1. 好友关系拆分为双向双行（A->B 一行，B->A 一行）；
  2. 申请/同意在事务中原子写入两条记录；
  3. 查询好友列表使用单列主索引 `SELECT * FROM friendships WHERE user_id = ? AND status = 'accepted'`，兼顾极速查询与独立的个人备注定制。

---

## 漏洞 3：单点登录（互踢机制）与 ESP32-C3 跨端共存冲突

- **潜在问题**：
  需求 8 明确包含 ESP32-C3 硬件客户端，若采用粗粒度的“同账号后登踢前登”，将导致用户在桌面登录时，常驻运行的 ESP32 设备被强行踢下线，两者无法并存。
- **修正方案**：
  **设备大类多端共存矩阵 (DeviceClass Matrix)**：
  1. 设备类型划分为 `Interactive` (Desktop / Web / Mobile) 与 `Hardware` (ESP32-C3 等物联网嵌入式设备)；
  2. 同属于 `Interactive` 类的客户端执行后登踢前登；
  3. `Hardware` 拥有独立的会话生命周期，与交互端共存不互踢，群发与私聊消息同时投递。

---

## 漏洞 4：媒体上传 `mid` 与个人主页公开资源权限割裂

- **潜在问题**：
  私聊中的媒体具有私密性，而个人主页展示的动态图文、视频则属于公开属性。若统一纳入私密权限管控，将导致他人访问主页时鉴权失败或资源泄露。
- **修正方案**：
  **资源访问分级 (Media Access Level)**：
  1. `media_assets` 明确划分 `access_level`：
     - `public`：用户头像、个人主页动态图文、群头像（无鉴权防盗链，支持强 CDN 与静态缓存）；
     - `private`：单聊与群聊文件、阅后即焚媒体（严格校验会话所属关系）。

---

## 漏洞 5：纯后端 RBAC 与 `config.toml` 启动注入的权威冲突

- **潜在问题**：
  `config.toml` 配置的管理员账号与数据库管理员在密码修改、权限提拔场景下易出现覆盖冲突或配置失效。
- **修正方案**：
  **权限制级划分 (Root vs Admin)**：
  1. `config.toml` 注入的账号定位为 `Root / SuperAdmin`，仅用于系统灾难恢复与初始种子启动；
  2. 业务运行期间由超级管理员通过后台 API 提拔或降级普通用户的 `RoleAdmin` 权限，两层权限逻辑清晰隔离。

---

## 漏洞 6：ACK 机制在网络丢包重发时的重复入库与消息重推

- **潜在问题**：
  当网络不稳定导致服务端的 ACK 帧未能送达客户端时，客户端重发同一 `stanza_id` 消息可能导致服务端二次分配 `seq`、重复写入数据库并向接收方重复推送。
- **修正方案**：
  **发送端 `stanza_id` 滑动去重窗口 (De-duplication Window)**：
  1. 网关/路由层在内存中为每个会话维护最近 100 条 `stanza_id -> seq` 映射；
  2. 收到重复 `stanza_id` 时，直接复用已分配的 `seq` 重新回复 ACK，坚决阻断重复入库与二次推送。

---

## 漏洞 7：ESP32-C3 Nanopb 变长字段解析导致动态内存分配 (malloc)

- **潜在问题**：
  Protobuf 中的 `string` 和 `bytes` 在未指定长度时，Nanopb 默认生成回调函数 `pb_callback_t`，强迫单片机代码手动调用 `malloc`，在 400KB 内存受限环境下极易引发内存碎片与 OOM 崩溃。
- **修正方案**：
  **Nanopb `.options` 物理定长契约规范**：
  1. 配套提供 `message.options` 约束文件：
     - `WsMessage.from_uid max_size:36`
     - `WsMessage.to_uid max_size:36`
     - `WsMessage.content max_size:512`
     - `WsMessage.stanza_id max_size:64`
  2. Nanopb 自动生成固定栈内存结构体，彻底实现 **Zero-malloc、零堆开销流式解码**。

---

## 漏洞 8：B 站视频解析同步阻塞与频控反爬封禁

- **潜在问题**：
  同步在 HTTP 接口中请求 B 站 API 解析视频可能导致接口长耗时卡死；缺乏持久化强缓存会导致频繁请求触发 B 站 WAF 反爬风控与 IP 封禁。
- **修正方案**：
  **异步解析 + 强持久化缓存 (Async Fetch & Immutable Cache)**：
  1. 用户提交 BV 号后，服务端后台异步拉取元数据；
  2. 成功解析后，将标题、封面 URL、嵌入地址完整持久化到 `user_posts.bilibili_meta`；
  3. 个人主页渲染 100% 读取本地数据库缓存，严禁实时向 B 站发起外网调用。
