---
status: draft
date: 2026-12-08
edition: shareable-execution-v1
---

# 在电脑上稳定使用 Claude 的网络环境搭建指南（执行版）

> **第一版，欢迎反馈卡点。** 这是面向他人电脑实操的公开执行版第一版，每一步怎么设、怎么验都拆开了，卡在哪一步欢迎按 [FAQ-常见卡点与反馈.md](FAQ-常见卡点与反馈.md) 末尾的模板提 Issue（**不要贴任何真实 IP、密钥、UUID 或订阅链接**）。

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
| macOS（Apple Silicon / Intel）客户端、三层分流、专用 Chrome、TUN、链式备用 | **已长期实测**（来自日常生产环境验证） |
| 服务器端 Xray `v26.3.27` + VLESS + REALITY + `nftables` + `net.mptcp.enabled=0` | **已实测可用**（全新空白服务器照本手册从零首跑待首例验证，标「未实测」） |
| Windows 11：`curl.exe`、Mihomo 配置语法与本地端口、Chrome 独立配置目录、原生 VLESS+REALITY 出网、TUN 双目标分流 | **已实测**（2026-12-07 真机隔离内核验证） |
| Windows 11 + 非 Claude 智能体（WorkBuddy）照手册跑第 3 步：现场查最新版下载、假密钥安全替换写 `Script.js`、PowerShell 5.1 UTF-8 避坑、内置 Administrator 开 TUN、桌面 `.cmd` 专用 Chrome、计划任务开机自启 | **已实测**（2026-12-08 西安 Win11 真机验证） |
| Windows 空白新机从零安装、普通（非管理员）账户开 TUN、Windows 真实香港节点备用链、Windows 内核控制接口读取、重启后自动恢复、第 5 步手机 App 内购付款 | **未实测**（文中均已标出，欢迎首跑后按 FAQ 模板反馈） |

---

## 学习与执行路径

1. **新手先读（3 分钟）**：[0-新手概念速查.md](0-新手概念速查.md)——先搞懂「为什么固定出口」「三层分流」「专用浏览器 vs TUN」「扩展脚本为什么改完要重新激活」。
2. **按顺序执行第 1 → 6 步**：每一步都是一个独立文件，**上一步「怎么验证」全部通过，才进下一步**。第 5 步（注册订阅）必须在第 1–4 步全部验完之后才做。
3. **卡住先查**：[FAQ-常见卡点与反馈.md](FAQ-常见卡点与反馈.md)。

| 步 | 文件 | 目标 | 做完的标志 | 你要准备的 | 主要谁做 |
|---|---|---|---|---|---|
| 0 | [0-新手概念速查.md](0-新手概念速查.md) | 理解架构、红线与上路自检 | 确认 5 项前置就绪 | — | 人 |
| 1 | [1-电脑能翻墙.md](1-电脑能翻墙.md) | 装 Clash Verge Rev 并导入支持 mihomo 的机场订阅 | 能打开 google.com 与 claude.ai 首页（仅打开、不注册） | 独立新邮箱；支持 mihomo 的机场订阅 | 你买订阅、装软件；智能体核对与验证 |
| 2 | [2-自己的美国服务器.md](2-自己的美国服务器.md) | 购入独立美国服务器，部署 Xray（VLESS + REALITY） | 服务器端五项检查过（出口 IP 在第 3 步验） | NodeMach 账户与付款（CN2 GIA Lite $9.99/月） | 你注册付款、首次登录粘公钥；智能体部署 |
| 3 | [3-Claude只走固定出口.md](3-Claude只走固定出口.md) | 三层分流：Claude 钉死在自己服务器，不通就断 | 连接面板里 claude.ai 链路全为 `MY-SERVER` | Google Chrome | 智能体写脚本与建启动器；你重新激活、开 TUN 看面板 |
| 4 | [4-直连坏了也不换出口.md](4-直连坏了也不换出口.md) | 加上「经机场香港节点 → 自己服务器」链式备用 | 仅留备用链时 Claude 照常可用且出口仍为 `<SERVER_IP>` | 订阅里有可用香港节点 | 智能体切换与对比验证；你盯面板或测速 |
| 5 | [5-注册订阅.md](5-注册订阅.md) | 网络全部验完后注册 Claude、完成订阅、三处可用 | 网页、桌面 App、Claude Code 三处正常问答且全走固定出口 | 独立新邮箱、支持地区手机号、自有海外 Apple ID 或海外 Google 账号 | **全程由你注册付款**；智能体装前检查与最后验出口 |
| 6 | [6-长期稳定.md](6-长期稳定.md) | 开机自启自动恢复 + 到期提醒 + 断网排查序 | 重启后自动恢复、日历设好到期前 7 天与 1 天提醒 | 日历工具 | 智能体设自启与查服务；你设提醒并重启验收 |

