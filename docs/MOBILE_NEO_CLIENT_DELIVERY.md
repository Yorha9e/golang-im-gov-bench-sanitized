# Mobile Neo 客户端交付与基线说明（Warm Sand 流体交互重构）

> 适用目录：`mobile/`（Capacitor 8 + React 19 + Vite 移动端独立工程）
> 最后更新：2026-09-12
> 配套文档：[MOBILE_ANDROID_BUILD_PIPELINE.md](./MOBILE_ANDROID_BUILD_PIPELINE.md)（打包环境与 Gradle 流程）

---

## 1. 本次交付做了什么

把 `mobile/` 从"PC 端侧边栏布局的移动端缩水版"重构为**手势驱动、单手可达**的独立移动客户端，
摆脱"顶栏 + 垂直等高列表 + 底部四宫格"的传统 IM 布局。

**关键约束：底层零改动。** 网络层、协议层、状态层一行未动，全部复用既有实现：

| 层 | 路径 | 状态 |
| :--- | :--- | :--- |
| REST 接口与双 Token 轮换 | `src/api/` | 复用，未改 |
| Protobuf 二进制契约 | `src/proto/` | 复用，未改 |
| WSS 握手 / 心跳 / ACK / WebRTC 信令 | `src/socket/` | 复用，未改 |
| Zustand 全局状态 | `src/store/` | 复用，未改 |
| Web Audio 音效 | `src/audio/` | 复用，仅**新增**两个方法 |

因此本次重构**不影响**任何既有后端契约，服务端无需配合发版。

---

## 2. 五大交互模块

### 2.1 灵动大拇指跑道胶囊（`src/components/navigation/ThumbDynamicIsland.tsx`）

替代底部四宫格 Tab，悬浮于屏幕底部中央、大拇指自然触控弧内：

- **左侧网络脉搏**：实时反映 WSS 链路状态（绿/琥珀/红呼吸灯），显示毫秒延迟；点击展开链路诊断浮层（状态、延迟、协议、证书固定）。
- **中部流体滑盘**：四个入口（引力场 / 星系 / 潮汐 / 核心），切换时高亮胶囊以 Framer Motion `layoutId` 平滑漂移，伴随 `playHapticTick()` 微触觉音。
- **右侧爆发行动**：点击扇形绽放快捷卡片（发动态 / 建群 / 加好友 / 公告中心）。

### 2.2 引力浮岛场（`src/components/orbital/OrbitalGravityHub.tsx`）

会话主页。打破一维等高列表：

- **大厅脉搏太阳核心**：全服公共大厅做成暖金渐变能量卡片，实时展示最新一条共鸣，一键跃迁进入。
- **活跃引力卡片**：单聊/群聊以圆润卡片排布，带未读呼吸徽标。
- **微胶囊筛选**：全部引力 / 私聊双星 / 星团群聊 / 未读潮涌。

### 2.3 叠层流体聊天卡片（`src/components/chat/MorphingChatDeck.tsx`）

替代原 `ChatWindow` 作为移动端会话视窗：

- **右滑手势返回**：`drag="x"` + 弹簧阻尼，拖拽时同步淡出与缩放（位移 > 110px 或速度 > 500 触发）。
- **大厅快速穿梭**：顶部胶囊一键切回公共大厅，无需退出当前会话。
- 顶部下拉把手、私聊的 WebRTC 语音与资料入口、群聊的管理入口。

> 原 `ChatWindow.tsx` 仍保留在仓库中（未被 `App.tsx` 引用），作为桌面端形态的参考实现。

### 2.4 动态便当盒潮汐（`src/components/tidal/TidalBentoView.tsx`）

动态广场。聚合本人 + 最近 5 位好友的公开动态，按时间倒序去重：

- 图文 / B 站卡片自适应呈现，点击图片唤起全屏毛玻璃灯箱。
- 卡片内可直接点击私聊按钮发起一对一对话。
- 底部抽屉式发动态面板（文字 + 图片上传 + B 站 BV 号）。

### 2.5 星系通讯录（`src/components/contacts/ContactsGalaxyView.tsx`）

