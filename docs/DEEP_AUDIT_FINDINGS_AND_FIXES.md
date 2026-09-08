# Golang IM Neo System 深度代码审查发现与修复预案

本文档详细记录了针对全仓库代码进行对抗性深度审查（Adversarial Code Audit）后，挖掘出的 **4 项深层逻辑与并发隐患**，并附带精确的技术根因分析、复现证据以及代码级修改预案。

---

## 缺陷清单概览

| 编号 | 严重级别 | 涉及模块与文件 | 缺陷核心描述 |
| :--- | :---: | :--- | :--- |
| **F1** | **HIGH** | `internal/store/db.go`<br>`internal/store/batch.go` | 空 `stanza_id` 触发 `UNIQUE(cov_id, stanza_id)` 索引冲突，导致后续空 stanza 消息被误判为重复消息并**静默永久丢弃**。 |
| **F2** | **HIGH** | `internal/logic/group/service.go`<br>`internal/router/interceptors.go` | 群成员被踢出（Kick）或主动退群（Leave）后，路由层权限缓存未即时失效，导致其在最长 60 秒内仍能向群内发送消息并成功落盘。 |
| **F3** | **MEDIUM**| `internal/logic/auth/ticket.go` | 一次性握手 Ticket 仅在 `Redeem` 时惰性删除，若客户端频繁申请但未建立长连接，过期的 Ticket 将在内存 `sync.Map` 中永久堆积。 |
| **F4** | **LOW** | `internal/logic/auth/service.go` | 登录接口通过不同错误码区分“用户不存在（20001）”与“密码错误（20003）”，且存在 bcrypt 计算耗时差异，可被用于用户名枚举。 |

---

## 详细技术剖析与修复预案

### 缺陷 F1 (HIGH)：空 `stanza_id` 导致的消息静默丢弃漏洞

#### 1. 根因剖析
- 在 `internal/store/db.go:113` 中，数据库创建了唯一索引：
  ```sql
  CREATE UNIQUE INDEX IF NOT EXISTS uq_cov_stanza ON messages(cov_id, stanza_id);
  ```
- SQLite 将空字符串 `""` 视为有效值（而非 NULL）。当一个客户端发送第一条 `stanza_id = ""` 的消息时，写入成功。
- 当同一个会话内出现第二条 `stanza_id = ""` 的消息时：
  1. `INSERT OR IGNORE` 触发唯一冲突，`RowsAffected = 0`；
  2. `batch.go:176` 的去重回查逻辑执行 `SELECT seq, timestamp FROM messages WHERE cov_id=? AND stanza_id=""`，查出了**第一条消息**的 `seq`；
  3. `batch.go` 返回 `WriteResult{Duplicated: true}`；
  4. 路由层（`internal/router/strategy.go:179`）认为这是客户端重发的幂等消息，因此**仅回显第一条消息的 ACK，坚决不入库、坚决不下推给对方**！
- **后果**：所有未带 `stanza_id` 的后续消息全部在服务端被无声吞掉，造成永久丢消息。

#### 2. 代码级修改预案
- **修改 1 (`internal/store/db.go`)**：将索引修改为**部分唯一索引（Partial Unique Index）**，排除空字符串：
  ```go
  // internal/store/db.go
  db.Exec(`DROP INDEX IF EXISTS uq_cov_stanza;`)
  db.Exec(`CREATE UNIQUE INDEX IF NOT EXISTS uq_cov_stanza ON messages(cov_id, stanza_id) WHERE stanza_id != '' AND stanza_id IS NOT NULL;`)
  ```
- **修改 2 (`internal/store/batch.go`)**：在批量写入 Worker 中，若 `m.StanzaID == ""`，明确不参与去重回查分支：
  ```go
  // internal/store/batch.go
  if m.StanzaID == "" {
      // 空 stanza 不参与去重回显，作为全新消息直接成功
      pending[i] = WriteResult{Seq: m.Seq, Timestamp: m.Timestamp}
      continue
  }
  ```

---

### 缺陷 F2 (HIGH)：群成员被踢/退群后的 60s 权限旁路漏洞

#### 1. 根因剖析
- `internal/router/interceptors.go:216`（`groupChatInterceptor`）为了性能，将群成员判定结果缓存在内存 LRU 中，TTL 为 60 秒（`r.groups.add(key, ok)`）。
- 虽然 Router 导出了 `InvalidateGroupMember(groupID, userID)` 接口，但 `internal/logic/group/service.go` 在执行 `KickMember`、`LeaveGroup`、`DismissGroup` 时，**并未持有 Router 的引用，没有调用该失效方法**。
- **后果**：用户 Alice 在 12:00:00 被群主踢出群聊，在 12:00:59 之前，Alice 依然可以通过已建立的 WebSocket 连接持续向该群发送消息，消息会被正常广播给全群并持久化入库。

