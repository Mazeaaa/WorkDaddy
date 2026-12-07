# WorkDaddy

WorkDaddy 是 WorkBuddy / CodeBuddy 桌面端的本地增强层：通过 Chrome DevTools Protocol 连接正在运行的 Electron 客户端，注入一个悬浮面板，并提供本机 HTTP 守护进程，用于账号备份与切换、主题、会话、模型、自动化、成长计划等日常操作。

**不改官方安装包，不修改 `app.asar`，不替换客户端签名。**

---

## 仓库状态

> **原仓库已删库。**
>
> 上游仓库 `https://github.com/babygoton/WorkDaddy` 已删除，访问返回 `404`，其 Releases、Issue、Wiki 一并不可用。
>
> 本仓库 `https://github.com/Mazeaaa/WorkDaddy` 是上游删库后保留下来、并继续在此维护的副本之一。社区里还有其他人 fork 的副本，但那些副本不由本仓库维护，也不保证包含下文的兼容性修复；请以本仓库的提交与 Releases 为准。

---

## 适配的 WorkBuddy 版本

| 项目 | 版本 |
| --- | --- |
| WorkBuddy 客户端 | **5.12.3**（Windows 国内版，版本化安装布局） |
| WorkDaddy daemon | **1.3.15**（buildId `release-1.3.15-versioned-app-key`） |
| 实测环境 | Windows，安装目录 `D:\Program Files\WorkBuddy`，用户数据 `%APPDATA%\WorkDaddy` |

本仓库与上游的不同之处，就是针对 WorkBuddy 5.12.3 做了一次修复（见下节）。除该修复外，其余代码与上游删除前的状态一致。

### 本仓库包含的修复：5.12 版本化布局导致的取钥失败

**现象**

账号列表里昵称、手机号显示 `(已加密)`，成长计划中「连续登录」长期停留在“连续登录读取失败”，账号积分仍能显示（读的是本地缓存）。daemon 日志报：

```
[growth-daily] 查询 <uid> 失败: 备份中无 accessToken
[wd-compat] 解密失败 accessToken: exit=0
```

**原因**

- WorkBuddy 5.12 起改用版本化布局：顶层 `WorkBuddy.exe` 变成一个约 544 KB 的 .NET 启动器（stub），真正的 Electron 主程序位于 `versions\<版本>\WorkBuddy-app.exe`（约 200 MB）。
- WorkDaddy 用 `ELECTRON_RUN_AS_NODE=1` 复用该二进制以取得 at-rest 加密密钥。启动器只会打印 `activation-log launch version=5.12.3` 并以 code 0 退出，不执行 Node 脚本，取钥必然失败。
- 取不到密钥，`accessToken`/`nickname`/`phoneNumber` 就停留在 `$wbEncrypted` 信封里，`accessToken` 被解析为空串，所有依赖账号 token 的功能（连续登录、领取奖励、积分刷新）连带失效。
- 另外原实现只扫描 `%ProgramFiles%\WorkBuddy\versions`，而实际安装目录可能在 `D:\Program Files\WorkBuddy`，版本化目录根本没被扫到。

**修复**（`scripts/lib.js` → `wdCompatWindowsExeCandidates`）

1. 安装根改为以已配置主程序的父目录为主（支持 `D:\Program Files\WorkBuddy` 等自选路径），Program Files / `%LOCALAPPDATA%` 仅作兜底探测。
2. 扫描各安装根下 `versions\<ver>\*-app.exe`，版本号降序优先，直接从真正的 Electron 主程序取钥。
3. 增加 ≥20 MB 体积过滤，排除 stub 启动器，避免取钥时误拉起一个客户端实例。
4. `DAEMON_VERSION` 1.3.14 → 1.3.15，让启动器替换内存中仍是旧代码的 daemon。

**验证**

| 账号 | 连续登录 | 昵称 / 手机号 |
| --- | --- | --- |
| `f587b4b8…` | 7 天（7d 档可领取） | 正常显示 / 正常显示 |
| `eee4a936…` | 2 天 | 正常显示 / 正常显示 |

`/api/accounts`、`/api/growth/streak` 均返回明文；重启后 `解密失败` 计数为 0。

对应提交：`f63afc9` — `fix: obtain wd-compat key from versioned WorkBuddy app binary`。

---

## 功能

