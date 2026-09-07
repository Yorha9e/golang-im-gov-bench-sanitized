# Golang IM Neo System 工业级数据库与 40GB 存储治理规范 (终审定稿版)

本文档已彻底吸收 Critic 审查发现的 19 项漏洞，统一更新为**单一真实来源 (SSOT)**。

---

## 1. 40GB 存储治理与写入安全标准

1. **单写连接池 (Writer Pool)**：
   - 全局唯一写句柄：`MaxOpenConns = 1`，彻底消除并发写造成的 `database is locked`。
   - 所有写入通过 Go 原生带缓冲 Channel（容量 10,000）削峰，单 Worker 协程每 100 条或 50ms 聚合执行一次批量事务（`CreateInBatches`）。
2. **批量事务防雪崩 (ON CONFLICT IGNORE)**：
   - 批量插入消息使用 `INSERT OR IGNORE INTO messages ...`，单条消息异常绝不连累整批 100 条消息回滚。
3. **WAL 文件体积主动治理**：
   - 读连接设置短超时（`busy_timeout = 2000ms`），杜绝慢查询长期持有读锁阻碍 Checkpoint；
   - 闲时或 WAL 累积达 1GB 时，执行 **`PRAGMA wal_checkpoint(RESTART);` 或 `TRUNCATE`**，强制截断并回收磁盘物理空间。
4. **fsync 刷盘与断电安全**：
   - 批处理 Worker 在每次批量事务提交后，或定时每 1 秒，对 DB 文件触发 `file.Sync()`，确保提交的 WAL 尾部持久化到物理磁盘，消除断电丢数据隐患。

---

## 2. 数据库表结构规范 (DDL)

### 2.1 用户表 (`users`)
```sql
CREATE TABLE IF NOT EXISTS users (
    id VARCHAR(36) PRIMARY KEY,                 -- 唯一ID (如 "u20250329abc")，无多余下划线
    username VARCHAR(64) NOT NULL,              -- 登录名即显示名 (合一设计，唯一索引)
    password_hash VARCHAR(128) NOT NULL,         -- bcrypt 单向哈希 (Cost=10)
    avatar_url VARCHAR(255) DEFAULT '',          -- 头像地址
    signature VARCHAR(255) DEFAULT '',           -- 个性签名
    role VARCHAR(16) NOT NULL DEFAULT 'user',    -- 角色: 'user', 'admin', 'superadmin'
    status TINYINT NOT NULL DEFAULT 1,           -- 状态: 1=正常, 2=封禁
    token_version INT NOT NULL DEFAULT 1,        -- 封禁时递增，瞬间失效旧 JWT
    created_at DATETIME NOT NULL,
    updated_at DATETIME NOT NULL,
    deleted_at DATETIME
);

CREATE UNIQUE INDEX IF NOT EXISTS uq_users_username ON users(username) WHERE deleted_at IS NULL;
CREATE INDEX IF NOT EXISTS idx_users_role ON users(role);
CREATE INDEX IF NOT EXISTS idx_users_status ON users(status);
```

### 2.2 用户多端会话表 (`user_sessions`)
```sql
CREATE TABLE IF NOT EXISTS user_sessions (
    id VARCHAR(36) PRIMARY KEY,                 -- SessionID
    user_id VARCHAR(36) NOT NULL,               -- 用户 ID
    device_class VARCHAR(16) NOT NULL,          -- 设备大类: 'interactive' (PC/Web), 'hardware' (ESP32)
    device_name VARCHAR(64) DEFAULT '',         -- 设备名 (如 "Chrome", "ESP32-C3-LivingRoom")
    refresh_token_hash VARCHAR(128) NOT NULL,   -- RefreshToken 哈希值
    token_version INT NOT NULL DEFAULT 1,       -- 单会话版本号，支持针对单个 Session 精准踢出
    ip_address VARCHAR(45) DEFAULT '',
    is_revoked TINYINT NOT NULL DEFAULT 0,      -- 0=有效, 1=已作废
    expires_at DATETIME NOT NULL,
    last_active_at DATETIME NOT NULL,
    created_at DATETIME NOT NULL,
    CONSTRAINT fk_sessions_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_sessions_user_class ON user_sessions(user_id, device_class, is_revoked);
```

### 2.3 好友关系表 (`friendships`) —— 物理双向双行存储
彻底解决互删好友无法重加的死锁，支持单列极速索引与独立的个人备注：
```sql
CREATE TABLE IF NOT EXISTS friendships (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id VARCHAR(36) NOT NULL,              -- 当前所属用户 ID
    friend_id VARCHAR(36) NOT NULL,            -- 好友的用户 ID
    initiator_id VARCHAR(36) NOT NULL,         -- 申请发起方 ID
    status VARCHAR(16) NOT NULL DEFAULT 'pending', -- 'pending', 'accepted', 'rejected', 'blocked'
    remark VARCHAR(64) DEFAULT '',             -- user_id 给 friend_id 设置的个性化备注
    created_at DATETIME NOT NULL,
    updated_at DATETIME NOT NULL,
    deleted_at DATETIME
);

-- ★ 关键修正：部分唯一索引 (仅活跃关系排他，支持软删除后重新申请)
CREATE UNIQUE INDEX IF NOT EXISTS uq_active_friendship ON friendships(user_id, friend_id) WHERE deleted_at IS NULL;
CREATE INDEX IF NOT EXISTS idx_friendship_user_status ON friendships(user_id, status) WHERE deleted_at IS NULL;
```

