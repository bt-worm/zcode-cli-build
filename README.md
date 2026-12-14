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
  -f dist_base_url=file:///tmp/zcode/
```

也可在 GitHub 仓库 **Actions → Build ZCode CLI → Run workflow** 手动触发。

建议把 `upstream_ref` 锁定到具体 tag（如 `v4.0.0`），保证补丁可干净应用、构建可重复：

```bash
gh workflow run build-zcode-cli.yml --repo bt-worm/zcode-cli-build \
  -f upstream_ref=v4.0.0 \
  -f dist_base_url=file:///tmp/zcode/
```

### 上游补丁

| 补丁 | 上游问题 | 作用 |
|---|---|---|
| `patches/zcode-4.0.0-standalone-web-1161.patch` | [zai-org/feedback#1161](https://github.com/zai-org/feedback/issues/1161) 问题一 | 自托管 `zcode --web` 下 Web 端无法新建项目、无法发消息 |

构建流程在克隆上游后、安装依赖前执行 `git apply --check` + `git apply`。**若上游结构变化导致补丁不再适用，构建会直接失败**，不会静默产出未打补丁的包。上游修复该问题后应删除此补丁与对应 workflow 步骤。

补丁相对上游 v3.18.2 原版的适配点：

1. `node.ts` 的 `createServerCredentialCipher` 调用在 4.0.0 已合并为单行且改为 `getCredentialsFilePath()`，补丁上下文相应调整
2. `saveProject` 中把浏览器传来的 `hostId: "local"` 改为解构丢弃，避免 `.strict()` 模式下显式 `undefined` 的兼容问题

`crypto.randomUUID` 相关的 issues #1557/#1558 在 4.0.0 **已修复**（`packages/shared/src/uuid.ts` 有 `randomUUID → getRandomValues → Math.random` 三层降级），无需额外补丁。

构建完成后产物有两种获取方式：

- **Artifact**：Actions 运行详情页底部下载 `zcode-cli-<run_number>.zip`
- **Release**：`https://github.com/bt-worm/zcode-cli-build/releases/tag/zcode-cli-4.0.0`

### 最新构建结果

- Workflow 运行（含 #1161 补丁，`upstream_ref=v4.0.0`）：https://github.com/bt-worm/zcode-cli-build/actions/runs/47671040353 （成功）
- 首次构建（无补丁）：https://github.com/bt-worm/zcode-cli-build/actions/runs/47618786419 （成功）
- Mac x86_64 验证：https://github.com/bt-worm/zcode-cli-build/actions/runs/47622266258 （成功）
- Release：https://github.com/bt-worm/zcode-cli-build/releases/tag/zcode-cli-4.0.0
- 产物：`zcode-4.0.0.tar.gz`（约 88.5 MB）、`sha256.txt`、`latest.json`、`install.sh`
- 结构校验：`@mbears/opentui-core-darwin-x64`、`koffi/darwin_x64/koffi.node`、`node-pty/prebuilds/darwin-x64/spawn-helper`（含可执行位）均存在，`zcode.mjs` 语法校验通过
- `latest.json` 中 `baseUrl` 为 `file:///tmp/zcode/`

#### Mac Intel 实测结论（#1161 问题一）

| 检查项 | 结果 |
|---|---|
| `project.resolveSessionDirectories` / `zcode-agent.sendConversationCommandV4` | ✅ 返回 OK |
| Web 端新建项目、选项目 | ✅ 正常 |
| 发消息后 `workspacePath` 呈现 | ✅ 纯路径（非 remote-style 身份） |
| 模型回复渲染 | ✅ 正常（`glm-5.4` 除外，见第 5 节） |
| `project.host-offline` / `remote-project-required` / `host-immutable` / `host-removed` | ✅ 日志中均未出现 |

## 2. 待上传的文件与目录（放置到 `https://xhole.us.to/file/zcode` 或本地 `/tmp/zcode`）

安装脚本 `install.sh` 会读取 `${BASE_URL}/latest.json`，再下载 `${BASE_URL}/releases/<version>/<tarball>`。
无论用 HTTP 还是本地目录，都要**保持以下相对层级**（根目录即托管目录，如 `https://xhole.us.to/file/zcode/` 或 `/tmp/zcode/`）：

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

### 使用 `file://` 本地路径（无需 HTTP 托管）

`build:zcode --base-url` 支持 `file://` 协议，`install.sh` 内部用 `curl` 读取，可直接从本地目录安装，适合内网/离线分发。当前 workflow 默认使用：

```bash
pnpm build:zcode --base-url "file:///tmp/zcode/"
```

