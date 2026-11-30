# Redash for TerraMaster TOS


## 应用信息

- 上游项目：https://github.com/getredash/redash
- 官方网站：https://redash.io
- Docker 镜像：`redash/redash:preview`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker run -d --name redash --restart unless-stopped -e TZ=Asia/Shanghai redash/redash:preview
```

请按上游文档配置持久化目录和端口；仓库不包含密码、令牌或私钥。

## 状态