- 待处理好友申请以琥珀金高亮浮岛置顶，一键同意 / 忽略，带 loading 态。
- 群聊与好友分层展示，支持搜索与分类切片。

---

## 3. 多媒体路径解析（移动端专项修复）

### 3.1 问题现象

打包为客户端后，**聊天窗口中头像不显示（白图）**；浏览器直连正常。

### 3.2 根因

Capacitor WebView 的 origin 是虚拟域 `https://localhost`（这是为绕开后端 WS Origin 白名单而刻意配置的），
导致三类后端返回值全部解析失败：

| 后端返回值形态 | 浏览器直连 | 打包后 | 结果 |
| :--- | :--- | :--- | :--- |
| `/api/v1/media/m_xxx`（相对路径） | 拼到当前域名，正常 | 拼到 `https://localhost/...` → 404 | 白图 |
| `http://127.0.0.1:8080/...`（回环绝对地址） | 指向本机后端 | 指向**手机自身** | 白图 |
| `http://192.0.2.10:8080/...`（明文） | 允许 | 被 Mixed Content 拦截 | 白图 |

触发面之所以只在"聊天"，是因为聊天里**对方**头像走的是已格式化的路径，
而**己方**头像走的是裸 `myAvatar`，从未接入格式化函数。

### 3.3 修复

**`src/utils/media.ts` — `formatMediaUrl` 加固**（唯一真源）：

```ts
// 壳体内回环地址 → 改写为公网服务端（否则指向手机自身）
if (isClientShell() && ['localhost','127.0.0.1','0.0.0.0'].includes(parsed.hostname)) {
  return `${SERVER_BASE}${parsed.pathname}${parsed.search}`;
}
// 我方服务端明文 → 升级 HTTPS（规避 Mixed Content 拦截）
if (parsed.host === SERVER_HOST && parsed.protocol === 'http:') {
  parsed.protocol = 'https:';
  return parsed.toString();
}
```

`data:` / `blob:` 原样放行（本地生成，改写反而会坏）。

**补齐三处漏网的裸 `<img>`：**

- `src/components/chat/MessageBubble.tsx` — 己方头像（**本次问题的直接原因**）
- `src/components/layout/AppLayout.tsx` — 顶栏己方头像
- `src/components/sidebar/Sidebar.tsx` — 好友列表头像

### 3.4 约定（后续开发必须遵守）

> **所有渲染后端返回媒体地址的 `<img>` / `<video>` / `<audio>`，一律经过 `formatMediaUrl()` 包装。**
> 不要直接使用 `avatar_url`、`media_url`、`from_avatar` 等原始字段。

---

## 4. 客户端打包配置（对齐 ho_1fb00362abf9 避坑指南）

### 4.1 Capacitor 配置（`capacitor.config.ts`）

```ts
server: {
  androidScheme: 'https',   // 使 WebView 携带 Origin: https://localhost
  hostname: 'localhost',    // 命中后端跨域白名单，规避 WS 403 拦截
  cleartext: true,
}
```

> 若改用默认 `file://` 协议，WebSocket 握手会携带 `Origin: file://`，
> 被后端 `defaultCheckOrigin` 判定为非法跨域并返回 403。

### 4.2 自签证书信任（SSL Pinning）

- 公钥内嵌：`android/app/src/main/res/raw/server.crt`（与仓库根 `server.crt` 同源）
- 信任链配置：`android/app/src/main/res/xml/network_security_config.xml`
  - 全局信任 system / user / `@raw/server`
  - `192.0.2.10` 域名固定信任 `@raw/server`
- `AndroidManifest.xml` 已声明 `android:networkSecurityConfig`

### 4.3 硬件权限（`AndroidManifest.xml`）

`INTERNET`、`ACCESS_NETWORK_STATE`、`RECORD_AUDIO`、`CAMERA`、`MODIFY_AUDIO_SETTINGS` —— 解锁 WebRTC 实时语音与录音。

### 4.4 PWA 桌面安装（`public/manifest.json` + `index.html`）

已配置 `display: standalone`、主题色 `#FAF8F5`、Apple 移动端 meta，可作为免安装的独立客户端使用：