| Tab | 能力 |
| --- | --- |
| **账号** | 账号数、积分、模型频率限制与解封时间、签到状态、连续活跃天数、成长任务与 Buddy 旅行状态；切换 / 删除 / 登录新账号；加密导入导出账号备份 |
| **主题** | WorkBuddy：接管主题与六种外观（含跟随系统）、壁纸、头像、背景；CodeBuddy：仅黑白悬浮机器人设置 |
| **会话** | 按账号与时间筛选、批量复制 / 删除、切换账号时自动复制会话与工作空间 |
| **模型** | 当前模型与备选模型管理，支持备份、复制、编辑、启用、连通测试与批量删除 |
| **增强** | 权限免打扰、异常中断自动续接、会话分支、暂存提示词、快捷短语（输入框插件仅 WorkBuddy 系客户端） |
| **自动化** | 从 GitHub / Gitee 发现并导入任务、让 WorkBuddy 生成任务、配置触发方式、查看运行日志、JSON / ZIP 导出 |
| **电脑** | 允许 / 持续禁止休眠，或在所有 AI 任务结束后自动恢复休眠 |
| **关于** | 版本信息、检查并安装更新、脱敏错误诊断开关 |
| **设置** | 中文 / 英语切换，首次打开按系统语言匹配 |

支持的客户端与 profile：

| 客户端 | 安装包品牌 | profile | 本地 API 端口 | CDP 端口 |
| --- | --- | --- | --- | --- |
| WorkBuddy 国内版 | WorkDaddy | `workbuddy-cn` | 47832 | 9222 |
| WorkBuddy AI 国际版 | WorkDaddy AI | `workbuddy-ai` | 47833 | 9223 |
| CodeBuddy CN | CodeDaddy CN | `codebuddy-cn` | 47834 | 9224 |
| CodeBuddy 国际版 | CodeDaddy | `codebuddy-intl` | 47835 | 9225 |

CodeBuddy 额外使用本机主进程调试端口 `9244` / `9245` 访问原生登录态与会话存储，且不展示「增强」页。

---

## 仓库结构

```
scripts/
  daemon.js            本地服务 + CDP 协调器（含账号、积分、成长、自动化等 API）
  inject.js            注入到渲染进程的面板 UI 与内联样式
  lib.js               账号文件解析、备份、切换、数据目录兼容、at-rest 解密
  theme-patches.js     WorkBuddy 自身 DOM 的样式补丁
  growth-active.js     成长计划 / 连续登录 / 奖励领取接口
  automation*.js       自动化任务的发现、运行时、导入导出
  session-*.js         会话同步、复制、分叉、置顶
  win-launcher.js      启动器；watchdog.js 守护 daemon 进程
  install-win.ps1 / Install-WorkDaddy.cmd / Stop-WorkDaddy.cmd / Uninstall-WorkDaddy.cmd
  install.sh / install-linux.sh / relaunch-with-cdp*.sh / build-*           macOS 与 Linux 路径
AGENTS.md              开发约定（改动前必读）
```

运行时是纯 Node.js + 浏览器 JavaScript，没有 `package.json` 构建管线；`scripts/` 为唯一源码。

---

## 运行

### 发布包

优先使用本仓库 [Releases](../../releases) 中与客户端匹配的安装包（`WorkDaddy-Setup-x.y.z.exe` 等）。若本仓库尚未发布对应版本，请按下节从源码安装。

### 从源码安装（Windows）

```bat
:: 解压或克隆到有写权限的目录，然后双击顶层入口
Install-WorkDaddy.cmd
```

它会复制到 `%LOCALAPPDATA%\Programs\WorkDaddy`、创建桌面快捷方式、启动守护进程并以调试模式拉起 WorkBuddy。停止与卸载使用同目录的 `Stop-WorkDaddy.cmd`、`Uninstall-WorkDaddy.cmd`。

也可以直接运行脚本入口：

```bat
scripts\install-win.cmd
scripts\launcher.cmd
```

Node 运行时优先复用 WorkBuddy 自带的 `~\.workbuddy\binaries\node`，无需自行安装 Node.js。

### 从源码安装（macOS / Linux）

```bash
bash scripts/install.sh              # 创建备份目录并启动守护进程
bash scripts/relaunch-with-cdp.sh    # 以调试模式重启 WorkBuddy（端口 9222）
```

```bash
bash scripts/install-linux.sh
WBSWITCH_PROFILE=workbuddy-ai bash scripts/workbuddy-ai-linux.sh install
```

四个客户端共用同一套 daemon，靠 profile 绑定目标，不靠“第一个 CDP 端口”猜测：