#### 2. 代码级修改预案
- **修改 1 (`internal/logic/group/service.go`)**：定义失效器接口并注入 `GroupService`：
  ```go
  // internal/logic/group/service.go
  type Invalidator interface {
      InvalidateGroupMember(groupID, userID string)
  }

  type GroupService struct {
      db          *gorm.DB
      invalidator Invalidator
      logger      *zap.Logger
  }

  func NewGroupService(db *gorm.DB, invalidator Invalidator, logger *zap.Logger) *GroupService {
      return &GroupService{db: db, invalidator: invalidator, logger: logger}
  }
  ```
- **修改 2 (`internal/logic/group/service.go`)**：在 `KickMember`、`LeaveGroup`、`DismissGroup` 操作成功后立即触发：
  ```go
  if s.invalidator != nil {
      s.invalidator.InvalidateGroupMember(groupID, targetUID)
  }
  ```
- **修改 3 (`internal/app/app.go`)**：装配时将 `rtr` 传入：
  ```go
  groupSvc := group.NewGroupService(db, rtr, zapLogger)
  ```

---

### 缺陷 F3 (MEDIUM)：未核销 Ticket 在内存中的堆积隐患

#### 1. 根因剖析
- `internal/logic/auth/ticket.go` 使用 `sync.Map` 存储一次性握手票据。
- 票据的移除操作仅在 `Redeem(ticket)`（即 WebSocket 成功升级）时发生。
- 如果客户端恶意或者因网络异常频繁调用 `POST /api/v1/auth/ticket` 获取票据，但从未发起 WebSocket 连接，过期的条目会一直滞留在 `sync.Map` 中，没有后台巡检清理机制。
- **后果**：长期运行下，未核销的过期票据会导致进程内存缓慢增长。

#### 2. 代码级修改预案
- **修改 (`internal/logic/auth/ticket.go`)**：在 `TicketService` 中引入轻量级定时清理协程：
  ```go
  // internal/logic/auth/ticket.go
  type TicketService struct {
      items    sync.Map
      TTL      time.Duration
      stopChan chan struct{}
      stopOnce sync.Once
  }

  func NewTicketService() *TicketService {
      s := &TicketService{
          TTL:      TicketTTL,
          stopChan: make(chan struct{}),
      }
      go s.cleanupLoop()
      return s
  }

  func (s *TicketService) cleanupLoop() {
      ticker := time.NewTicker(1 * time.Minute)
      defer ticker.Stop()
      for {
          select {
          case <-ticker.C:
              now := time.Now()
              s.items.Range(func(key, value interface{}) bool {
                  if entry, ok := value.(ticketEntry); ok && now.After(entry.expiresAt) {
                      s.items.Delete(key)
                  }
                  return true
              })
          case <-s.stopChan:
              return
          }
      }
  }

  func (s *TicketService) Stop() {
      s.stopOnce.Do(func() {
          close(s.stopChan)
      })
  }
  ```

---

### 缺陷 F4 (LOW)：登录接口的用户名枚举与耗时侧信道风险

#### 1. 根因剖析
- `internal/logic/auth/service.go:218` 在登录时：
  - 若用户不存在：立即返回 `20001 ERR_USER_NOT_FOUND`（耗时 < 1ms）；
  - 若用户存在但密码错误：执行 `bcrypt.CompareHashAndPassword`（耗时 ~50ms），返回 `20003 ERR_PASSWORD_INCORRECT`。
- **后果**：攻击者可通过响应错误码或接口响应耗时差异，批量探测系统内已注册的用户名。

#### 2. 代码级修改预案
- **修改 (`internal/logic/auth/service.go`)**：统一错误提示与耗时对齐：
  ```go
  // 预编译一个合法的虚拟 bcrypt 哈希，用于在用户不存在时执行等量耗时的空比对
  var dummyBcryptHash = "$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy"

  func (s *AuthService) Login(...) (...) {
      var user store.User
      err := s.db.Where("username = ?", username).First(&user).Error
      if err != nil {
          if errors.Is(err, gorm.ErrRecordNotFound) {
              // 执行虚拟比对，平滑耗时曲线
              _ = bcrypt.CompareHashAndPassword([]byte(dummyBcryptHash), []byte(password))
              return nil, NewAuthError(CodePasswordIncorrect, "invalid username or password")
          }
          return nil, NewAuthError(CodeInternalServer, "login failed")
      }

      if err := bcrypt.CompareHashAndPassword([]byte(user.PasswordHash), []byte(password)); err != nil {
          return nil, NewAuthError(CodePasswordIncorrect, "invalid username or password")
      }
      ...
  }
  ```

---

## 审核结论与后续步骤

- 当前源码已保持完全未改动状态；
- 请审查上述 4 项缺陷的技术根因与修复代码预案；
- 确认无误后，我们可指派 `short-coder` 逐项落实代码与单元测试。
