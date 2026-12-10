# 常见卡点排查与反馈渠道（FAQ）

按照板块一（第 1–4 步）、可选模块与板块二执行时最常碰到的 12 个卡点集中列在这里。如果遇到本页没覆盖的问题，欢迎按文末模板提 GitHub Issue 反馈。

---

## 一、12 个高频卡点自查

### 1. 我打开查 IP 的网站，显示的是机场香港/日本 IP，是不是分流失败了？
**不是。** 规则分流模式下，查 IP 网站本身走的是机场规则（普通海外流量），而 `claude.ai` 走的是最顶部的 `🔒Claude` 规则。
- **正确验法**：只看两条——① 用第 3 步专用 Chrome 对应的本地端口 `7898` 跑命令行查 `api.ipify.org`（因为 `7898` 直通 `🔒Claude`）；② 看 Clash Verge「连接」面板里 `claude.ai` 的链路（chains）是不是 `MY-SERVER`。

### 2. 在终端里 `curl https://claude.ai` 返回 `HTTP 403`，是不是服务器 IP 被拉黑了？
**大概率不是。** 实测即使身处美国本土或正常机器上，直接用命令行 `curl` 访问 `claude.ai` 也会触发 Cloudflare 的人机拦截（响应头可见 `cf-mitigated: challenge`），返回 `403`。
- **正确验法**：必须使用真实的图形化浏览器（第 3 步专用 Chrome）去加载首页，看是否正常出现登录界面，不要用命令行直接 curl `claude.ai` 判断 IP 好坏。

### 3. 导入机场订阅后只有 4 个指向 `1.1.1.1` 的节点，或者日志报 `403 Forbidden`？
- **只有 4 个 `1.1.1.1` 假节点**：说明你的机场按 User-Agent 识别客户端，没有把 Clash Verge 认成 `mihomo` 内核。在订阅页核对或更换支持 mihomo 内核的机场订阅。
- **日志（`logs\latest.log`）报 `403 Forbidden`**：说明该订阅链接已经过期、欠费或被机场拉黑重置。不要继续往后做，更换或续费有效订阅后再重跑第 1 步。

### 4. 我已经按要求改了 `Script.js` 并保存，为什么「规则」页里看不到 `🔒Claude`？
两个最常见原因：
1. **忘了重新激活订阅**：修改扩展脚本后，必须在 Clash Verge「订阅」页重新点一下当前订阅（或重启内核），它才会重新合并生成运行配置。
2. **被配置级脚本或语法错误中断**：如果 `Script.js` 存在语法报错（如中文字符被破坏），生成会静默失败——有 Node 时跑 `node --check Script.js`，无 Node 时查看 `logs\latest.log` 报错信息。

### 5. Windows 上智能体改完 `Script.js` 后 Mihomo 报语法错误 / 中文乱码？
**PowerShell 5.1 编码陷阱（12-08 实测）**：Windows 自带的 PowerShell 5.1 默认按系统本地编码（简体中文系统为 GBK）读写文件，会把模板里的 `🔒Claude`、`MY-SERVER-经狗狗` 读乱甚至吃掉引号。
- **解法**：优先使用 Node.js 或 Python 显式指定 UTF-8 无 BOM 读写并跑 `node --check`；如果空白 Win11 上既无 Node 也无 Python，必须改用 PowerShell `.NET` API：`[System.IO.File]::WriteAllText($path, $content, [System.Text.UTF8Encoding]::new($false))`。

### 6. 服务端 Xray 安装成功、配置语法也 OK，为什么客户端连不上且服务端日志报 `REALITY ... authentication failed`？
**检查 Xray 版本是不是误装了新版！** mihomo 官方明确说明不保证兼容 Xray `v26.7.11+`；实测安装 `v26.10.31` 就会报这个认证错误。
- **解法**：回第 2 步 2.3 节用 `--version v26.3.27` 重装，并确认 `sysctl net.mptcp.enabled` 为 `0`。另外核对电脑端 `public-key`、`short-id`、`servername` 是否和服务器完全一致（不要误把 `xray x25519` 输出的 `Hash32` 当公钥）。

