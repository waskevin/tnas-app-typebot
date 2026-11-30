# Typebot for TerraMaster TOS


## 应用信息

- 上游项目：https://typebot.io
- Docker 镜像：`baptistearno/typebot-builder:v3.19.1`、`baptistearno/typebot-viewer:v3.19.1`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker compose up -d
```

本 Compose 按 Typebot 官方 Docker 部署包含 Builder、Viewer、PostgreSQL 16 和 Redis 7；宿主端口 14564/14565 分别映射到容器 3000。首次部署必须替换 `POSTGRES_PASSWORD`、`ENCRYPTION_SECRET`、`ADMIN_EMAIL` 和两个 URL；数据库与 Redis 使用持久化卷。

## 状态

