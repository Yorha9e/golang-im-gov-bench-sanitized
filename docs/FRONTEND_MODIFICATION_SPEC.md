# Golang IM Neo System 前端改动与接口载荷全景规范 (SSOT Spec)

> 本文档记录全量前端代码对齐后端真实数据载荷（Payload）、路径参数与状态码的规范。作为前端与后端交互的唯一真实依据。

---

## 一、 核心接口载荷与数据结构对照表

所有后端接口统一返回标准 JSON 结构：
```json
{
  "code": 0,          // 0 表示成功，非 0 为业务错误码
  "msg": "success",   // 描述信息
  "data": {}          // 业务数据实体 (或数组)
}
```

### 1. 鉴权与会话模块 (`/api/v1/auth`)
| 接口 | 方法 | 请求体载荷 | 响应数据 `data` 载荷 |
| :--- | :---: | :--- | :--- |
| **注册** | `POST /auth/register` | `{"username": string, "password": string}` (密码 $\ge 8$ 位) | `{"user_id": string, "username": string}` |
| **登录** | `POST /auth/login` | `{"username": string, "password": string, "device_class": "interactive", "device_name": string}` | `{"access_token": string, "refresh_token": string, "user_id": string, "session_id": string}` |
| **刷新Token** | `POST /auth/refresh` | `{"refresh_token": string, "session_id": string}` | `{"access_token": string, "refresh_token": string}` |
| **申请Ticket**| `POST /auth/ticket` | 无 (Header: `Authorization: Bearer <token>`) | `{"ticket": string}` (30秒有效，一次性核销) |

---

### 2. 好友关系链模块 (`/api/v1/friends`) (Header 带 JWT)
| 接口 | 方法 | 请求体载荷 | 响应数据 `data` 载荷 |
| :--- | :---: | :--- | :--- |
| **好友列表** | `GET /friends` | 无 | `{"friends": [{"user_id": string, "username": string, "avatar_url": string, "signature": string, "remark": string}]}` |
| **待处理申请** | `GET /friends/pending` | 无 | `{"requests": [{"user_id": string, "username": string, "remark": string, "created_at": string}]}` |
| **发起申请** | `POST /friends/apply` | `{"target_username": string, "remark": string}` | `{"target_user_id": string}` (若添加自己返回 400 `cannot add yourself`) |
| **审批申请** | `POST /friends/respond` | `{"target_user_id": string, "action": "accept" \| "reject"}` | `{"target_user_id": string, "action": string}` |
| **解除好友** | `DELETE /friends/:friend_id` | 无 | `{"friend_id": string}` |

---

### 3. 群聊管理模块 (`/api/v1/groups`) (Header 带 JWT)
| 接口 | 方法 | 请求体载荷 | 响应数据 `data` 载荷 |
| :--- | :---: | :--- | :--- |
| **创建群聊** | `POST /groups` | `{"name": string}` | `{"group_id": string, "name": string, "owner_id": string, "member_count": number, "created_at": string}` |
| **我的群列表** | `GET /groups` | 无 | `[{"group_id": string, "name": string, "owner_id": string, "member_count": number}]` |
| **群详情** | `GET /groups/:id` | 无 | `{"group_id": string, "name": string, "announcement": string, "owner_id": string}` |
| **群成员列表** | `GET /groups/:id/members` | 无 | `[{"user_id": string, "username": string, "role": "owner" \| "admin" \| "member", "muted": bool}]` |
| **邀请加群** | `POST /groups/:id/invite` | `{"user_ids": [string]}` | `{"group_id": string, "invited": [string]}` |
| **主动退群** | `POST /groups/:id/leave` | 无 | `{"ok": true}` |
| **踢出成员** | `DELETE /groups/:id/members/:uid` | 无 | `{"ok": true}` |
| **群成员禁言** | `PATCH /groups/:id/members/:uid/mute` | `{"muted": bool}` | `{"ok": true}` |
| **群历史漫游** | `GET /groups/:id/history` | Query: `before_seq=0&limit=50` | `{"messages": [{"seq": number, "from_uid": string, "content": string, "extra": string, "timestamp": number, "stanza_id": string}], "has_more": bool}` |

---

### 4. 多媒体中心模块 (`/api/v1/media`) (Header 带 JWT)
| 接口 | 方法 | 表单请求参数 | 响应数据 `data` 载荷 |
| :--- | :---: | :--- | :--- |
| **上传文件** | `POST /media/upload` | `multipart/form-data`: `file`, `media_type` (`avatar`\|`image`\|`voice`\|`video`), `access_level` (`public`\|`private`) | `{"mid": string, "access_url": string, "file_ext": string, "media_type": string, "sha256": string}` |
| **直读文件** | `GET /media/:mid` | 无 | 二进制媒体数据流 (自动识别 Content-Type) |

---

### 5. 个人主页与动态流模块 (`/api/v1/profile` & `/api/v1/posts`)
| 接口 | 方法 | 请求体载荷 | 响应数据 `data` 载荷 |
| :--- | :---: | :--- | :--- |
| **查看用户主页** | `GET /profile/:username` | 无 (公开) | `{"user": {"username": string, "nickname": string, "avatar_url": string, "signature": string}, "posts": [...]}` |
| **更新个人资料** | `PUT /profile` | `{"nickname": string, "signature": string, "avatar_url": string}` (Header 带 JWT) | `{"user": {"username": string, "nickname": string, "signature": string}}` |
| **发布动态** | `POST /profile/posts` | `{"media_type": "text" \| "image" \| "bilibili", "content": string, "media_url": string, "bilibili_bvid": string}` | `{"post": {"id": number, "media_type": string, "content": string, "media_url": string, "bilibili_bvid": string, "created_at": number}}` |
| **删除动态** | `DELETE /profile/posts/:post_id` | 无 (Header 带 JWT) | `{"post_id": number}` |
| **获取外链卡片** | `GET /posts/:post_id/card` | 无 (公开) | `{"post_id": number, "media_type": string, "link_preview": {"title": string, "cover_url": string, "target_url": string, "site": string}}` |

---

## 二、 前端审核与适配清单 (Audit Fixes)

根据实际测试，前端对以下 3 点进行了完全对齐与类型加固：
1. **群组 ID 与群成员列表对齐**：
   - 后端群实体的主键为 `group_id`（兼容 `id`），群成员列表返回为数组 `GroupMemberItem[]`；
   - 邀请入群接口使用 `POST /groups/:id/invite`，传递 `{"user_ids": [uid]}`；
   - 禁言接口使用 `PATCH /groups/:id/members/:uid/mute`，传递 `{"muted": true/false}`。
2. **多媒体上传字段与返回对齐**：
   - 表单字段固定为 `media_type` 与 `access_level: "public"`；
   - 返回统一映射为 `access_url`。
3. **主页与动态流载荷对齐**：
   - 主页读取解包 `data.user` 与 `data.posts`；
   - 动态发布解包 `data.post`。