> 注意：标准 file URI 中路径以三个斜杠开始（`file:///` + 绝对路径），因此 `/tmp/zcode/` 应写作 `file:///tmp/zcode/`。若写成两个斜杠（`file://tmp/...`），部分解析器会把 `tmp` 当作主机名导致找不到文件。

安装时同样指向该目录：

```bash
# 产物需先放到 /tmp/zcode
ZCODE_DIST_BASE_URL="file:///tmp/zcode/" sh /tmp/zcode/install.sh
```

`latest.json` 中会记录该地址作为默认 `baseUrl`。只要目录保持同样层级（`latest.json`、`install.sh`、`releases/<version>/...`），即可离线安装。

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

### 覆盖安装（无需先卸载）

`install.sh` 是幂等的，可直接覆盖安装。它把新版本解压到 `releases/<version>.new` 暂存，再整体替换 `releases/<version>`，最后原子更新 `current` 软链接。`~/.zcode/` 下的会话、设置、`v2/credential-secret` 等不在安装目录内，不受影响。

```bash
# 先用原命令确认目录层级完整
ls /tmp/zcode/latest.json
ls /tmp/zcode/releases/4.0.0/

# 覆盖安装
curl -fsSL file:///tmp/zcode/install.sh | sh
```

> **必须先停掉正在运行的实例**（`pkill -f "zcode.mjs --web"`）。替换会删除运行中进程已加载的文件，老进程随后懒加载模块或派生 `spawn-helper` 子进程时会失败。

`install.sh` 不校验 sha256，如需完整性校验可手动比对：

```bash
cd /tmp/zcode && shasum -a 256 releases/4.0.0/zcode-4.0.0.tar.gz
cat releases/4.0.0/sha256.txt
```

## 4. 首次使用：先解锁登录钥匙串（重要）

ZCode 通过 macOS 钥匙串保存登录凭据。若 `login.keychain-db` 处于锁定状态（常见于用 `.tar.gz` 解压方式安装 Node、未经过官方 pkg 安装、或刚重启/远程登录），`zcode --web` 会启动失败并报：

```
Remote credential storage unavailable. Restore or create the correct private (0600), 32–4096 byte credential-secret file ... 
code: 'CREDENTIAL_SECURE_STORAGE_UNAVAILABLE'
```

**首次使用前先解锁钥匙串：**

```bash
security unlock-keychain ~/Library/Keychains/login.keychain-db
```

然后启动：

```bash
zcode --web
```

为避免每次重启后钥匙串重新上锁导致再次失败，可将下述命令写入 `~/.zshrc`（登录时自动解锁）：

```bash
security unlock-keychain ~/Library/Keychains/login.keychain-db
```

也可在"钥匙串访问"中把登录钥匙串设置为"登录时解锁"。

**备选方案**（无法解锁钥匙串时）：改用凭据密钥文件方式，绕过系统钥匙串。

```bash
# 生成 32–4096 字节的私有密钥文件
head -c 48 /dev/urandom | base64 | tr -d '\n' > ~/.zcode/v2/credential-secret
chmod 600 ~/.zcode/v2/credential-secret
zcode --web
```

注意：`CREDENTIAL_SECURE_STORAGE_UNAVAILABLE` 也可能是**已有凭据的密钥指纹不匹配**（例如更换过密钥来源），此时解锁钥匙串无效，需恢复原始密钥文件。

## 5. 已知无害日志

启动后服务端日志可能出现以下条目，均**不影响使用**：

```
[rpc:call] marketing-touch.query FAIL ... ZodError: expected string, received undefined
```

`marketing-touch.query` 是运营活动/推广位查询接口，参数校验失败只会导致营销卡片不显示，不影响 TUI、Web、登录、会话与 Agent 功能。

```
Unknown channel: window-controller
```

`window-controller` 是桌面端（Electron）专属的 IPC 通道。CLI / Web 模式下没有该模块，服务端收到后忽略即可。

### 模型空响应（`empty_model_response`）

Web 端发消息时若出现：

```
模型未返回任何内容
provider=account:bigmodel-start-plan model=glm-5.4 reason=empty_model_response
```

含义是上游返回 HTTP 成功，但流内 0 文本、0 工具调用、finishReason 非 stop、usage 为 0。判定逻辑见 `apps/zcode-cli/packages/core/src/runtime/helpers/model-errors.ts` 的 `isSuspiciousEmptyModelResult`。

**与本地构建和 #1161 补丁无关**。实测中 `glm-5.4` 会出现，换用其他模型（如 `GLM-5.3-Flash`）即恢复正常。若需进一步归因，可查日志中的 `buildSuspiciousEmptyDiagnostics` 输出字段 `providerBusinessCodeFromMetadata` / `finishReason` / `outboundHeaderKeys`。

## 6. 注意事项

