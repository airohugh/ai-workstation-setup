---
status: draft
date: 2026-12-08
edition: shareable-execution-v1.1
---

# 在电脑上稳定使用 Claude 的网络环境搭建指南（执行版）

> **第一版，欢迎反馈卡点。** 这是面向他人电脑实操的公开执行版第一版，每一步怎么设、怎么验都拆开了，卡在哪一步欢迎按 [FAQ-常见卡点与反馈.md](FAQ-常见卡点与反馈.md) 末尾的模板提 Issue（**不要贴任何真实 IP、密钥、UUID 或订阅链接**）。

## 本版结构：网络归网络，账号归账号

为了不把新手卡死在半路，本手册拆成**两个独立板块 + 三个可选进阶模块**：
- **板块一：核心网络环境搭建（主线 1 → 4 步，做完即闭环）**——把电脑的固定独立出口、三层分流、专用浏览器、TUN 和开机自启/到期提醒全部配齐并验证通过（已有节点与 Clash Verge 的用户也可直接跳到第 3 步）。
- **可选进阶（均可按需跳过）**：[可选-香港链式备用.md](可选-香港链式备用.md)（直连不稳时的电脑链式备用）、[可选-手机-Shadowrocket小火箭.md](可选-手机-Shadowrocket小火箭.md)（手机分流）与 [可选-手机-Tailscale出口节点.md](可选-手机-Tailscale出口节点.md)（手机一键全局出口；两种手机方案二选一，不可同时开启）。
- **板块二：账号注册、订阅与三端接入（独立板块）**：[账号-注册订阅与三端接入.md](账号-注册订阅与三端接入.md)——等板块一全部验证通过后，再按你自己的账号与支付条件单独推进，不与网络搭建混在一起。

---

## 三条红线与免费声明

- **免费分享个人实操经验**：不提供任何网络接入服务，不出售账号或节点，**不卖、不代搭、不分享个人服务器和账号**。
- **全部资源各自独立注册**：机场订阅、美国服务器、邮箱、Claude 账号与订阅付款方式均由你本人注册购买、自行保管，不与作者或任何人共用。
- **绝不收录规避验证的做法**：不收、不教「买过 KYC 的账号」「免 KYC 注册」「填假国外账单地址」「把时区或系统地区伪装成日本」等做法。

## 先知道的地区政策与风险（官方原文）

- **Anthropic 支持地区政策**（https://www.anthropic.com/supported-countries ，2026-11-12 生效）：中国大陆、香港不在支持名单中，页面明确写明 `"Any country or region not listed is unsupported."`，并按**使用人实际所在物理位置**判断：`"Use by persons while physically located in an unsupported region"`，不以出口 IP 所在国家为准。
- **封号与退款说明**（https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals ）：列出 `"Account creation from an unsupported location"`；因违反条款被终止的订阅不予退款。
- **边界说明**：本指南只能帮你把网络出口固定下来、减少出口漂移导致的异常，**不能使身处不支持地区的使用行为符合服务条款**，相关账号风险需自行评估并承担。

---

## 实测覆盖状态

| 平台 / 环节 | 当前实测状态 |
|---|---|
| macOS（Apple Silicon / Intel）客户端、三层分流、专用 Chrome、TUN、可选链式备用 | **已长期实测**（来自日常生产环境验证） |
| 服务器端 Xray `v26.3.27` + VLESS + REALITY + `nftables` + `net.mptcp.enabled=0` | **已实测可用**（全新空白服务器照本手册从零首跑待首例验证，标「未实测」） |
| Windows 11：`curl.exe`、Mihomo 配置语法与本地端口、Chrome 独立配置目录、原生 VLESS+REALITY 出网、TUN 双目标分流 | **已实测**（2026-12-07 真机隔离内核验证） |
| Windows 11 + 非 Claude 智能体（WorkBuddy）照手册跑第 3 步：现场查最新版下载、假密钥安全替换写 `Script.js`、PowerShell 5.1 UTF-8 避坑、内置 Administrator 开 TUN、桌面 `.cmd` 专用 Chrome、计划任务开机自启 | **已实测**（2026-12-08 西安 Win11 真机验证） |
| Windows 空白新机从零安装、普通（非管理员）账户开 TUN、Windows 真实香港节点备用链、Windows 内核控制接口读取、重启后自动恢复、板块二（账号与客户端接入）手机 App 内购付款 | **未实测**（文中均已标出，欢迎首跑后按 FAQ 模板反馈） |
| 手机端可选模块：Shadowrocket 小火箭分流（`可选-手机-Shadowrocket小火箭.md`）、Tailscale Exit Node 出口（`可选-手机-Tailscale出口节点.md`） | **未实测**（全新手机端按本手册从零流程尚未实测，文中已标出，欢迎首跑后按 FAQ 模板反馈） |

