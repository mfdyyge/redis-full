# redis-full

Redis Open Source 的**全模块** Linux x64 自建构建流水线，构建产物同步到 Gitee。

## 为什么是 Linux 构建

Redis 8 把 Search(RediSearch)、JSON、TimeSeries、Bloom 合并进官方发行版，但**这些模块只能由 Linux 工具链编译**：

- msys2 / cygwin 原生 Windows 构建（`redis-windows/redis-windows` 那套）只编核心，`MODULE LIST` 里最多有 `vectorset`；
- RediSearch 依赖 Linux 专有机制，Windows 原生编译不可行。

所以想在 Windows 上拿到 `FT.SEARCH`，实际做法是：**Linux 二进制 + Docker Desktop 承载**。本仓库产出的就是可挂进容器的完整二进制包。

## 产物

每次构建发布：

| 文件 | 说明 |
| --- | --- |
| `redis-<ver>-linux-x64-modules.tar.gz` | 全模块安装树（bin + lib/redis/modules），>95MB 时自动拆成 `*.part00`、`*.part01`… |
| `redis-<ver>-linux-x64-core.tar.gz` | 仅当全模块编译失败时的回退产物 |
| `modules.txt` | 实际编入的模块清单 |
| `SHA256SUMS` | 校验和 |

## 在 Windows 上使用

1. 从 Gitee Release 下载全部分卷，合并：

```powershell
cmd /c copy /b redis-8.12.1-linux-x64-modules.tar.gz.part00+redis-8.12.1-linux-x64-modules.tar.gz.part01 redis-8.12.1-linux-x64-modules.tar.gz
```

2. 校验 `SHA256SUMS`，然后挂载进官方镜像启动：

```powershell
docker run -d --name redis-full -p 6391:6379 `
  -v ${PWD}/redis-full:/opt/redis-full `
  redis:8.12.1 `
  /opt/redis-full/bin/redis-server --loadmodule /opt/redis-full/lib/redis/modules/redisearch.so --appendonly yes
```

3. 验证：

```powershell
docker exec redis-full redis-cli MODULE LIST
docker exec redis-full redis-cli FT._LIST
```

## 构建

仓库自带 `.github/workflows/build.yml`，手动触发即可指定版本：

```powershell
curl -X POST -H "Authorization: token $env:GH_TOKEN" `
  -H "Accept: application/vnd.github+json" `
  https://api.github.com/repos/mfdyyge/redis-full/actions/workflows/build.yml/dispatches `
  -d '{"ref":"main","inputs":{"version":"8.12.1"}}'
```

流水线步骤：装依赖 → 拉官方源码 → `make BUILD_WITH_MODULES=yes BUILD_TLS=yes`（失败自动回退核心构建）→ `make install` 打包 → 上传 GitHub Release → 通过 Gitee API 建发行版并上传附件。

## 同步 Gitee

需要仓库 Secret `GITEE_TOKEN`（Gitee 私人令牌，projects 权限）。未配置时流水线只跳过同步，不报错。
