# ZCode CLI 构建与托管说明

本仓库仅承载构建 workflow，上游源码 `zai-org/ZCode` 在运行时克隆到 `zcode-src/`。

- 仓库：https://github.com/bt-worm/zcode-cli-build
- Workflow：`.github/workflows/build-zcode-cli.yml`
- 构建机：`ubuntu-latest`（Linux），产物面向 **macOS Intel x86-64**
- 版本：ZCode **4.0.0**（来自上游 `package.json`）

## 1. 触发构建

```bash
gh workflow run build-zcode-cli.yml --repo bt-worm/zcode-cli-build \
  -f upstream_ref=main \
  -f dist_base_url=https://xhole.us.to/file/zcode
```

也可在 GitHub 仓库 **Actions → Build ZCode CLI → Run workflow** 手动触发。

构建完成后产物有两种获取方式：

- **Artifact**：Actions 运行详情页底部下载 `zcode-cli-<run_number>.zip`
- **Release**：`https://github.com/bt-worm/zcode-cli-build/releases/tag/zcode-cli-4.0.0`

### 最新构建结果

- Workflow 运行：https://github.com/bt-worm/zcode-cli-build/actions/runs/47618786419 （成功）
- Release：https://github.com/bt-worm/zcode-cli-build/releases/tag/zcode-cli-4.0.0
- 产物：`zcode-4.0.0.tar.gz`（约 84.5 MB）、`sha256.txt`、`latest.json`、`install.sh`
- 已在 Linux 上完成结构性校验：`@mbears/opentui-core-darwin-x64`、`koffi/darwin_x64/koffi.node`、`node-pty/prebuilds/darwin-x64/spawn-helper`（含可执行位）均存在，`zcode.mjs` 语法校验通过

## 2. 待上传的文件与目录（放置到 `https://xhole.us.to/file/zcode`）

安装脚本 `install.sh` 会读取 `${BASE_URL}/latest.json`，再下载 `${BASE_URL}/releases/<version>/<tarball>`。
因此**必须保持以下相对层级**，根目录即 `https://xhole.us.to/file/zcode/`：

```
/file/zcode/                          ← 该地址对应的服务器目录
├── latest.json                       ← 版本索引，install.sh 必读
├── install.sh                        ← 安装脚本
└── releases/
    └── 4.0.0/
        ├── zcode-4.0.0.tar.gz        ← 运行包（CLI/TUI + Web + Agent）
        └── sha256.txt                ← 校验摘要
```

即：**4 个文件，位于 2 层目录**。目录结构务必一致，否则 `install.sh` 会 404。

### 具体对应关系（从构建产物 `dist/zcode/` 取）

| 源文件（构建产物） | 上传后的相对路径 |
| --- | --- |
| `latest.json` | `latest.json` |
| `install.sh` | `install.sh` |
| `releases/4.0.0/zcode-4.0.0.tar.gz` | `releases/4.0.0/zcode-4.0.0.tar.gz` |
| `releases/4.0.0/sha256.txt` | `releases/4.0.0/sha256.txt` |

从 GitHub Release 取回这 4 个文件（平铺下载）：

```bash
gh release download zcode-cli-4.0.0 --repo bt-worm/zcode-cli-build \
  -p zcode-4.0.0.tar.gz -p sha256.txt -p latest.json -p install.sh \
  --dir zcode-artifacts

# 按层级重新摆放后上传
mkdir -p upload/zcode/releases/4.0.0
cp zcode-artifacts/latest.json zcode-artifacts/install.sh upload/zcode/
cp zcode-artifacts/zcode-4.0.0.tar.gz zcode-artifacts/sha256.txt upload/zcode/releases/4.0.0/
find upload -type f
# upload/zcode/latest.json
# upload/zcode/install.sh
# upload/zcode/releases/4.0.0/zcode-4.0.0.tar.gz
# upload/zcode/releases/4.0.0/sha256.txt
```

把 `upload/zcode/` 的内容整体放到服务器 `/file/zcode/` 目录下即可。

上传后可用以下命令验证（在目标机上）：

```bash
curl -fsSL https://xhole.us.to/file/zcode/latest.json
curl -fsSL https://xhole.us.to/file/zcode/releases/4.0.0/sha256.txt
```

## 3. 在 Mac Intel 上安装与验证

发行包需要 **Node.js 24.x**（README 要求 24.14.0）。

```bash
# 方式 A：使用安装脚本（默认装到 ~/.zcode/runtime，并在 ~/.local/bin 创建 zcode）
curl -fsSL https://xhole.us.to/file/zcode/install.sh | sh

# 方式 B：直接解压运行（不安装）
curl -fLO https://xhole.us.to/file/zcode/releases/4.0.0/zcode-4.0.0.tar.gz
mkdir -p zcode-debug && tar -xzf zcode-4.0.0.tar.gz -C zcode-debug
node zcode-debug/zcode/bin/zcode.mjs --version
node zcode-debug/zcode/bin/zcode.mjs            # 进入 TUI
node zcode-debug/zcode/bin/zcode.mjs --web \
  --workspace "$PWD" --port 3030 --no-open      # 启动 Web
```

若 macOS 提示"无法验证开发者"（来自下载隔离属性），可执行：

```bash
sudo xattr -rd com.apple.quarantine ~/.zcode/runtime
```

## 4. 注意事项

- 产物内含 `darwin-x64` 原生运行时（`@mbears/opentui-core-darwin-x64`、`node-pty/prebuilds/darwin-x64/spawn-helper` 等），与构建机（Linux）无关。
- Linux 构建机无法真实运行 darwin 二进制，workflow 中仅做结构性校验；**x64 真实运行验证请在 Mac Intel 上完成**。