- 产物内含 `darwin-x64` 原生运行时（`@mbears/opentui-core-darwin-x64`、`node-pty/prebuilds/darwin-x64/spawn-helper` 等），与构建机（Linux）无关。
- Linux 构建机无法真实运行 darwin 二进制，workflow 中仅做结构性校验；**x64 真实运行验证请在 Mac Intel 上完成**。
- 运行发行包需要 **Node.js 24.x**；通过 `.tar.gz` 解压并手动加入 PATH 的方式安装 Node 即可，无需官方 pkg。
- 若首次启动报凭据存储不可用，优先执行第 4 节的钥匙串解锁命令。

## 7. 单文件 CLI 产物（方案 A，不含 Desktop/Web）

与第 1~6 节的完整包**并行存在**，二者互不影响：

| 项目 | 完整包 | 单文件 CLI（4.0.0） | 单文件 CLI（4.2.0） |
|---|---|---|---|
| Workflow | `build-zcode-cli.yml` | `build-zcode-tui.yml` | `build-zcode-tui.yml` |
| Release | `zcode-cli-4.0.0` | `zcode-tui-4.0.0` | **`zcode-tui-4.2.0`** |
| 产物 | `zcode-4.0.0.tar.gz`（约 88.5 MB） | `zcode-tui-4.0.0-darwin-x64.tar.gz`（约 12.7 MB） | **`zcode-tui-4.2.0-darwin-x64.tar.gz`（约 15.3 MB）** |
| 安装后占用 | 161.8 MB（实测） | 66.1 MB（实测） | **79.4 MB（实测）** |
| external 包数 | — | 74 | 75 |
| 包含 Web/server | 是 | 否 | 否 |
| #1161 补丁 | 应用 | 不应用（无 Web，无需） | 不应用（无 Web，无需） |
| headless 浏览器 | 是（含 `playwright-core`） | 否 | **是（已恢复）** |

> **v4.2.0 相对 v4.0.0 变化**：上游 `main` 同步到 v4.2.0（提交 `82a618d43999f50b22115cfba5d602ec2c6b9e8b`，上游未打 tag / 未发 Release），
> 并**恢复 `--browser-use=headless`**：`playwright-core@1.59.1` 随包分发，不再被裁剪。

### 构建方式

```bash
# v4.2.0（当前）：上游未打 tag，用完整提交 SHA 锁定
gh workflow run build-zcode-tui.yml --repo bt-worm/zcode-cli-build \
  -f upstream_ref=82a618d43999f50b22115cfba5d602ec2c6b9e8b

# 历史版本 v4.0.0
gh workflow run build-zcode-tui.yml --repo bt-worm/zcode-cli-build -f upstream_ref=v4.0.0
```

只执行 `pnpm --filter "@zcode/cli..." build`，并用 `build.mjs --desktop-agent` 以 minify 重建 `zcode.cjs`（无 sourcemap、保留函数名）。
workflow 克隆步骤先 `fetch` 上游 `main` 与 tags 再 `checkout --detach <ref>`（`git fetch` 不接受短 SHA）。

### 目录结构（解压后）

```
stage/
├── zcode                      # 启动脚本：exec node lib/dist/zcode.cjs
└── lib/
    ├── dist/
    │   ├── zcode.cjs          # 主程序（v4.2.0 约 15.1 MB，minify）
    │   ├── provider/          # 内置 provider 配置
    │   └── THIRD-PARTY-NOTICES.md
    └── node_modules/          # external 闭包（v4.2.0 共 75 个包）
        ├── @zcode/tui/
        ├── @mbears/opentui-core-darwin-x64/
        ├── @napi-rs/keyring-darwin-x64/
        ├── koffi/build/koffi/darwin_x64/koffi.node
        ├── playwright-core/   # v4.2.0 恢复（1.59.1，完整保留）
        └── react/ shiki/ web-tree-sitter/ zod/ ...
```

> `zcode.cjs` 与 `node_modules` **必须保持同级**（都在 `lib/`），否则会报
> `Cannot find package '@zcode/tui'`。

### 部署

```bash
shasum -a 256 -c zcode-tui-4.2.0-darwin-x64.sha256
mkdir -p ~/.zcode-tui && tar -xzf zcode-tui-4.2.0-darwin-x64.tar.gz -C ~/.zcode-tui
~/.zcode-tui/stage/zcode --version
~/.zcode-tui/stage/zcode            # 启动 TUI
ln -sf ~/.zcode-tui/stage/zcode /usr/local/bin/zcode-tui   # 可选
```

配置、会话、密钥仍使用 `~/.zcode/`（`cli/` 存会话/日志/记忆/插件，`v2/` 存凭据/provider/遥测），与完整包共用。需要 **Node.js ≥ 22**。

### 功能取舍（与完整包对比）

