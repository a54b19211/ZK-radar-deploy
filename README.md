# ZK-radar-deploy

## 这是什么

开发服务器（dev）上 BioRadar 全套服务怎么搭起来、怎么起，都在这里：PostgreSQL 17 的参数、WeKnora 检索服务和 Neo4j 的部署配置、以及 fabric、Atlas、BioRadar、BioCheck、MechEvidence、planner 各服务的 systemd 单元。WeKnora 不启用图数据库（NEO4J_ENABLE=false，不起 neo4j profile），服务器上唯一的图数据库是 Atlas 的（单元 atlas 仓 ops/atlas-graph.service，交接后第一件装上并进这份编排文件）。业务代码在各自的仓库，这里只放“公共服务怎么装、怎么起”。密码和密钥不进仓库：需要的 `.env` 由运维放在服务器上（权限 600），仓库里只写要填哪些项。

## 怎么跑

按下面的启动顺序逐个起。WeKnora 用 docker compose（`cd /data/projects/deploy/weknora && docker compose up -d`），其余服务是 systemd 用户单元，端口见「配置在哪」的表。

### 启动顺序


1. PostgreSQL 17、Redis（系统服务，开机自启）
2. WeKnora（docker compose）
3. fabric：`datafabric-api` → `datafabric-weknora`（桥接）→ `datafabric-fetch-worker`、`datafabric-scheduler`、`datafabric-clean`、`datafabric-index`、`datafabric-attachments`（附件文字，MinerU 云端）
4. Atlas（`atlas-api`、`atlas-pull`）、`bioradar-biocheck`、`bioradar-mechevidence`、`bioradar-planner`
5. BioRadar：`bioradar-api`、`bioradar-worker`、`bioradar-monitor`


### systemd（用户单元，账号 zk_admin）

`systemd/` 里是全部单元。装法：

```bash
loginctl enable-linger zk_admin                     # 不登录也常驻（已开）
cp systemd/*.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now <单元名>               # 按上面的顺序
journalctl --user -u <单元名> -f                     # 看日志
```

## 配置在哪

| 单元 | 端口（127.0.0.1） | 配置文件（权限 600） |
|---|---|---|
| datafabric-api | 18511 | `~/.config/datafabric-publication/runtime.env` |
| datafabric-scheduler、fetch-worker、clean、index | — | 同上 |
| datafabric-weknora（桥接） | 18564 | `~/.config/weknora-kdd/runtime.json` |
| atlas-api | 8100 | `~/.config/atlas/atlas.env` |
| atlas-pull | — | 同上 |
| bioradar-planner | 18561 | `~/.config/bioradar/planner.env` |
| bioradar-biocheck | 18562 | `~/.config/bioradar/biocheck.env` |
| bioradar-mechevidence | 18563 | `~/.config/bioradar/mechevidence.env` |
| bioradar-api | 18100 | `~/.config/bioradar/radar.env` |
| bioradar-worker、monitor | — | 同上 |

几条约定：

- 服务之间的令牌一处生成、两边一致：fabric 读令牌（fabric → Atlas、BioRadar）、桥接令牌（`WEKNORA_KDD_TOKEN` = runtime.json 的 `token`）、planner / BioCheck / MechEvidence 各自的 `SERVICE_TOKEN`（= radar.env 里对应的 `*_TOKEN`）。
- WeKnora 里的账号、API Key、模型编号记在 `~/.config/weknora-kdd/weknora-setup.json`。知识库按资料类型分成十个（试验登记、药品说明书、中国监管公告、美欧监管公告、政策与指南长文、已发表论文、预印本、公司定期报告、公司公告与新闻稿、线索）：每个库的分块方式、fabric 各来源进哪个库、抽样上限都写在 `weknora/knowledge_bases.py`（`create` 建库，`configure` 改 fabric 和桥接的私有配置），库的编号记在 `~/.config/weknora-kdd/knowledge-bases.json`。
- fabric 抓取走本机代理（runtime.env 的 `HTTPS_PROXY`），本机、内网模型、DeepSeek 和国内站点（`.gov.cn`、`.org.cn`、`.phirda.com`）在 `NO_PROXY` 里直连。定时抓哪些来源写在 fabric 的 `fetch/catalog.py · WATCHES`，runtime.env 里不再有 `DATAFABRIC_WATCHES`。
- BioRadar 用本机 PostgreSQL 的 `bioradar` 库（账号 bioradar）和系统 Redis 的 5 号库；建表：`PYTHONPATH=services .venv/bin/alembic -c db/alembic.ini upgrade head`。
- 雷达前端目前没有单元，没起。

## 目录

