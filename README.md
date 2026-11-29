# Gameyfin for TerraMaster TOS

TOS 应用仓库说明：Gameyfin 的容器化部署与应用中心打包准备。

## 应用简介

Gameyfin 是一个自托管游戏库管理器，可扫描游戏目录并提供 Web 界面、元数据、封面和下载管理。

- 上游项目：https://gameyfin.org
- Docker 镜像：ghcr.io/gameyfin/gameyfin:2
- 项目仓库：https://github.com/waskevin/tnas-app-gameyfin

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 2-ubuntu，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker compose up -d
```

官方 Docker 部署使用容器端口 8080，工作目录为 `/opt/gameyfin`；本 TOS 包映射宿主端口 10129，持久化设置、嵌入式 H2 数据库、图片、插件数据、日志和备份，并以只读方式挂载 `./games` 游戏库。生产部署前必须将 `APP_KEY` 替换为随机 Base64 密钥。

## 配置与数据

- 配置项以官方镜像文档为准。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 Gameyfin 上游项目许可证为准。
- 本仓库仅包含 TerraMaster 应用说明与打包准备文件，不代表已提交 TerraMaster 审核。

## 相关链接

- 上游：https://gameyfin.org
- 镜像：https://github.com/gameyfin/gameyfin/pkgs/container/gameyfin


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

