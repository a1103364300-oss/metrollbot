# Metrollbot 安装指南

## 系统要求

- **操作系统：** Linux (Ubuntu 20.04+) / macOS / Windows (WSL2)
- **Docker：** 20.10+
- **Docker Compose：** 2.0+
- **内存：** 最少 2GB RAM
- **存储：** 最少 10GB 可用空间

## 安装步骤

### 1. 安装 Docker

#### Ubuntu/Debian
```bash
# 更新包索引
sudo apt update

# 安装依赖
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common

# 添加 Docker GPG 密钥
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# 添加 Docker 仓库
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 安装 Docker
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# 启动 Docker
sudo systemctl start docker
sudo systemctl enable docker

# 添加当前用户到 docker 组
sudo usermod -aG docker $USER
```

#### macOS
```bash
# 使用 Homebrew 安装
brew install --cask docker

# 启动 Docker Desktop
open /Applications/Docker.app
```

### 2. 克隆项目

```bash
git clone https://github.com/a1103364300-oss/metrollbot.git
cd metrollbot
```

### 3. 配置环境变量

```bash
# 复制示例配置
cp .env.example .env

# 编辑配置文件
nano .env
```

**必须配置的项目：**

```env
# AI 模型 API 密钥（至少配置一个）
DEEPSEEK_API_KEY=your-deepseek-api-key

# 交易所 API 密钥
OKX_API_KEY=your-okx-api-key
OKX_SECRET_KEY=your-okx-secret-key
OKX_PASSPHRASE=your-okx-passphrase

# 安全密钥（请生成随机字符串）
JWT_SECRET=your-random-jwt-secret
DATA_ENCRYPTION_KEY=your-random-encryption-key
```

### 4. 启动服务

```bash
# 启动所有服务
docker-compose up -d

# 查看日志
docker-compose logs -f

# 查看服务状态
docker-compose ps
```

### 5. 访问界面

打开浏览器访问：
- **前端界面：** http://localhost:3000
- **API 接口：** http://localhost:8080

## 常见问题

### Q: Docker 启动失败？

```bash
# 检查 Docker 状态
sudo systemctl status docker

# 重启 Docker
sudo systemctl restart docker
```

### Q: 端口被占用？

修改 `.env` 文件中的端口配置：
```env
NOFX_BACKEND_PORT=8081
NOFX_FRONTEND_PORT=3001
```

### Q: 如何更新？

```bash
# 拉取最新代码
git pull origin main

# 重新构建并启动
docker-compose down
docker-compose pull
docker-compose up -d
```

### Q: 如何查看日志？

```bash
# 查看所有日志
docker-compose logs -f

# 只看后端日志
docker-compose logs -f metrollbot-backend

# 查看最近 100 行
docker-compose logs --tail=100 metrollbot-backend
```

### Q: 如何备份数据？

```bash
# 备份数据目录
tar -czvf metrollbot-backup-$(date +%Y%m%d).tar.gz ./data
```

## 下一步

- 阅读 [配置说明](CONFIG.md) 了解详细配置
- 阅读 [策略说明](STRATEGY.md) 了解交易策略
- 加入社区获取帮助
