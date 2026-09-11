# Golang IM Neo System 云服务器生产级部署指南 (Docker + Nginx 安全方案)

本文档面向 **4C4G 云服务器（首发部署与持续运维）**，提供完整的容器化安全隔离、Nginx 防 CC 限流与一键启动部署指南。

---

## 1. 部署架构安全模型 (Security & Container Topology)

```text
  [公网客户端 (电脑浏览器 / 手机 / ESP32-C3 硬件)]
                     │
                     │ HTTP / WebSocket (公网访问端口 :8080)
                     ▼
  ================ 4C4G Linux 云服务器 (Ubuntu / Debian / CentOS) ================
  │                                                                              │
  │  【容器 1: 边缘防护网关 (golang-im-gateway)】                                │
  │   - 基础镜像: nginx:1.25-alpine (极轻量，物理内存仅占用约 20MB)               │
  │   - 端口映射: 宿主机 8080 -> 容器内 80                                       │
  │   - 纵深防御: limit_conn (单IP限30并发) + limit_req (50r/s + 100突发防 CC)   │
  │   - 静态托管: 直接在网关层秒级提供 frontend/dist 页面，零 Node.js 进程消耗    │
  │   - 协议转换: 统一处理 WebSocket Upgrade，长连接超时保活 3600s               │
  │                                                                              │
  │                      │ Docker 内部虚拟私有网络 (im-internal)                 │
  │                      ▼ (公网完全不可见，黑客无法直接探测应用端口)             │
  │                                                                              │
  │  【容器 2: 应用后端沙箱 (golang-im-backend)】                                │
  │   - 基础镜像: alpine:3.19 (静态编译 Go 二进制，镜像仅约 35MB)                │
  │   - 纯内网监听: 127.0.0.1:8080                                               │
  │   - 挂载宿主机目录:                                                          │
  │       ./data:/app/data          ──> 持久化 SQLite 数据库与多媒体图片          │
  │       ./config.toml:/app/config.toml ──> 随时在宿主机调整配置                 │
  │                                                                              │
  ================================================================================
```

---

## 2. 云服务器基础环境准备 (3 分钟搞定)

推荐操作系统：**Ubuntu 22.04 LTS / Debian 12 / AlmaLinux 9**。

### 2.1 安装 Docker 与 Docker Compose
在云服务器终端执行官方一键安装脚本：
```bash
# 1. 一键安装 Docker 运行环境
curl -fsSL https://get.docker.com | bash

# 2. 启动并设置开机自启
sudo systemctl enable --now docker

# 3. 验证安装版本 (需支持 docker compose 插件)
docker --version && docker compose version
```

### 2.2 云厂商控制台安全组放行
登录云厂商控制台（阿里云 ECS / 腾讯云 CVM / 华为云），在安全组中放行以下入方向端口：
- **`8080`** (当前全功能统一入口端口：包含前端网页、API 与 WebSocket)；
- **`22`** (SSH 远程管理端口)；
- *(未来备案通过后，再补充放行 `80` 与 `443`)*。

---

## 3. 代码上传与一键构建启动

### 3.1 代码上传至云服务器
你可以通过 `git clone`，或者在本地打包后通过 SCP/SFTP 上传至云服务器的 `/var/www/golang-im` 目录：
```bash
# 进入部署目录
mkdir -p /var/www/golang-im
cd /var/www/golang-im
```

确保目录下包含以下核心文件结构：
```text
/var/www/golang-im/
├── docker-compose.yml       # 容器编排定义
├── Dockerfile               # 多阶段后端构建文件
├── .dockerignore            # 过滤临时大文件
├── config.toml              # 服务端配置文件
├── nginx/
│   └── nginx.conf           # Nginx 防护配置
└── frontend/
    └── dist/                # 前端编译构建产物 (已提前 build 生成)
```

### 3.2 一键启动容器集群
执行一条命令即可自动拉取镜像、编译后端、配置网络并启动：
```bash
docker compose up -d --build
```

启动完成后，查看容器健康状态：
```bash
docker compose ps
```
**期望输出**：两个容器均处于 `Up` / `healthy` 状态：
```text
NAME                IMAGE                     COMMAND                  SERVICE      STATUS                    PORTS
golang-im-backend   golang-im-neo-system-im   "/app/server -config…"   im-backend   Up (healthy)              8080/tcp
golang-im-gateway   nginx:1.25-alpine         "/docker-entrypoint.…"   im-gateway   Up                        0.0.0.0:8080->80/tcp
```

---

## 4. 浏览器访问与功能验证

打开电脑或手机浏览器，直接访问你的云服务器公网 IP：
```text
http://<你的云服务器公网IP>:8080
```

你将直接进入现代化的 IM 全功能工作台：
1. **注册与登录**：注册新账号（或使用预设管理员账号 `superadmin` / `ChangeMe123!`）；
2. **长连接在线状态**：登录后左上角自动点亮绿色 **“Protobuf 长连接在线”**；
3. **聊天与多媒体**：公聊大厅、好友申请、私聊图片发送与灯箱放大；
4. **群聊与管理**：创建群聊、群成员禁言/踢人、管理员运维监控看板。

---

## 5. 日常运维与常用命令

### 5.1 查看实时运行日志
```bash
# 查看网关访问日志与拦截记录
docker compose logs -f im-gateway

# 查看 Go 后端业务与存储落盘日志
docker compose logs -f im-backend
```

### 5.2 数据备份（极简且安全）
由于我们在 `docker-compose.yml` 中将数据挂载在宿主机的 `./data` 目录：
```bash
# 备份聊天记录数据库与媒体文件
tar -czvf im_backup_$(date +%Y%m%d).tar.gz ./data ./config.toml
```

### 5.3 优雅重启或停止
```bash
# 优雅停止所有服务 (会预留时间让 BatchWriter 排空落盘，零丢消息)
docker compose down

# 重新启动服务
docker compose up -d
```

---

## 6. 后续备案通过后的无缝升级（切换 80/443 域名访问）

等到未来几天 ICP 备案审核通过后：
1. 修改 `docker-compose.yml` 中的端口映射：
   ```yaml
   ports:
     - "80:80"
     - "443:443"
   ```
2. 将域名解析至云服务器 IP，在 `nginx/nginx.conf` 中配置你的域名与 SSL 证书；
3. 执行 `docker compose up -d`，系统秒级切换到基于域名的正式商业化 HTTPS/WSS 环境！