```bash
WBSWITCH_PROFILE=workbuddy-cn   bash scripts/relaunch-with-cdp.sh
WBSWITCH_PROFILE=workbuddy-ai   bash scripts/relaunch-with-cdp.sh
WBSWITCH_PROFILE=codebuddy-cn   bash scripts/relaunch-with-cdp.sh
WBSWITCH_PROFILE=codebuddy-intl bash scripts/relaunch-with-cdp.sh
```

自定义客户端路径（企业专享版 / VPC 客户端）：

```bash
node scripts/workbuddy-target.js --configure --platform win32 \
  --profile workbuddy-cn \
  --binary "D:\Program Files\WorkBuddy\WorkBuddy.exe" \
  --data-dir "%APPDATA%\WorkDaddy"
```

---

## 工作原理

```
┌─────────────┐  --remote-debugging-port=9222  ┌──────────────┐
│  WorkBuddy  │ <───────────────────────────> │  WorkDaddy   │
│  (Electron) │       Chrome DevTools          │   daemon.js  │
│  渲染进程    │  ←── Runtime.evaluate ────     │  HTTP :47832 │
│  右下角面板  │       注入 inject.js           │   本地 API    │
└─────────────┘                                └──────────────┘
```

1. 启动器只给客户端多带一个 `--remote-debugging-port`，二进制与签名原封不动。
2. daemon 通过 CDP 监听登录 / 认证网络事件，并用文件监听兜底，每次登录或刷新 token 都按 `account.uid` 备份到稳定目录。
3. `Runtime.evaluate` 把 `inject.js` 注入渲染进程，在右下角渲染机器人按钮与多标签面板。
4. 面板通过 `fetch` 调用 `127.0.0.1:47832` 的本地 API 完成切换账号、应用主题、查询成长进度等操作。
5. 账号备份与配置只留在本机；登录、积分等按需访问官方 API，更新检查访问 GitHub Releases，模型连通测试会向你配置的地址发送请求与 API Key。

---

## 兼容性与已知边界

- **WorkBuddy 5.12.x**：版本化布局，取钥依赖 `versions\<ver>\*-app.exe`；客户端升级新增版本目录后自动取最高版本，无需再改代码。
- **WorkBuddy 5.11 及更早**：顶层 `WorkBuddy.exe` 本身就是 Electron 主程序（≥20 MB），仍可直接取钥，逻辑向后兼容。
- **自选安装路径**：以 `workbuddy-target.json` 中配置的二进制父目录为主要扫描根；`C:\Program Files`、`%LOCALAPPDATA%` 仅兜底。
- 同一 profile 不能同时运行安装版与便携版，也不能同时运行两份便携版。
- 定时与事件触发的自动化任务需要 daemon 常驻；涉及页面交互的步骤还需要对应客户端在线。
- 面板内的自动更新在 Windows / macOS 可用，Linux 请安装新版 DEB。

---

## 数据位置

| 平台 | 数据目录 |
| --- | --- |
| Windows | `%APPDATA%\WorkDaddy`（账号备份在 `accounts\`，日志 `daemon.log`） |
| macOS | `~/Library/Application Support/WorkDaddy` |
| Linux | `~/.config/WorkDaddy` |

账号备份内含可恢复登录态的 token，请按密码级别保管；导出的账号文件使用 AES-256-GCM 加密，密码不写入文件。

---

## 安全与隐私

- 账号备份、主题与本地配置不上传；登录、积分、成长查询会访问 WorkBuddy / CodeBuddy 官方 API。
- 脱敏错误诊断默认开启，可在「关于」页关闭；`WORKDADDY_TELEMETRY=0/1` 可作为启动时的强制覆盖。上报内容经过脱敏与截断，不含账号、会话内容、token 或 API Key。
- 本项目不写入 `app.asar`，不替换客户端签名，不修改官方安装包。

---

## 许可与声明

本项目采用 [GNU Affero General Public License v3.0](LICENSE)（`AGPL-3.0-or-later`）。

- 本项目与 WorkBuddy / CodeBuddy 官方无隶属关系，未获其授权或认可；相关商标与资源归各权利人所有。
- 第三方主题、壁纸、背景图等素材仅作演示，商用前请自行确认权利。
- 原仓库已删除，本仓库不对上游历史行为、第三方分发版本承担责任。

---

## 致谢

感谢上游作者与所有贡献者在仓库删除前付出的工作；本仓库在此基础上仅做兼容性维护。
