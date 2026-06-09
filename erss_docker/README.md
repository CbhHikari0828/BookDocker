# ERSS 校园二手书交易平台 - Docker 部署

## 📦 发给对方（无需任何开发环境）

### 你的电脑上（构建 + 导出）

```bash
# 1. 进入 docker 目录
cd erss_docker

# 2. 构建所有镜像（首次约 10-20 分钟）
docker compose build

# 3. 导出镜像为 tar 文件
docker save -o erss-images.tar $(docker image ls --format '{{.Repository}}' | grep erss)
```

### 发给对方的文件

把 **整个 `erss_docker` 文件夹**（含 `erss-images.tar`）发给对方。

### 对方的电脑上（导入 + 启动）

```bash
# 1. 导入镜像
docker load -i erss-images.tar

# 2. 启动所有服务
docker compose up -d

# 3. 确认运行状态
docker compose ps
```

---

## 🌐 访问地址

| 服务 | 地址 |
|------|------|
| 🏪 **校园二手书小程序 (H5)** | http://localhost |
| 🛠️ **管理后台** | http://localhost/admin |
| 📦 **MinIO 文件管理** | http://localhost:9001 |
| 🔍 **Druid SQL 监控** | http://localhost:8080/druid |

---

## 👤 内置账号

### 小程序端
| 角色 | 学号 | 密码 |
|------|------|------|
| 卖家 | `20260001` | `123456` |
| 买家 | `20260002` | `123456` |
| 卖家 | `20260003` | `123456` |

### 管理后台
| 角色 | 学号 | 密码 |
|------|------|------|
| 管理员 | `90000000` | `123456` |

---

## 🔧 常用命令

```bash
docker compose up -d          # 启动
docker compose logs -f        # 查看日志
docker compose down           # 停止
docker compose down -v        # 停止并清空数据（重来）
```

---

## 📁 目录结构

```
erss_docker/
├── docker-compose.yml    # 服务编排（6个容器）
├── .env                   # 环境变量（可改密码）
├── nginx/
│   ├── Dockerfile         # 前端构建 + Nginx
│   └── nginx.conf         # 路由和代理
├── backend/
│   └── Dockerfile         # Java 后端构建
└── mysql/
    └── init.sql           # 数据库初始化
```

---

## ⚙️ 系统要求（对方）

- Docker 20.10+
- 可用内存 ≥ 4GB
- 空闲端口：80, 3306, 6379, 9000, 9001, 8080
