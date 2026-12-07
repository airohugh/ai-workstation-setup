---
status: draft
date: 2026-12-07
topic: 自用手册——新电脑借自己的美国服务器跑 Claude（只 Hugh 自己用）
---

# 自用手册：新电脑借自己的美国服务器跑 Claude

这份是你自己换新电脑（Windows 或 Mac）时照做的手册，**只你自己用**。
整套全部新开：新 Claude 号、新狗狗订阅、新 NodeMach 服务器、新邮箱；**不沿用现在这边的任何账号、服务器、订阅、中转、域名**。文中的 `<SERVER_IP>`、`<UUID>` 这类占位符，在新机器上由你或智能体现填，填完的文件不要提交到任何仓库。

第一版：Mac 部分来自现有两台 Mac 的实测做法；**Windows 部分没做过，只给官方链接，标「未实测」**。

## 先知道的一条风险（官方原文，12-07 读）

- Anthropic 支持地区政策（https://www.anthropic.com/supported-countries ，生效 2026-11-12）：中国大陆、香港不在列表里，"Any country or region not listed is unsupported."；不支持的情形包括 "Use by persons while physically located in an unsupported region"。**按人在哪里判断，不按出口 IP。**
- 封号说明（https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals ）列了 "Account creation from an unsupported location"；因违约终止的订阅不退款（消费者条款第 12 节）。
- 所以这套做法只能让网络稳定，不能让账号合规；风险在新账号本身。手册里不收：买 KYC 账号、免 KYC、填国外账单地址、伪装时区或系统地区。

## 顺序

| 步 | 文件 | 做完的标志 | 你要准备的 | 主要谁做 |
|---|---|---|---|---|
| 1 | `1-电脑能翻墙.md` | 能打开 google.com、claude.ai 首页 | 新邮箱；狗狗新订阅（付款） | 你买订阅、装软件；智能体检查 |
| 2 | `2-自己的美国服务器.md` | 服务器端五条检查过；「经服务器出去、出口 = 服务器 IP」在第 3 步第 1 条验 | NodeMach 新号与付款（Lite $9.99/月） | 你注册、付款、首次登录；智能体装服务端 |
| 3 | `3-Claude只走固定出口.md` | 连接面板里 claude.ai 的链路是自己服务器 | Google Chrome | 智能体改配置；你看面板 |
| 4 | `4-直连坏了也不换出口.md` | 只留「经狗狗」那条时 Claude 照常、出口不变 | — | 智能体 |
| 5 | `5-注册订阅.md` | 网页、桌面 App、Claude Code 三处能问答 | 新邮箱、付款方式（见该文件，两条付款路都有卡点） | 你本人注册、付款 |
| 6 | `6-长期稳定.md` | 重启电脑不用手动操作就恢复 | 日历提醒 | 智能体设开机自启；你设续费提醒 |

**规矩：上一步「怎么验证」全过，才进下一步。第 5 步（注册）必须在 1–4 步全过之后。**

## 在新机器上第一句对智能体说什么

> 我是这台电脑的主人。请按本目录的手册从第 1 步做起：每一步先读完整份文档；标「人做」的地方停下来叫我；做完跑「怎么验证」里的检查，把结果给我看，不过不进下一步。不要注册任何账号；订阅链接、密码、UUID、私钥、公钥都不要回显，只说「已填」或打印长度。

## 占位符（新机器上现填，填好的版本不进 git）

| 占位符 | 是什么 | 从哪来 |
|---|---|---|
| `<狗狗订阅链接>` | 狗狗的 Clash 订阅地址（带 token，等同密码） | 狗狗后台 |
| `<SERVER_IP>` | 新服务器公网 IPv4 | NodeMach 面板 |
| `<UUID>` | Xray 用户 ID | 服务器上 `xray uuid` |
| `<PRIVATE_KEY>` / `<PUBLIC_KEY>` | REALITY 密钥对（私钥只在服务器上） | 服务器上 `xray x25519` |
| `<SHORT_ID>` | 16 位十六进制 | 服务器上 `openssl rand -hex 8` |
| `<TARGET_SITE>` | REALITY 伪装的目标网站（美国、支持 TLS1.3 和 H2、不跳转） | 第 2 步自选 |
| `<SSH_KEY>` | 新电脑登服务器的密钥 | 新电脑 `ssh-keygen` |

客户端要用的参数（`<SERVER_IP>`、`<UUID>`、`<PUBLIC_KEY>`、`<SHORT_ID>`、`<TARGET_SITE>`）放在新电脑 `~/myserver-keys/`（目录 700，文件各 600），由你在服务器上看着抄过来，对话里不贴内容。**REALITY 私钥只留在服务器 `/root/xray-keys/`，不拷到电脑上。** 这些都不放进本仓库，不发给任何人。

## 每份文档的固定栏目

目标 / 准备什么 / 谁做 / 步骤 / 怎么验证 / 出错怎么退回 / 踩过的坑。

## 来源

- 官方：Clash Verge Rev（https://www.clashverge.dev/ ）、mihomo（https://wiki.metacubex.one/ ）、Xray（https://github.com/XTLS/Xray-install 、https://github.com/XTLS/REALITY 、https://xtls.github.io/ ）、Anthropic 帮助中心、Apple / Google Play 帮助。都是 12-07 读的，各文件里写了具体页面。
- 坑来自现有两台 Mac 和 NodeMach 服务器的实测记录（真实地址、账号不搬）。
- 三层分流、专用 Chrome + 本机专用端口、桌面 App 走 TUN、DNS 是最大坑、最后才注册：参考杨少《Claude封号后国外静态IP完美稳定方法》（2026-08 群内 PDF），改写引用。
