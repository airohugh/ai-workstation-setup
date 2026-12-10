# 可选进阶：手机端方案 B——Tailscale Exit Node 出口节点

> **本模块为可选进阶，可直接跳过；与 [可选-手机-Shadowrocket小火箭.md](可选-手机-Shadowrocket小火箭.md) 二选一（不可同时开启）。**
> - 适合**不想折腾小火箭分流规则**，或**手机直连服务器 TCP 端口被运营商阻断**的场景（Tailscale 走 UDP / DERP 中继，经常能绕开单端口 TCP 封锁）。
> - **核心取舍**：开启 Exit Node 后**手机全机所有流量都走你的美国服务器（全局出站，不分流）**，国内 App 也会绕美国，建议「用 Claude 时打开，不用时在 Tailscale 里把 Exit Node 切回 None」。
> - **覆盖说明**：本分享版手机端 Tailscale Exit Node 从零流程当前标**「未实测」**，欢迎首跑后按 [FAQ-常见卡点与反馈.md](FAQ-常见卡点与反馈.md) 模板反馈。

> **给本地智能体的一句话**：请先完整阅读本文件。服务器端命令需通过用户已配好的 SSH 在美国服务器上执行；Tailscale 账号登录与网页后台批准 Exit Node 必须由用户本人完成，智能体不得触碰用户 Tailscale 账号密码或登录链接授权。

## 目标

把你自己的美国服务器设为 Tailscale Exit Node，让手机装上 Tailscale App 后一键将出口切到这台美国服务器，无需在手机端配置代理协议或分流规则。

做完的标志：手机开启 Exit Node 后访问 `https://api.ipify.org` 显示 `<SERVER_IP>`，`https://claude.ai` 首页可打开，且服务器 `tailscale status` 可看到手机在线。

## 准备什么

- 已完成板块一第 2 步，电脑可通过 SSH 登录你自己的美国服务器。
- 你本人注册的独立 Tailscale 账号。
- 手机已安装 Tailscale App（iOS 需海外 Apple ID，Android 可用 Google Play 或官网安装包）。

## 谁做

| 动作 | 谁 |
|---|---|
| 在美国服务器上开启 IP 转发、安装 Tailscale 并执行 `--advertise-exit-node` | **智能体（或人）** |
| 打开登录链接授权服务器，并在 Tailscale 网页后台批准 Exit Node | **人** |
| 手机安装 Tailscale App、登录同一账号、关闭小火箭后选中 Exit Node | **人** |
| 核对手机出口 IP、`claude.ai` 首页与服务器 `tailscale status` | **人 + 智能体** |

## 步骤

### 1. 服务器端开启 Exit Node（在美国服务器上执行）

1. **开启内核 IP 转发**：
   ```bash
   echo 'net.ipv4.ip_forward = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
   echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
   sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
   ```
2. **安装 Tailscale**（若未安装）：
   ```bash
   curl -fsSL https://tailscale.com/install.sh | sh
   ```
3. **登录并广播为 Exit Node**：
   ```bash
   sudo tailscale up --advertise-exit-node
   ```
   （若服务器此前已登录 Tailscale，直接跑 `sudo tailscale set --advertise-exit-node` 即可。）
   终端会输出一个 `https://login.tailscale.com/...` 登录链接，由**用户本人**在浏览器打开并登录完成授权。

### 2. 在 Tailscale 后台批准 Exit Node（人做）

1. 打开 `https://login.tailscale.com/admin/machines`。
2. 找到你的美国服务器 → 点击右侧 `...` → **Edit route settings**。
3. 勾选 **Use as exit node** 并保存。
4. （可选防过期）在同一菜单点击 **Disable key expiry**，避免 180 天后服务器密钥过期突然断连。

### 3. 手机端连接并启用（人做）

1. 手机打开 **Tailscale** App，登录与服务器**同一个 Tailscale 账号**。
2. **先确认已关闭小火箭（Shadowrocket）等其他 VPN**。
3. 打开 Tailscale 顶部开关 → 点击 **Exit Node** → 选择你的美国服务器。

## 怎么验证（每项只报：过 / 没过 / 没测）

1. **出口 IP 验证**：手机开启 Exit Node 后（建议关 Wi-Fi 用蜂窝流量），在手机浏览器打开 `https://api.ipify.org`，输出必须严格等于 `<SERVER_IP>`。
2. **Claude 首页验证**：手机浏览器打开 `https://claude.ai` 首页（不登录），确认能正常加载。
3. **服务器在线核对**：在服务器执行 `tailscale status`，能看到手机设备在线（`direct` 直连或 `relay` DERP 中继均可，走中继时速度偏慢属正常现象）。

## 出错怎么退回

- **手机端**：在 Tailscale App 里把 **Exit Node** 选回 `None`（或关闭 Tailscale 开关），立即恢复手机原网络。
- **服务器端**：如需关闭 Exit Node 功能，执行 `sudo tailscale set --advertise-exit-node=false`。

## 踩过的坑

- **服务器切忌在装完 Tailscale 后直接 `systemctl restart nftables`**：第 2 步写入的 `nftables.conf` 首行带有 `flush ruleset`，重启 `nftables` 会瞬间清空 Tailscale 的 NAT/转发链导致手机连上却打不开任何网页。若不慎执行，立即补跑 `sudo systemctl restart tailscaled` 即可恢复。
- **与小火箭互斥**：系统同一时间只能跑一个 VPN，开启 Tailscale 前先关小火箭。
- **全局不分流**：Exit Node 开启期间手机所有国内流量也会绕美国服务器，日常不用 Claude 时记得切回 `None`。