### 2.4 会话元数据与发号水线表 (`conversations`)
```sql
CREATE TABLE IF NOT EXISTS conversations (
    cov_id VARCHAR(128) PRIMARY KEY,            -- 会话键: "cov:uid1:uid2" 或 "cov:grp:groupId" (放宽至128防溢出)
    chat_type VARCHAR(16) NOT NULL,             -- 'chat', 'groupchat'
    current_watermark BIGINT NOT NULL DEFAULT 0,-- 持久化水线 (步长1000预分配，崩溃重启不后退)
    last_msg_id INTEGER DEFAULT 0,
    last_msg_time BIGINT NOT NULL DEFAULT 0,
    last_msg_preview VARCHAR(128) DEFAULT '',
    created_at DATETIME NOT NULL,
    updated_at DATETIME NOT NULL
);
```

### 2.5 核心消息历史表 (`messages`)
```sql
CREATE TABLE IF NOT EXISTS messages (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    cov_id VARCHAR(128) NOT NULL,               -- 会话 ID
    seq BIGINT NOT NULL,                        -- 会话内单调递增序号 (增量漫游游标)
    stanza_id VARCHAR(64) NOT NULL,             -- 客户端防重 ID (用于回显 ACK 与去重)
    chat_type VARCHAR(16) NOT NULL DEFAULT 'chat',
    from_uid VARCHAR(36) NOT NULL,              -- 发送者 (网关强行覆写保真)
    to_uid VARCHAR(36) NOT NULL,                -- 接收者
    content_type TINYINT NOT NULL DEFAULT 1,    -- 1=文本, 2=多媒体元数据, 3=系统通知
    content TEXT NOT NULL,                      -- 纯文本或摘要 (禁止尾随 \n)
    media_id VARCHAR(64) DEFAULT '',            -- 媒体 mid (仅当 content_type=2 时非空)
    extra TEXT DEFAULT '',                      -- 扩展元数据 (JSON: 阅后即焚TTL等)
    status TINYINT NOT NULL DEFAULT 1,          -- 1=正常入库已发送, 2=已撤回, 3=已焚毁
    timestamp BIGINT NOT NULL,                  -- 服务端物理时间戳 (ms)
    created_at DATETIME NOT NULL,
    CONSTRAINT uq_cov_seq UNIQUE (cov_id, seq)  -- 会话内 seq 唯一
);

CREATE INDEX IF NOT EXISTS idx_messages_cov_seq ON messages(cov_id, seq);
CREATE INDEX IF NOT EXISTS idx_messages_stanza ON messages(stanza_id);
CREATE INDEX IF NOT EXISTS idx_messages_time ON messages(timestamp);
```

### 2.6 多媒体资产管理表 (`media_assets`)
```sql
CREATE TABLE IF NOT EXISTS media_assets (
    mid VARCHAR(64) PRIMARY KEY,                -- 媒体稳定主键 (如 "m_20250329_abc123")
    uploader_id VARCHAR(36) NOT NULL,           -- 上传者 UserID
    access_level VARCHAR(16) NOT NULL DEFAULT 'private', -- 'public'(头像/主页公开), 'private'(私聊私密附件)
    media_type VARCHAR(16) NOT NULL,            -- 'image', 'voice', 'video', 'avatar'
    file_size BIGINT NOT NULL,                  -- 字节数
    file_ext VARCHAR(16) NOT NULL,
    file_sha256 VARCHAR(64) NOT NULL,           -- 秒传与去重
    storage_path VARCHAR(255) NOT NULL,
    access_url VARCHAR(255) NOT NULL,
    duration INT DEFAULT 0,
    width INT DEFAULT 0,
    height INT DEFAULT 0,
    created_at DATETIME NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_media_sha256 ON media_assets(file_sha256);
CREATE INDEX IF NOT EXISTS idx_media_uploader ON media_assets(uploader_id, created_at);
```

### 2.7 个人主页多媒体动态表 (`user_posts`) (阶段四)
```sql
CREATE TABLE IF NOT EXISTS user_posts (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id VARCHAR(36) NOT NULL,
    media_type VARCHAR(16) NOT NULL,            -- 'text', 'image', 'video', 'bilibili'
    content TEXT,                               -- 文字描述
    media_url VARCHAR(512) DEFAULT '',          -- 图片/视频地址
    bilibili_bvid VARCHAR(32) DEFAULT '',       -- 严格通过 ^BV[a-zA-Z0-9]{10}$ 校验的 BV 号
    bilibili_meta TEXT DEFAULT '',              -- 本地强缓存的标题、封面、播放地址 (JSON)
    created_at DATETIME NOT NULL,
    deleted_at DATETIME
);

CREATE INDEX IF NOT EXISTS idx_posts_user ON user_posts(user_id, created_at);
```