---

## 给电脑本地智能体的开场提示词（可直接复制）

本仓库不仅给人看，更是写给你电脑上的本地智能体（WorkBuddy、Codex、千问办公、Antigravity、Hermes 等）直接执行的。把本仓库下载或克隆到你电脑上后，新建对话，把下面整段话发给你的智能体：

> 我是这台电脑的主人。请按当前目录里的手册从第 1 步开始执行，严格遵守以下规则：
>
> **【必须写死的规则】**
> 1. **回合协议**：每一步先读完该步整份文档再动手。遇到标为「人做」的动作，立刻停下，用大白话写清楚要我打开什么窗口、点哪里或填什么，然后结束这一轮等我回复，绝对不要替我注册账号或付款。
> 2. **凭据不回显**：本地密钥存放在 `~/myserver-keys/` 目录（由我手工从服务器抄入）。你修改脚本或配置时，必须用 Node.js 或 Python 脚本从 `~/myserver-keys/` 读文件替换占位符，严禁在对话、日志或命令回显中打印服务器 IP、UUID、REALITY 公钥/私钥、short-id 或机场订阅链接原文——对话里只汇报「已写入 + 字符长度」。
> 3. **架构红线**：`🔒Claude` 策略组里只能放我自己的服务器节点（第 4 步可加经前置的同一台服务器），绝不能放普通机场节点；Claude 规则必须排在最前面；域名匹配只用 `DOMAIN-SUFFIX` 不用 `DOMAIN-KEYWORD`；每次改完扩展脚本后必须提醒我重新激活订阅让内核重新生成配置。
> 4. **编码安全（Windows）**：Windows PowerShell 5.1 默认用系统本地编码（GBK）读写文件，会破坏脚本里的中文组名（如 `🔒Claude`、`MY-SERVER-经狗狗`）和 Emoji。所有读写含中文配置文件的操作，一律用 Node.js 或 Python 显式指定 UTF-8 编码，写完用 `node --check` 校验语法。
> 5. **验证结论规范**：每步末尾「怎么验证」的每一项，汇报结论只能写三种之一：**过** / **没过** / **没测（写清原因，例如订阅 403、未重启等）**。不要拿「查 IP 网站显示的 IP」来判断 Claude 的出口，必须以 Clash Verge 连接面板（或 Mac 内核 `/connections` 接口）的 chains 为准。
>
> **【按本机现场灵活处理的项（不要死搬文档字面）】**
> - Clash Verge Rev 的最新版本号、GitHub 下载安装包具体文件名、界面菜单的准确中文/英文名称、设置页显示的本机混合端口实际值、专用 Chrome 快捷方式格式（若 `.lnk` 被你的安全策略拦截则改写桌面 `.cmd` 脚本）、以及 Windows 下内核控制接口路径——以上均以你现场查询 GitHub Releases latest（`https://github.com/clash-verge-rev/clash-verge-rev/releases/latest`）或读取本机实际环境为准，并在每轮汇报中列出「本机/官方实际值」以及「与手册不一致之处」。
>
> 现在请先读 `0-新手概念速查.md`（若我要求跳过可略）和 `1-电脑能翻墙.md`，告诉我当前环境检查结果和需要我做什么。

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