### 7. 刚重启内核或切完配置，节点全显示超时或连不上，但过一两分钟又好了？
**热重载空窗期**：Clash Verge 每次重新激活配置后，大约 1 分钟内所有节点的健康检查记录是空的，此时直接测或点连接可能表现得像节点全挂。等 1 分钟再手动点一下测速即可。

### 8. 明明买了千兆带宽、测速软件能跑 100+ Mbps，为什么走自己服务器单文件下载只有约 8 MB/s？
**正常的 TCP 单连接物理上限**。中美跨洋线路往返延迟约 170–200 ms 时，单个 TCP 连接受窗口大小限制通常就跑在 60–80 Mbps（即每秒 7–10 MB）；Speedtest 等测速软件是同时开 4–8 条并发连接，所以能跑到 ~300 Mbps。只要多连接正常、网页和 Claude 对话响应流畅，不需要折腾调参。

### 9. 开了 TUN 之后国内网站变慢、微信传图转圈？
两步定位：
1. **第一嫌疑是 IPv6 没关**：去「设置」页检查 IPv6 开关，确保已关（重装或重置配置常会复位）。
2. **第二嫌疑是国内域名走错了 DNS**：只在第 3 步扩展脚本里安全地给 `config.dns["nameserver-policy"]` 补上 `geosite:cn` 指向国内 DNS，**绝不能整段重写 `config.dns`**，否则会把机场节点域名解析搞坏。

### 10. 原本好好的环境某天突然全断，先查什么？
**第一步永远先看「有没有到期」**（详见第 4 步 `4-长期稳定.md`）——登 NodeMach 面板和机场后台看服务器与订阅状态。历史上出现过断网 9 个多小时排查半天、结果只是忘了续费的真实案例（NodeMach 默认不开自动续费，到期 3 天会销毁机器）。

### 11. 手机端小火箭（Shadowrocket）与 Tailscale 能同时开吗？
**不能。** iOS / Android 同一时间只能激活一个系统主 VPN 通道，两者互斥。日常能直连时用 [可选-手机-Shadowrocket小火箭.md](可选-手机-Shadowrocket小火箭.md) 分流，遇到端口阻断或不想配规则时切到 [可选-手机-Tailscale出口节点.md](可选-手机-Tailscale出口节点.md)，二选一即可。

### 12. 服务器开了 Tailscale Exit Node，但手机连上后打不开网页？
按顺序检查 3 处：① Tailscale 管理后台是否已勾选 **Use as exit node**；② 服务器是否已开启 `net.ipv4.ip_forward = 1`；③ 服务器是否重启过 `nftables`（`flush ruleset` 会清空 Tailscale 转发规则，执行 `sudo systemctl restart tailscaled` 即可恢复）。

---

## 二、欢迎反馈卡点（GitHub Issue 模板）

因为本执行版仍在持续补齐 Windows 空白新机安装、普通账户开 TUN、Windows 重启恢复以及板块二真机实测，如果你在照做时卡住了，欢迎在本仓库提 Issue 反馈！

提 Issue 前**先做一次脱敏检查**：
- **绝对不要贴出**：你的服务器公网 IP、UUID、REALITY 公钥或私钥、short-id、完整机场订阅链接、NodeMach 密码、你的个人邮箱。

复制下面模板提交即可：

```markdown
### 1. 我卡在哪个板块 / 第几步
- 板块一第 X 步 / 可选-香港链式备用 / 板块二（例如：板块一第 3 步 3.2 开 TUN）

### 2. 电脑环境与使用的智能体
- 操作系统及版本：（例如：Windows 11 23H2 / macOS 15.1）
- 使用的本地智能体：（例如：WorkBuddy / Codex / 千问办公 / 手工执行）
- Clash Verge Rev 版本号：（例如：v2.x.x）

### 3. 我看到的具体现象 / 报错原文
- （粘贴关键报错文字，已确认不包含任何 IP、密钥和订阅链接）

### 4. 我尝试过的排查与结果
- （例如：已重新激活订阅、已检查规则页置顶，依然出现 xxx）
```
