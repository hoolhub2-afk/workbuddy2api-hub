# `X-Device-Token` 配置教程（国内版 CN）

本文提供从零配置 `X-Device-Token`（`device_token_file`）的完整步骤，用于解决国内版（CN）账号「重登后连续请求 20 次正常、第 21 次返回 `401` / `refresh` 返回 `12153 invalid_grant: refresh token revoked`」的问题。

> **说明**：本仓库与 Docker 镜像**不内置**官方 `turing-sdk`、`node.exe` 或 Wine 运行时，也不会伪造假的 `X-Device-Token`。未配置真实 token 时，网关会优雅省略该请求头。

---

## 0. 先看自己需不需要配

| 使用场景 | 是否需要配置 |
| --- | --- |
| **仅使用国际版（Intl）** | **不需要**（`upstream.device_token_intl` 默认为 `false`，直接升级使用） |
| **使用国内版（CN）且遇到 20 次请求后 401 / `12153`** | **需要** |
| **仅使用 `product=cli` 身份** | **不需要**（CLI 身份无论哪个区域均不发送 `X-Device-Token`） |

### 优先级与生效规则

网关（Python 与 Go 双内核一致）按以下顺序读取 `X-Device-Token`：

1. `upstream.device_token_file`（文件内容非空且 ≤ 1KB，进程内缓存 TTL 为 **60 秒**）
2. 账号凭据文件中的 `deviceToken` / `device_token`（OAuth 登录时自动持久化）
3. `upstream.device_token`（全局静态回退）

区域开关：
- **国内版（CN）**：默认开启。
- **国际版（Intl）**：默认关闭（避免把多个国际版账号关联到同一个设备 token）。如需显式开启，在 `settings.json` 的 `upstream` 中设置 `"device_token_intl": true`。
- **CLI 身份（`product=cli`）**：无论哪个区域均不发送。

> **多账号提示**：当前 `v2.9.0` 的 `upstream.device_token_file` 是**全局单文件**，配置后全部非 `cli` 的 CN 账号会共用同一个实时 token（与 `workbuddy2api-panel` 一致）。上游视角相当于这些账号共用一台设备，大批量账号使用前请自行评估风控风险。

---

## 1. 第一步：准备外部 Feeder 定时生成 token 文件

网关本身不执行闭源 `turing-sdk`，也无法靠纯 Python/Go 代码随机生成有效票据。需要外部进程每 **3–4 分钟**调用官方 WorkBuddy 桌面端自带的 `native/turing-sdk`，生成真实 `v3:...` 令牌并**原子写入**一个纯文本文件（单行、去除首尾空白、≤ 1KB；先写临时文件再 `mv` / `rename`，避免读到半截内容）。

### 方案 A：Windows 宿主机（本机已安装官方 WorkBuddy，最简单）

1. 在官方 WorkBuddy 安装目录下找到 `native/turing-sdk/` 目录（约 850KB）。
2. 使用 Node.js 22（与官方 Electron 内置 Node 版本一致）运行脚本加载该官方模块并生成 `v3:...` token。
3. 将结果原子写入固定路径，例如 `C:\workbuddy\device-token.txt`。
4. 用「任务计划程序」或后台循环脚本每 **3–4 分钟**执行一次。

### 方案 B：Linux 无头服务器（`wine64` + Windows `node.exe` + systemd）

无需额外 Windows 电脑，可直接参考社区实测流程：

1. 安装 Wine（仓库自带版本即可）：
   ```bash
   sudo apt-get install -y --no-install-recommends wine64
   ```
2. 在服务器新建目录（例如 `/opt/turing-linux/`），放入：
   - 官方 Windows 桌面端安装目录中的 `native/turing-sdk/` 整个目录；
   - Windows 版 `node.exe`（v22.21.1，与 Electron 内置 Node 版本一致）；
   - 调用 `native/turing-sdk` 并把 token 原子写入 `/var/lib/workbuddy/device-token.txt` 的脚本。