| 目录 | 是什么 |
|---|---|
| `postgres/` | PostgreSQL 17 的参数（`zk.conf`，放 `/etc/postgresql/17/main/conf.d/`） |
| `weknora/` | WeKnora 检索服务，用官方镜像（不带 Neo4j，图数据库见上） |
| `systemd/` | 各服务的 systemd 用户单元（见下文） |

## 服务器（dev，2026-11-16 起）

- Ubuntu 22.04，32 核，31 GB 内存，系统盘 195 GB，数据盘 `/data` 1 TB。
- 内网 172.16.10.5（旧 zktest 是 172.16.10.3，留给学生）。
- 外网直连很慢，装东西走本机代理 `127.0.0.1:7890`（mihomo）；Docker 的代理配在 `/etc/docker/daemon.json`，Docker 数据在 `/data/docker`。
- 代码放 `/data/projects/<仓库名>`；Python 统一 3.12（uv 0.13.0 装在 `~/.local/bin`，Python 本体在 `/data/python`）。


## PostgreSQL 17

- 装法：官方 apt 源（apt.postgresql.org，jammy-pgdg），包 `postgresql-17`、`postgresql-17-pgvector`。
- 数据目录 `/data/postgresql/17/main`，端口 5432；`pg_hba.conf` 只放行本机和 `172.16.10.0/24`。
- 库：`fabric`（账号 fabric）、`atlas`（账号 atlas），两个库都装了 `vector` 扩展。


## WeKnora

WeKnora 在 `/data/projects/deploy/weknora` 运行（`.env` 和 `skills/preloaded` 只在服务器上，不进仓库）。启动：`cd weknora && docker compose up -d`。

WeKnora 的 ui、docreader、sandbox 用官方镜像（`wechatopenai/weknora-*`，版本由 `.env` 的 `WEKNORA_VERSION` 定，默认 `latest`）；**app 例外：用我们改过分块的自建镜像 `weknora-app:v0.9.0-chunkfix2`**，见下面"改过分块的 app 镜像"。我们自己的扩展只有 fabric 仓库里的
`weknora/` 桥接服务（见 `docs/weknora桥接.md`），它经 WeKnora 的 HTTP API 写、只读连 WeKnora 的 PostgreSQL。

- `docker-compose.yml`：官方仓库的 compose 原样拷贝（来自旧 zktest 的 WeKnora 检出）。
- `docker-compose.override.yml`：本机改动——主机 PG17 占了 5432，WeKnora 库只发布在 `127.0.0.1:15432`。
- `config/config.yaml`：WeKnora 的应用配置（不含密钥）。
- `.env` 不在仓库：口令、模型密钥等由运维放在部署目录，按官方 `.env.example` 填。

用法（部署目录里放这三个文件加 `.env`）：`docker compose up -d`；compose 按服务名 profile 启用可选组件，见官方 README。

app 还挂载 `./skills/preloaded`（可选，缺了 docker 建空目录）；searxng（`./docker/searxng/settings.yml`）和 dex
（`./misc/dex-config.yaml`）是可选 profile，用到时从官方仓库取对应文件。

镜像版本：dev 上用的是从 zktest 拷来的同一批 `latest` 镜像（2026-11 初拉取）。要固定版本就在 `.env` 写 `WEKNORA_VERSION`。不加 `--profile neo4j`。

**切换顺序（服务器上现有的那套 Neo4j 要关时）**：先把 `weknora/.env` 的 `NEO4J_ENABLE` 改成 `false` 并重启 app 容器，再停 `WeKnora-neo4j`；反过来先停 neo4j，app 会重试连接约一分钟。


### 改过分块的 app 镜像（2026-11-23 起在用）

- 上一版（留作退回）：`weknora-app:v0.9.0-chunkfix2`（镜像 ID efa25f0ee200，2.45 GB），由 `docker-compose.override.yml` 里 app 的
  `image:` 一行指定；删掉那一行就回到官方镜像。
- 在用（2026-12-02 15:11 UTC 换上）：`weknora-app:v0.9.0-chunkfix3`（镜像 ID 0b7b1538f201，2026-12-02），修关键词检索每次报
  ParadeDB "Unsupported query shape"（T1-01）。换法、验法、退回见 `/data/docs/开发线-2号/T1-01/01-换镜像操作单.md`；