```bash
npm run dev -- --host     # 手机同 Wi-Fi 访问局域网地址 → 浏览器"添加到主屏幕"
```

---

## 5. 变更文件清单

### 新增

```
mobile/src/utils/media.ts                              # 媒体路径解析真源
mobile/src/components/navigation/ThumbDynamicIsland.tsx # 灵动底部胶囊导航
mobile/src/components/orbital/OrbitalGravityHub.tsx     # 引力浮岛场（会话主页）
mobile/src/components/chat/MorphingChatDeck.tsx         # 叠层流体聊天卡片
mobile/src/components/tidal/TidalBentoView.tsx          # 动态便当盒
mobile/src/components/contacts/ContactsGalaxyView.tsx   # 星系通讯录
mobile/capacitor.config.ts                              # Capacitor 打包配置
mobile/public/manifest.json                             # PWA 清单
mobile/server.crt                                       # 自签证书公钥（公开文件）
mobile/android/                                         # Capacitor 原生工程
```

### 修改

| 文件 | 变更 |
| :--- | :--- |
| `mobile/src/App.tsx` | 重写：Tab 路由 + 叠层会话 + 胶囊导航整合 |
| `mobile/src/audio/soundEffects.ts` | 新增 `playHapticTick()` / `playBurstOpen()` |
| `mobile/src/components/chat/MessageBubble.tsx` | 头像/图片/视频/语音接入 `formatMediaUrl` |
| `mobile/src/components/profile/ProfileView.tsx` | 同上，并调整底部留白避让胶囊导航 |
| `mobile/src/components/profile/UserProfileModal.tsx` | 同上 |
| `mobile/src/components/layout/AppLayout.tsx` | 顶栏头像接入 `formatMediaUrl` |
| `mobile/src/components/sidebar/Sidebar.tsx` | 好友头像接入 `formatMediaUrl` |
| `mobile/index.html` | 追加 PWA 移动端 meta 与 manifest 引用 |

---

## 6. 验证状态

### 已验证

- `npm run build`（`tsc && vite build`）通过，**0 错误**：2154 modules，`index.js` 676.89 kB / gzip 203.18 kB，`index.css` 46.28 kB / gzip 8.26 kB
- `npx cap sync android` 成功，Web 资源已同步至 `android/app/src/main/assets/public/`
- APK 产物存在：`android/app/build/outputs/apk/debug/app-debug.apk`（4.4 MB）
- **产物新鲜度校验通过**：APK 内 `assets/public/assets/index-DHBBgv03.js` 与 `dist/` 同名文件一致（`sha256: 8fbae1dba40bb0d2bf87336e95c38fb45f16e9d13c8b1800e72be268e65b0491`）

### 未验证（需真机确认）

- 头像修复在真实设备上的最终效果 —— 本地无真机/模拟器，仅验证到构建与产物同步
- 手势交互（右滑返回、拖拽阻尼）在真机触屏上的手感
- WebRTC 语音在移动网络下的连通性

> **排查提示**：若真机仍有个别图片不显示，用 `chrome://inspect` 远程调试查看该图的**实际请求 URL**：
> - `https://localhost/...` → 说明还有组件未接入 `formatMediaUrl`
> - `https://192.0.2.10:8080/...` 且 404 → 属于后端文件不存在，与前端无关

---

## 7. 已知限制与后续方向

| 项 | 说明 |
| :--- | :--- |
| 单包体积 | 676 kB（gzip 203 kB）已触发 Vite 500 kB 提示，可考虑 `manualChunks` 拆分 |
| Release 签名 | 无 keystore，当前只能出 debug 包，详见打包文档第 5 节 |
| 会话切换手势 | 当前为"右滑退出到列表"，尚未实现"边缘滑动直接切换上下会话" |
| 多主题 | 仅 Warm Sand 单主题，暗色 / OLED 待扩展 |
| 群头像 | 群聊暂用统一图标占位，未接 `group.avatar_url` |

---

## 8. 基线信息

- 分支：`main`
- 提交：本次提交为 Mobile Neo 客户端首个功能基线
- 回滚方式：`git revert <commit>` 即可整体回退移动端重构（不影响 `frontend/` 与后端）