3. **关键避坑（管道阻塞）**：通过 `wine64` 运行 `node.exe` 时，`wineserver` 可能继承并长期占用 stdout/stderr 管道句柄，导致 `subprocess.check_output` 或 shell `$(...)` 永久卡死。**请务必把 stdout/stderr 重定向到临时文件后再读取**。
4. 用 `systemd.service` + `systemd.timer` 定时刷新（例如 `OnUnitActiveSec=180s`）：
   ```ini
   # /etc/systemd/system/wb-device-token.timer
   [Unit]
   Description=Refresh WorkBuddy X-Device-Token every 3 minutes

   [Timer]
   OnBootSec=15s
   OnUnitActiveSec=180s
   Unit=wb-device-token.service

   [Install]
   WantedBy=timers.target
   ```

### Docker / NAS 部署挂载示例

在宿主机持续更新 `/host/path/device-token.txt` 后，将其以只读方式挂载进容器（**推荐挂载目录而不是单文件**，这样宿主机 `mv` 原子替换 inode 后容器内能立即看到新内容）：

```yaml
volumes:
  - /host/path/turing-token:/app/turing-token:ro
```

然后网关里填**容器内路径**：`/app/turing-token/device-token.txt`。

---

## 2. 第二步：在网关里配置 `device_token_file`（二选一）

### 方式 1：直接在网页看板配置（推荐，免重启）

1. 打开看板 **「设置」→「网络」**，找到 **「设备 Token 文件」** 卡片；
2. 在 **「Token 文件路径」** 填入文件的**绝对路径**（Docker 部署填**容器内**挂载路径，如 `/app/turing-token/device-token.txt`）；
3. 点 **「保存路径」**，再点 **「重新加载」**；
4. 页面显示 `来源：文件` 以及脱敏后的 token 长度，即表示加载成功（之后每 **60 秒**自动重读，无需重启网关）。

### 方式 2：直接编辑 `settings.json`

编辑账号目录下的 `settings.json`（源码新装在 `data/accounts/settings.json`，便携版 / Docker 在 `accounts/settings.json`）：

```json
{
  "upstream": {
    "device_token_file": "/app/turing-token/device-token.txt",
    "device_token": "",
    "device_token_intl": false
  }
}
```

保存后可调用管理端点立即清缓存生效（响应仅返回来源、长度与状态，不回显 token 明文）：

```text
POST /settings/device-token/reload
```

登录接口也支持通过环境变量临时覆盖（仅对允许发送该头的区域生效）：
- `CODEBUDDY_LOGIN_DEVICE_TOKEN`：直接指定 token 值
- `CODEBUDDY_LOGIN_DEVICE_TOKEN_FILE`：从文件读取 token 值

---

## 3. 第三步：重登国内版（CN）账号（关键）

已经因缺失 `X-Device-Token` 而创建（或已被 `12153` 吊销）的旧会话，**仅在后期补填 `device_token_file` 不会重置上游风控状态**。确认文件已加载后，请重新执行一次 OAuth 扫码登录：

- 登录发起（`POST /v2/plugin/auth/state`）与轮询取票（`GET /v2/plugin/auth/token`）会自动带上这份 `X-Device-Token`（不会发往 `LOGIN_ACCOUNT_PATH`）；
- 登录成功后该 token 会自动写入账号凭据文件的 `deviceToken` 字段；
- 后续续期（`refresh`）、对话（`chat`）与媒体请求均会优先读取最新的 `device_token_file`。

---

## 4. 验收与常见排查

- **未显示已加载 / 长度为 0**：检查路径是否为绝对路径、运行网关的用户是否有读权限、文件是否为单行纯文本且 **≤ 1KB**。
- **Docker 宿主机更新了但容器内不变**：如果是直接 `-v /host/file:/container/file`，宿主机用 `mv` 原子替换会导致 inode 脱钩；改用**挂载目录**或原地覆写即可。
- **刚更新完想立刻生效**：面板点一次 **「重新加载」**（或调用 `POST /settings/device-token/reload`），不用等 60 秒 TTL 到期。
- **多号关联提醒**：全局 `device_token_file` 会让所有非 `cli` 的 CN 账号共享同一个 `X-Device-Token`；不要为了多号去随机伪造假字符串（校验不过风险更高）。
