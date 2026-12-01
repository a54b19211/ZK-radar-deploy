# WeKnora 部署配置

WeKnora 的 ui、docreader、sandbox 用官方镜像（`wechatopenai/weknora-*`，版本由 `.env` 的 `WEKNORA_VERSION` 定，默认 `latest`）；**app 例外：用我们改过分块的自建镜像 `weknora-app:v0.9.0-chunkfix2`**，见下面"改过分块的 app 镜像"。我们自己的扩展只有 fabric 仓库里的
`weknora/` 桥接服务（见 `docs/weknora桥接.md`），它经 WeKnora 的 HTTP API 写、只读连 WeKnora 的 PostgreSQL。

- `docker-compose.yml`：官方仓库的 compose 原样拷贝（来自旧 zktest 的 WeKnora 检出）。
- `docker-compose.override.yml`：本机改动——主机 PG17 占了 5432，WeKnora 库只发布在 `127.0.0.1:15432`。
- `config/config.yaml`：WeKnora 的应用配置（不含密钥）。
- `.env` 不在仓库：口令、模型密钥等由运维放在部署目录，按官方 `.env.example` 填。

用法（部署目录里放这三个文件加 `.env`）：`docker compose up -d`；compose 按服务名 profile 启用可选组件，见官方 README。

app 还挂载 `./skills/preloaded`（可选，缺了 docker 建空目录）；searxng（`./docker/searxng/settings.yml`）和 dex
（`./misc/dex-config.yaml`）是可选 profile，用到时从官方仓库取对应文件。

镜像版本：dev 上用的是从 zktest 拷来的同一批 `latest` 镜像（2026-11 初拉取）。要固定版本就在 `.env` 写 `WEKNORA_VERSION`。Neo4j 要加 `--profile neo4j`。

## 改过分块的 app 镜像（2026-11-23 起在用）

- 在用：`weknora-app:v0.9.0-chunkfix2`（镜像 ID efa25f0ee200，2.45 GB），由 `docker-compose.override.yml` 里 app 的
  `image:` 一行指定；删掉那一行就回到官方镜像。
- 源码：开发服务器 `/data/projects/ref/WeKnora`，本地分支 `local/v0.9.0-chunkfix`，在官方 v0.9.0（f17ee8a8d）上加两个提交，
  只改 `internal/infrastructure/chunker/heading_splitter.go` 和它的测试：
  - 2730af6cd：子标题跟它的正文分在一起；结尾很短的小节并进上一块。
  - 45ed31695：合并后的分块保留开头的标题路径（面包屑），并带上标题引导句。
- 这个分支**只在开发服务器上**，没推到任何远端（GitHub 复刻上的 `fix/chunker-heading-boundaries` 只有第一处修复）。
  `/data/tmp/gcfix`、`gcfix2` 是当时的临时编译产物，不是正本。
- 重建：
  ```
  cd /data/projects/ref/WeKnora
  git checkout local/v0.9.0-chunkfix        # 确认 HEAD 是 45ed31695、工作区干净
  docker build -f docker/Dockerfile.app -t weknora-app:v0.9.0-chunkfixN .   # Go 构建阶段用 golang:1.26-bookworm
  ```
  换新标签后改 `docker-compose.override.yml` 的 `image:`，`docker compose up -d app`。换了分块规则，已入库的文档要重新送库才按新规则切。
- 留底：镜像已导出到 `/data/backup/weknora/weknora-app_v0.9.0-chunkfix2_efa25f0ee200.tar.gz`（旁边有 .sha256）。
  恢复：`gunzip -c 那个文件 | docker load`。
