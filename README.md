# Redash for TerraMaster TOS

用于 TerraMaster TOS 的容器应用说明与发布准备材料。Redash 连接 SQL、NoSQL 和其他数据源，提供查询编辑器、可视化、仪表盘、分享、定时刷新与告警能力。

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

- 本地说明材料已准备。
- TerraMaster 审核：未提交。
- 本仓库仅用于应用说明与打包准备。