已确认**保留**：TUI 交互、代码高亮（shiki 全量语言）、tree-sitter 解析、
动态工作流 AST 分析（typescript）、本地 MCP server、HTTP 客户端（undici）、
钥匙串（keyring）、FFI（koffi）、`app-server` / `agent-server` 协议模式、
`--prepare-storage`、plugin-host、**headless 浏览器（`playwright-core@1.59.1`）**。

**headless 浏览器的使用前提**：

- 本包**不打包浏览器内核**，运行时探测**本机已安装**的 Chrome/Chromium/Edge：
  `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`、
  `/Applications/Chromium.app/Contents/MacOS/Chromium`、
  `/Applications/Microsoft Edge.app/Contents/MacOS/Microsoft Edge`。
  也可用 `--browser-executable <绝对路径>` 显式指定。
- `--browser-use=headless` 只能配合 `-p/--prompt`、`--target` 或 TUI 使用。
- 浏览器登录态默认在 `~/.zcode/cli/browser-state.json`，可用 `--browser-state <path>` / `--no-browser-state`（均仅 headless 下可用）。
- 验证命令：
  ```bash
  ~/.zcode-tui/stage/zcode -p "open https://www.baidu.com , and tell me the title of the webpage" --browser-use=headless
  ```

已**舍弃**：

| 舍弃项 | 影响场景 | 说明 |
|---|---|---|
| Web 前端（`web/`） | 浏览器图形界面 | CLI 4.0.0 本无 `--web` 入口 |
| HTTP Server（`server/entry-http.js`） | 独立服务端、多端 Web 托管 | 仅完整包提供 |
| SSH 远程（`ssh2`） | SSH 连接远程主机 | 只在 `packages/server` 使用，CLI 架构无入口 |
| PTY 终端（`node-pty`） | 内置 shell 终端 | `@zcode/cli` 源码零引用 |
| Browser Use 官方插件（`@zcode/browser-use-plugin` + `@zcode/node-repl-host`） | 模型调用 `browser_navigate` 等 node_repl 工具 | 方案 1 未纳入（需方案 2） |
| React DevTools（`react-devtools-core`） | React 调试 | tui/dist 零引用，无运行时影响 |
| 所有 `*.map`、测试、文档、其他平台原生二进制 | — | 纯体积裁剪，无功能损失 |

#### 关于「headless 运行时」与「Browser Use 插件」的区别

- **headless 运行时**（已恢复）：`playwright-core` + `createManagedCdpBrowserRuntime`，
  由 `--browser-use=headless` 启用，zcode 内部可启动并控制浏览器。已实测通过。
- **Browser Use 插件**（未纳入）：模型可见的 `node_repl` 工具（如 `mcp__node_repl__js`），
  依赖 `@zcode/browser-use-plugin` 的 `dist`/`skills`/`docs` 与 `@zcode/node-repl-host` 的
  `dist/mcp/server.js`，属于**方案 2** 的范围。

### 如需恢复某项能力

- **Browser Use 插件（模型级浏览器工具）**：走方案 2，把两个插件包资产并入发行包（估算 +10~15 MB，见下）。
- **SSH / Web / PTY**：使用完整包 `zcode-cli-4.0.0`。
- **进一步瘦身**：可裁剪 `@shikijs/langs`（9.9 MB）为常用语言子集。

### 附：接入 Browser Use 插件的磁盘增量估算（方案 2）

以下为按源码与 npm 元数据**估算**，未经实构建（仅供决策参考）：

| 组成 | 估算 | 说明 |
|---|---|---|
| `@zcode/browser-use-plugin` 资产（`dist`/`skills`/`docs`/`plugin.json`） | ~0.2–1 MB | 源码仅 1 个 `src/browser-client.ts`，构建为单个 `scripts/browser-client.mjs`；docs 是 md/json |
| `@zcode/node-repl-host`（`dist/mcp/server.js`） | ~0.5–2 MB | esbuild 单文件 bundle，15 个 src 文件内联 |
| `@modelcontextprotocol/server@2.0.0`（+ `@modelcontextprotocol/core`） | ~2–6 MB | npm `unpackedSize` 合计约 6.3 MB；若已被 bundle 内联则可能不需要单独装 |
| 可能新增的运行时包（按需） | 0–5 MB | 取决于 `node-repl-host` bundle 是否 external 了 `sharp`/`zod` 等（`sharp` 为 external，但 CLI 路径未必触发） |

**合计估算：约 +10–15 MB 解压后占用，tar.gz 约增 3–5 MB。**
接入后还需处理：插件注册/启用流程、`plugin.json` 版本匹配、`runtimeFeatures.browserUse` 注入，
属于比方案 1 更复杂的改造，建议在方案 1 稳定后再评估。
