# ERSS 校园二手书交易平台 - 操作手册

## 一、一键启动

### 1. 安装 Docker Desktop（如已安装跳过）

下载安装：https://www.docker.com/products/docker-desktop/

安装后启动 Docker Desktop，等右下角鲸鱼图标变绿。

### 2. 导入镜像（一次性）

解压收到的压缩包，在 `erss_docker` 文件夹中右键 → **在终端中打开**，执行：

```bash
docker load -i erss-images.tar
```

等待 1-2 分钟。

### 3. 启动

```bash
docker compose up -d
```

等 30-60 秒初始化，看到 `Started` 即可。

---

## 二、访问地址

| 服务 | 地址 |
|------|------|
| 🏪 校园二手书小程序 | http://localhost |
| 🛠️ 管理后台 | http://localhost/admin/ |
| 📦 MinIO 控制台 | http://localhost:9001 |
| 🔍 Druid 监控 | http://localhost:8080/druid |

---

## 三、内置账号

### 小程序端
| 角色 | 学号 | 密码 |
|------|------|------|
| 卖家（陈予安） | `20260001` | `123456` |
| 买家（林知远） | `20260002` | `123456` |
| 卖家（周可） | `20260003` | `123456` |

### 管理后台
| 角色 | 学号 | 密码 |
|------|------|------|
| 管理员 | `90000000` | `123456` |

---

## 四、常用命令

在 `erss_docker` 文件夹终端中执行：

```bash
docker compose ps              # 查看运行状态
docker compose logs -f         # 查看所有日志
docker compose logs -f 服务名   # 查看指定服务日志
docker compose restart         # 重启
docker compose down            # 停止
docker compose down -v         # ⚠️ 停止并清空全部数据
```

---

## 五、故障排查

| 问题 | 解决 |
|------|------|
| 端口被占用 | 编辑 `.env` 改 `NGINX_PORT` |
| 管理后台白屏 | 确保地址末尾有 `/` → `/admin/` |
| 图片上传失败 | 检查 MinIO：`docker compose ps minio` |

---

## 六、架构图

```
浏览器
  │
  ▼
Nginx (80)
  ├── /          → H5 前端
  ├── /admin/    → 管理后台
  ├── /api/      → Java 后端 (8080)
  └── /api/files/→ MinIO (9000)
       │
       ├── MySQL (3306)
       └── Redis (6379)
```