---

## 目录与执行顺序

### 板块一：核心网络环境搭建（主线 1 → 4 步）

**规矩：上一步「怎么验证」全过，才进下一步。**

| 步 | 文件 | 目标 | 做完的标志 | 你要准备的 | 主要谁做 |
|---|---|---|---|---|---|
| 0 | [0-新手概念速查.md](0-新手概念速查.md) | 理解架构、红线与上路自检 | 确认网络前提就绪 | — | 人 |
| 1 | [1-电脑能翻墙.md](1-电脑能翻墙.md) | 装 Clash Verge Rev 并导入支持 mihomo 的机场订阅 | 能打开 `google.com` 与 `claude.ai` 首页（仅打开、不注册） | 独立新邮箱；支持 mihomo 的有效机场订阅 | 你买订阅、装软件；智能体核对与验证 |
| 2 | [2-自己的美国服务器.md](2-自己的美国服务器.md) | 购入独立美国服务器，部署 Xray（VLESS + REALITY） | 服务器端五项检查过（出口 IP 在第 3 步验） | NodeMach 账户与付款（CN2 GIA Lite $9.99/月） | 你注册付款、首次登录粘公钥；智能体部署 |
| 3 | [3-Claude只走固定出口.md](3-Claude只走固定出口.md) | 三层分流：Claude 钉死在自己服务器，不通就断 | 连接面板里 `claude.ai` 链路全为 `MY-SERVER`，`7898` 出口 = `<SERVER_IP>` | Google Chrome | 智能体写脚本与建启动器；你重新激活、开 TUN 看面板 |
| 4 | [4-长期稳定.md](4-长期稳定.md) | 开机自启自动恢复 + 到期提醒 + 断网排查序 | 重启后自动拉起、专用 Chrome 正常、日历设好到期前 7 天与 1 天提醒 | 日历工具 | 智能体设自启与查服务；你设提醒并重启验收 |

### 可选进阶（均可跳过）

| 模块 | 文件 | 何时需要 | 做完的标志 |
|---|---|---|---|
| 可选（电脑） | [可选-香港链式备用.md](可选-香港链式备用.md) | 直连美国服务器遇抖动/阻断，且订阅里有可用香港节点时才开；**否则直接跳过**，保持 `USE_CHAIN_BACKUP = false` | 仅留备用链时 `claude.ai` 首页可用且 `7898` 出口仍为 `<SERVER_IP>` |
| 可选（手机二选一） | [可选-手机-Shadowrocket小火箭.md](可选-手机-Shadowrocket小火箭.md) | 手机需按域名分流（仅 Claude 走美国服务器、国内直连），且手机网络可直连服务器；**与 Tailscale 互斥** | 关 Wi-Fi/Tailscale 后小火箭测速正常、`claude.ai` 可开且代理日志命中 `MY-SERVER` |
| 可选（手机二选一） | [可选-手机-Tailscale出口节点.md](可选-手机-Tailscale出口节点.md) | 不想配小火箭规则，或手机直连服务器 TCP 端口被阻断时；**全机全局不分流，与小火箭互斥** | 手机开 Exit Node 后 `api.ipify.org` 等于 `<SERVER_IP>`、`claude.ai` 可开、服务器 `tailscale status` 在线 |

### 板块二：账号注册、订阅与三端接入（独立板块）

