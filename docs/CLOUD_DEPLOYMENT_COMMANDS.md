# Golang IM Neo System 云服务器部署全流程终端指令全集 (Command Cheat Sheet)

本文档整理了从**本地代码准备、云服务器环境初始化、Docker 一键容器化部署、状态验证、到日常运维与备份**所需的**全量命令合集**，可直接复制粘贴执行。

---

## 阶段 1：本地准备与打包（在你的本地 Windows 电脑执行）

### 1.1 确认前端生产构建产物最新
在项目根目录下打开终端（Git Bash 或 PowerShell）：
```bash
# 进入前端目录构建最新的静态生产文件
cd frontend
npm run build
cd ..
```

### 1.2 本地一键打包成上传压缩包
在项目根目录下打包核心文件（排除庞大的 `node_modules` 和临时日志）：
```bash
# Linux/Git Bash 下执行打包：
tar --exclude='frontend/node_modules' \
    --exclude='frontend/src' \
    --exclude='*.db' \
    --exclude='*.log' \
    --exclude='.git' \
    -czvf golang-im-deploy.tar.gz .

# 或者在 Windows PowerShell 下直接压缩整个项目目录为 zip (同样注意忽略 node_modules)
```

### 1.3 上传到云服务器 (SCP 命令)
将压缩包上传到你的云服务器（假设服务器 IP 为 `123.45.67.89`）：
```bash
# 替换 root 为你的云服务器用户名，替换为实际公网 IP
scp golang-im-deploy.tar.gz root@123.45.67.89:/tmp/
```

---

## 阶段 2：云服务器基础环境初始化（通过 SSH 连接云服务器执行）

### 2.1 SSH 登录云服务器
```bash
ssh root@123.45.67.89
```

### 2.2 更新系统基础软件包 (以 Ubuntu/Debian 为例)
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget git tar ufw
```

### 2.3 安装 Docker 与 Docker Compose (官方一键源)
```bash
# 1. 运行 Docker 官方一键脚本
curl -fsSL https://get.docker.com | bash

# 2. 将 Docker 设置为开机自启并立即启动
sudo systemctl enable --now docker

# 3. 验证 Docker 与 Compose 插件版本
docker --version
docker compose version
```

### 2.4 云厂商控制台安全组放行 (必须在云控制台网页操作)
进入阿里云 / 腾讯云控制台 -> 实例 -> 安全组 -> 添加规则：
- 放行 **`8080`** 端口（协议: TCP，授权对象: `0.0.0.0/0`）；
- 放行 **`22`** 端口（SSH 远程管理）；
- *(如果云服务器自带系统防火墙 ufw，也需要放行)*：
  ```bash
  sudo ufw allow 22/tcp
  sudo ufw allow 8080/tcp
  sudo ufw enable
  ```

---

## 阶段 3：部署与一键启动服务

### 3.1 解压项目到部署目录
```bash
# 创建部署工作目录
mkdir -p /var/www/golang-im
cd /var/www/golang-im

# 解压上传的包
tar -xzvf /tmp/golang-im-deploy.tar.gz -C /var/www/golang-im/

# 检查解压后的核心文件
ls -la
```
*确认目录下存在 `docker-compose.yml`、`Dockerfile`、`config.toml`、`nginx/`、`frontend/dist/`。*

### 3.2 一键构建镜像并启动容器集群
```bash
# 后台构建并启动 (-d 表示守护进程后台运行，--build 表示强制重新编译构建)
docker compose up -d --build
```

### 3.3 检查容器运行状态与健康检查
```bash
# 查看运行中的容器
docker compose ps
```
**正常运行的输出示例**：
```text
NAME                IMAGE                     COMMAND                  SERVICE      STATUS                    PORTS
golang-im-backend   golang-im-neo-system-im   "/app/server -config…"   im-backend   Up (healthy)              8080/tcp
golang-im-gateway   nginx:1.25-alpine         "/docker-entrypoint.…"   im-gateway   Up                        0.0.0.0:8080->80/tcp
```

---

## 阶段 4：连通性测试与验证

### 4.1 在服务器本机进行本地健康检查
```bash
# 验证健康探针
curl http://127.0.0.1:8080/health
```
**期望返回**：
```json
{"code":0,"data":{"status":"ok","uptime_seconds":5},"msg":"success"}
```

### 4.2 浏览器公网访问测试
打开手机或电脑浏览器，直接输入：
👉 **`http://<你的服务器公网IP>:8080`**

- 访问即进入全功能 Web 聊天工作台；
- 尝试注册新账号或登录超级管理员：
  - **默认管理员账号**: `superadmin`
  - **默认管理员密码**: `ChangeMe123!` (可在 `config.toml` 中修改)
- 验证公聊大厅发消息、好友申请、图片上传及管理员监控看板功能。

---

## 阶段 5：日常运维与排错指令清单

### 5.1 查看实时容器日志
```bash
# 持续跟踪网关访问日志 (查看网络连接、请求来源 IP 及防 CC 拦截)
docker compose logs -f im-gateway

# 持续跟踪后端核心日志 (查看消息发送、落盘、鉴权日志)
docker compose logs -f im-backend

# 查看最近 100 行日志
docker compose logs --tail=100 im-backend
```

### 5.2 服务停止、启动与重启
```bash
# 优雅停止服务 (会自动等待后台异步队列排空，零丢数据)
docker compose stop

# 启动服务
docker compose start

# 重启所有服务
docker compose restart

# 彻底销毁容器 (数据卷保存在宿主机 ./data，数据绝不会丢失)
docker compose down
```

### 5.3 数据备份指令 (定期执行)
数据保存在宿主机的 `./data` 目录中：
```bash
# 一键归档数据库与所有媒体上传图片
tar -czvf im_backup_$(date +%Y%m%d_%H%M%S).tar.gz ./data ./config.toml
```

### 5.4 修改配置后热重载
如果修改了 `config.toml`（比如更改了端口、密钥或管理员参数）：
```bash
# 重启后端容器即可生效
docker compose restart im-backend
```

### 5.5 进入容器内部排查 (高级调试)
```bash
# 进入后端 Alpine 容器
docker compose exec im-backend sh

# 进入 Nginx 容器
docker compose exec im-gateway sh
```

---

## 阶段 6：未来备案通过后切换域名与 SSL (80/443) 指令

等到工信部备案审核通过后，只需 2 步切换到正式商业化域名模式：

### 6.1 修改 `docker-compose.yml` 端口映射
```bash
# 将 ports 从 "8080:80" 改为 "80:80" 和 "443:443"
sed -i 's/"${PORT:-8080}:80"/"80:80", "443:443"/' docker-compose.yml
```

### 6.2 在云安全组放行 80 与 443 端口
云控制台安全组增加放行 **`80`** 和 **`443`** 即可通过域名安全访问！
