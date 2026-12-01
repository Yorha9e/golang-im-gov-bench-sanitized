# Golang IM — Sanitized Documentation Governance Benchmark

本仓库是一个**真实课程/个人项目**的脱敏历史副本，用于文档治理 benchmark 实验，重点检验：

- **Freshness**：代码已实现，文档未及时更新
- **Liveness**：文档声称存在，代码实际未实现
- **Conflict**：不同文档或文档与代码之间说法不一致

## 重要声明

- 本项目来自个人/课程实践，**不代表企业级项目**；
- 原始 Git 时间线、提交信息、作者信息均保留，仅对敏感内容做字符串替换；
- 所有服务器 IP、示例密码、JWT 密钥、邮箱均已脱敏；
- 人工标签是参考真值，不是绝对正确；
- 请勿将本机结果外推为企业验证结论。

## 仓库规模

| 项 | 数量 |
| :--- | ---: |
| 提交数 | 61 |
| 设计文档 | 23 份（重写前快照） |
| 涉及文档的提交 | 7 个 |
| 模块 | 后端 / Web 前端 / 移动端 / ESP32 / 介绍页 / 协议 |

## 已知真实漂移案例

以下案例均在实际代码与文档核对中确认，可直接作为治理题素材。

| # | 案例 | 文档位置 | 代码/实际位置 | 建议标签 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 文档称 `/api/v1/messages/history` 路由未挂载，实际已注册 | `docs/STUB_AND_MEDIA_AUDIT_REPORT.md` | `internal/logic/message/http.go:132-136`、`internal/app/app.go:130` | stale |
| 2 | 文档列出 `TraceLogMiddleware`、`UserStatusInterceptor`，代码中不存在 | `docs/DECOUPLED_ARCHITECTURE_SPEC.md` | `internal/middleware/` 仅有 cors/jwt；拦截器链见 `internal/router/router.go` | suspect |
| 3 | 文档声明 `user_sessions` 有外键，实际九张表均无外键 | `docs/DATABASE_DESIGN_SPEC.md` | `internal/store/models.go` 无外键 tag；实库 `PRAGMA foreign_key_list` 为空 | suspect |
| 4 | 文档称 `idx_friendship_user_status` 为 `(user_id, status)`，实际仅索引 `status` | `docs/DATABASE_DESIGN_SPEC.md` | `internal/store/db.go` / 实际 DDL | stale |
| 5 | BV 号字段名文档为 `bilibili_bvid`，实际为 `bilibili_bv_id`；且漏记 `link_preview_json` | `docs/DATABASE_DESIGN_SPEC.md` | `internal/store/models.go` | stale |
| 6 | README 长期只覆盖 Gate-0，未同步后续九大业务域 | 旧 `README.md` | 当前代码已实现 auth/friend/group/media/message/profile/user/admin/session | stale |
| 7 | CORS 策略收紧为默认关闭局域网白名单，部分文档仍描述早期放行行为 | 早期设计文档 | 提交 `4eabddc`（脱敏后哈希已变化，请用提交信息定位） | suspect |

## 人工标签建议

标签含义：

- `current`：与当前代码基本一致
- `stale`：内容过时，代码先变
- `suspect`：与代码冲突或无法确认
- `stable`：长期稳定的权威基线

| 文档 | 建议标签 | 理由 |
| :--- | :--- | :--- |
| `STUB_AND_MEDIA_AUDIT_REPORT.md` | stale | 路由状态已过时 |
| `DECOUPLED_ARCHITECTURE_SPEC.md` | suspect | 声称存在未实现的中间件；层数描述不统一 |
| `DATABASE_DESIGN_SPEC.md` | suspect | 外键、索引、字段名与实库不符 |
| `TECH_STACK_SPECIFICATION.md` | suspect | 「四大分层」与实际五层不一致；部分版本号过时 |
| `REQUIREMENTS_AND_ARCHITECTURE.md` | current / suspect | 需求基线稳定，但「19 项漏洞」无法追溯 |
| `FRONTEND_HANDOFF_SPEC.md` | suspect | 大部分准确，个别路径/字段不一致 |
| `TECH_SELECTION_AND_CONTRACTS.md` | suspect | `since_seq` 描述与实际 `before_seq` 不同 |
| `COMPLETE_TECHNICAL_WHITEPAPER.md` | suspect | 继承部分源文档偏差，后期修正过 covId/游标 |
| `DEEP_AUDIT_FINDINGS_AND_FIXES.md` | current | F1~F4 与代码修复一致 |
| `VULNERABILITIES_AND_FIXES.md` | current / suspect | 8 项架构缺陷基本一致，个别方案描述有偏差 |

## 推荐使用方式

1. 从 Git 时间线中选取「代码变更前后」两个 anchor commit；
2. 对同一文档在两个 anchor 的状态做 Freshness/Liveness 判定；
3. 使用上表标签作为参考真值；
4. 与现有 205 题 baseline 分开报告；
5. 结论限定为「本机小样本验证」，不外推为企业结论。

## 脱敏映射

| 原值 | 替换值 |
| :--- | :--- |
| 真实服务器 IP | `192.0.2.10`（TEST-NET-1 文档保留地址） |
| 示例管理员密码 | `ChangeMe123!` |
| 示例 JWT 密钥 | `redacted-example-jwt-secret-32chars-long` |
| 示例邮箱 | `admin@example.invalid` |

原始项目地址与作者身份未写入本仓库，避免反向关联。