| 板块 | 文件 | 硬前提 | 目标与做完的标志 | 你要准备的 |
|---|---|---|---|---|
| 账号接入 | [账号-注册订阅与三端接入.md](账号-注册订阅与三端接入.md) | **板块一第 1–3 步全过**（建议第 4 步也已做好；可选备用开不开均可） | 完成注册、按需订阅，网页、桌面 App、Claude Code CLI 三处正常问答且连接面板全走 `MY-SERVER` | 独立新邮箱、支持地区手机号、自有海外 Apple ID 或海外 Google 账号 |

### 配套

- [FAQ-常见卡点与反馈.md](FAQ-常见卡点与反馈.md)：12 个高频卡点排查 + 脱敏 Issue 反馈模板。

---

## 给电脑本地智能体的开场提示词（可直接复制）

本仓库不仅给人看，更是写给你电脑上的本地智能体（WorkBuddy、Codex、千问办公、Antigravity、Hermes 等）直接执行的。把本仓库下载或克隆到你电脑上后，新建对话，把下面整段话发给你的智能体：

> 我是这台电脑的主人。请按当前目录里的手册推进，严格遵守以下规则：
>
> **【先弹出模块自选菜单，再按需执行】**
> - 动手前，**先向我列出以下可选模块菜单并让我勾选要做的组合**，等我回复确认后再只读取并按顺序执行我选中的模块：
>   1. **从零完整搭建电脑网络（板块一第 1 → 4 步）**：`1-电脑能翻墙.md` → `2-自己的美国服务器.md` → `3-Claude只走固定出口.md` → `4-长期稳定.md`；
>   2. **已有节点与 Clash Verge，只配电脑分流（直接第 3 步）**：仅跑 `3-Claude只走固定出口.md`（需要开机自启再补 `4-长期稳定.md`）；
>   3. **可选-电脑香港链式备用**：`可选-香港链式备用.md`（默认跳过，保持 `USE_CHAIN_BACKUP = false`；仅直连不稳时开启）；
>   4. **可选-手机端接入（二选一，互斥不可同时开）**：`可选-手机-Shadowrocket小火箭.md`（按域名分流）或 `可选-手机-Tailscale出口节点.md`（一键全局出口）；
>   5. **独立板块二-账号与三端接入**：`账号-注册订阅与三端接入.md`（仅在网络验证通过并由我明确要求进入时再做，不要擅自替我注册或登录任何账号）。
>
> **【必须写死的规则】**
> 1. **回合协议**：每一步先读完该步整份文档再动手。遇到标为「人做」的动作，立刻停下，用大白话写清楚要我打开什么窗口、点哪里或填什么，然后结束这一轮等我回复，绝对不要替我注册账号或付款。
> 2. **凭据不回显**：本地密钥存放在 `~/myserver-keys/` 目录（由我手工从服务器抄入）。你修改脚本、配置或为手机端生成临时扫码二维码时，必须通过本地脚本从 `~/myserver-keys/` 读文件替换占位符，严禁在对话、日志或命令回显中打印服务器 IP、UUID、REALITY 公钥/私钥、short-id 或机场订阅链接原文——对话里只汇报「已写入 + 字符长度」；手机临时二维码确认扫完后立即删除。
> 3. **架构红线**：`🔒Claude` 策略组里只能放我自己的服务器节点（仅开启可选备用时可加经前置的同一台服务器），绝不能放普通机场节点；Claude 规则必须排在最前面；域名匹配只用 `DOMAIN-SUFFIX` 不用 `DOMAIN-KEYWORD`；每次改完扩展脚本后必须提醒我重新激活订阅让内核重新生成配置；手机端小火箭与 Tailscale 互斥提醒不可遗漏。
> 4. **编码安全（Windows）**：Windows PowerShell 5.1 默认用本地编码（GBK）读写文件，会破坏脚本里的中文组名（如 `🔒Claude`、`MY-SERVER-经狗狗`）和 Emoji。优先使用 Node.js 或 Python 显式指定 UTF-8 无 BOM 读写含中文的脚本并用 `node --check` 校验；若全新空白 Windows 电脑两者都未安装，**必须改用 PowerShell `.NET` API 显式指定 UTF-8 无 BOM 读写**（`[System.IO.File]::WriteAllText($path, $content, [System.Text.UTF8Encoding]::new($false))`），严禁直接使用 `Set-Content` 或 `Out-File` 默认编码。
> 5. **验证结论规范**：每步末尾「怎么验证」的每一项，汇报结论只能写三种之一：**过** / **没过** / **没测（写清原因，例如订阅 403、未重启等）**。不要拿「查 IP 网站显示的 IP」来判断 Claude 的出口，必须以 Clash Verge 连接面板（或 Mac 内核 `/connections` 接口）的 chains 为准。
>
> **【按本机现场灵活处理的项（不要死搬文档字面）】**
> - Clash Verge Rev 的最新版本号、GitHub 下载安装包具体文件名、界面菜单的准确中文/英文名称、设置页显示的本机混合端口实际值、专用 Chrome 启动器格式（若 `.lnk` 被你的安全策略拦截则改写桌面 `.cmd` 脚本）、以及 Windows 下内核控制接口路径——以上均以你现场查询 GitHub Releases latest（`https://github.com/clash-verge-rev/clash-verge-rev/releases/latest`）或读取本机实际环境为准，并在每轮汇报中列出「本机/官方实际值」以及「与手册不一致之处」。
>
> 现在请先向我展示可选模块菜单，确认我要部署哪些部分后再开始。