- 源码：开发服务器 `/data/projects/ref/WeKnora`，本地分支 `local/v0.9.0-chunkfix`，在官方 v0.9.0（f17ee8a8d）上加的提交：
  - 2730af6cd：子标题跟它的正文分在一起；结尾很短的小节并进上一块。
  - 45ed31695：合并后的分块保留开头的标题路径（面包屑），并带上标题引导句。（chunkfix2 到此）
  - b842fb0a0：上游仓库里 compose 默认 `NEO4J_ENABLE=false`，只改 compose 和文档，不动程序。
  - f77b10964（chunkfix3）：关键词检索不再把"排除自动生成的问题"写进 BM25 查询（pg_search 0.25 不认这种写法），
    改成多取一些、取回后在程序里剔除再截到要的条数；不需要排除时查询不变。
  - 0de7e85d5（chunkfix3）：anydoc 静态库构建后去掉 LLVM 位码段（见下面"构建时要注意"第 3 条），只改构建脚本。
  chunkfix3 的两个提交合回正式仓之前在副本 `/data/tmp/l2-T1-01-weknora/WeKnora` 分支 `local/v0.9.0-chunkfix3-bm25`。
  `/data/tmp/gcfix`、`gcfix2` 是 11-23 的临时编译产物，不是正本。
- 重建：
  ```
  cd /data/projects/ref/WeKnora
  git checkout local/v0.9.0-chunkfix        # 确认 HEAD 是要的提交、工作区干净
  docker build --network host \
    --build-arg HTTP_PROXY=http://127.0.0.1:7890 --build-arg HTTPS_PROXY=http://127.0.0.1:7890 \
    --build-arg NO_PROXY=localhost,127.0.0.1 \
    -f docker/Dockerfile.app -t weknora-app:v0.9.0-chunkfixN .   # Go 构建阶段用本机 golang:1.26-bookworm（12-02 是 go1.26.11）
  ```
  换新标签后改 `docker-compose.override.yml` 的 `image:`，`docker compose up -d --no-deps app`。换了分块规则，已入库的文档要重新送库才按新规则切。
- 构建时要注意（2026-12-02 构建 chunkfix3 时遇到、已绕过的三件事）：
  1. **debian 基础镜像**：docker 登记的镜像源（轩辕免费节点）对 `debian:12.12-slim` 回 403。本机没有这个镜像时，经本机代理
     从 Docker Hub 官方取（registry-1.docker.io，按 linux/amd64 清单逐层校验 sha256）再 `docker load`；12-02 取到的底层
     （sha256:dc6a97ce…）和 chunkfix2 的第一层完全一致。不改 docker 的镜像源配置。现在本机已有这个镜像，下次构建直接用。
  2. **Go 模块代理**：Dockerfile 里 `go install …migrate@latest`、`go mod download` 直连 proxy.golang.org 不通，要像上面那样
     加 `--network host` 和 `HTTP_PROXY/HTTPS_PROXY` 构建参数（这几个参数不进镜像历史）；Rust 安装和 crates 下载也走它。
  3. **anydoc 去 LTO 位码**：anydoc 的 Cargo 配置是 `lto = "thin"`，产出的 `libanydoc_go.a` 带 `.llvmbc/.llvmcmd` 段；
     go1.26.11 起 cgo 拒绝链接带 LTO 段的输入（报 `disallowed LTO section ".llvmbc"`）。提交 0de7e85d5 在
     `scripts/build-anydoc-lib.sh` 里拷出静态库后用 objcopy 去掉这些段（只对 Linux 目标），机器码不变，解析功能不变。
- 留底：chunkfix2 已导出到 `/data/backup/weknora/weknora-app_v0.9.0-chunkfix2_efa25f0ee200.tar.gz`（旁边有 .sha256）；
  chunkfix3 已导出到同一目录（weknora-app_v0.9.0-chunkfix3_0b7b1538f201.tar.gz，旁边有 .sha256）。恢复：`gunzip -c 那个文件 | docker load`。

## 测试

无。这个仓库只有配置和单元文件；改了单元或 compose 以后，靠 `systemctl --user daemon-reload` 加 `systemctl --user status <单元>`、`docker compose config` 自查。

## 交接注意

- `.env`、`*.env` 和 `weknora/skills/`（含 `skills/preloaded` 下的 md）都被忽略，只在服务器上，不要提交。
- WeKnora 的 app 镜像是我们自己构建的 `weknora-app:v0.9.0-chunkfix2`，源码分支只在开发服务器上，没推到远端；换镜像、重建前先读上面「改过分块的 app 镜像」。
- MechEvidence 已冻结（照常运行，不再开发）；planner 已定并进雷达（卡 M67），代码已写好待合，合并后 `bioradar-planner` 单元会下线，到时同步改这里的单元和端口表。
- 新增服务：在 `systemd/` 加单元，同时更新「启动顺序」和端口/配置表。
- 令牌两边要一致，换令牌要两边同时改并重启对应服务（由运维执行）。