---

## 占位符与密钥文件约定（绝不提交进 Git）

新电脑上需要用到以下占位符，真实值**只保存在你本地或服务器**，不要放进本仓库或发给任何在线聊天：

| 占位符 | 是什么 | 来源 | 存放位置 |
|---|---|---|---|
| `<机场订阅链接>` | 支持 mihomo 内核的 Clash 订阅链接（含 token） | 机场后台 | 人手工粘贴进 Clash Verge 订阅页 |
| `<SERVER_IP>` | 你的美国服务器公网 IPv4 | NodeMach 面板 | 新电脑 `~/myserver-keys/ip` |
| `<UUID>` | Xray 用户 ID | 服务器 `xray uuid` | 新电脑 `~/myserver-keys/uuid` |
| `<PUBLIC_KEY>` | REALITY 公钥（新版 xray 输出标 `Password`） | 服务器 `xray x25519` | 新电脑 `~/myserver-keys/public` |
| `<PRIVATE_KEY>` | REALITY 私钥 | 服务器 `xray x25519` | **只留服务器 `/root/xray-keys/`，绝不拷到电脑** |
| `<SHORT_ID>` | 16 位十六进制随机串 | 服务器 `openssl rand -hex 8` | 新电脑 `~/myserver-keys/shortid` |
| `<TARGET_SITE>` | REALITY 伪装目标站点（美西、TLS 1.3 + H2、非跳转、尽量非 CDN） | 第 2 步 `xray tls ping` 选出 | 新电脑 `~/myserver-keys/target` |
| `<SSH_KEY>` | 新电脑登服务器的 SSH 公钥 | 新电脑 `ssh-keygen` | 粘进服务器 `~/.ssh/authorized_keys` |

Windows / Mac 创建本地密钥目录权限建议：
- Mac：`mkdir -p ~/myserver-keys && chmod 700 ~/myserver-keys`，写入 5 个纯文本文件（无多余换行）后 `chmod 600 ~/myserver-keys/*`。
- Windows（PowerShell）：新建 `$env:USERPROFILE\myserver-keys`，确保只由当前用户读写，切勿放到桌面或已同步网盘目录。

---

## 每步文档固定栏目

每一步文档都按同一套 7 段结构编写，方便人阅读、也方便智能体解析：
**目标 / 准备什么 / 谁做 / 步骤 / 怎么验证 / 出错怎么退回 / 踩过的坑**。

## 参考来源

- 官方文档：Clash Verge Rev（https://www.clashverge.dev/ ）、mihomo（https://wiki.metacubex.one/ ）、Xray（https://github.com/XTLS/Xray-install 、https://github.com/XTLS/REALITY 、https://xtls.github.io/ ）、Anthropic 帮助中心与地区政策（https://www.anthropic.com/supported-countries 、https://support.claude.com/ ）。
- 架构参考：三层分流、专用 Chrome 隔离端口、桌面 App 走 TUN、DNS 优先排障、先网后号——参考杨少《Claude封号后国外静态IP完美稳定方法》（2026-08 群内 PDF）并结合多轮 Mac / Windows 实测改写。
