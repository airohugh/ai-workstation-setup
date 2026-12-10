# 可选进阶：手机端方案 A——Shadowrocket（小火箭）分流配置

> **本模块为可选进阶，可直接跳过；与 [可选-手机-Tailscale出口节点.md](可选-手机-Tailscale出口节点.md) 二选一（不可同时开启）。**
> - 适合想在手机上**按域名分流**（仅 Claude 走自己美国服务器，国内 App 直连）的用户。
> - **硬前提**：手机蜂窝流量 / Wi-Fi 能**直连**你的美国服务器公网 IP 与端口。若运营商阻断导致直连超时，请直接改用 [可选-手机-Tailscale出口节点.md](可选-手机-Tailscale出口节点.md)。
> - **覆盖说明**：本分享版手机端小火箭从零流程当前标**「未实测」**，欢迎首跑后按 [FAQ-常见卡点与反馈.md](FAQ-常见卡点与反馈.md) 模板反馈。

> **给本地智能体的一句话**：请先完整阅读本文件。如需在 Mac/电脑端生成一次性 `vless://` 扫码二维码以防手抄出错，必须用本地脚本从 `~/myserver-keys/` 读取生成，**绝不在对话或命令输出中打印 `vless://` 原文或任何密钥字段**；用户确认扫码完成后，**立刻删除临时二维码图片并确认零残留**。

## 目标

在手机上通过 Shadowrocket（小火箭）导入自己的美国服务器 VLESS+REALITY 节点，并将 Claude 相关域名置顶分流到该节点，不影响手机日常国内 App 直连。

做完的标志：关闭 Wi-Fi 仅用蜂窝流量（且 Tailscale 已关闭）时，小火箭连接 `MY-SERVER` 延迟正常，打开 `https://claude.ai` 首页可加载，且代理日志显示 `claude.ai` / `anthropic.com` 命中置顶规则走 `MY-SERVER`。

## 准备什么

- 已完成板块一第 2 步，电脑 `~/myserver-keys/`（或 Windows `%USERPROFILE%\myserver-keys\`）下已有 `ip`、`uuid`、`public`、`shortid`、`target` 5 个文件。
- 手机已安装 Shadowrocket（iOS 需自备海外 Apple ID）。

## 谁做

| 动作 | 谁 |
|---|---|
| （可选）在电脑用本地脚本从 `~/myserver-keys/` 生成临时扫码二维码图片，扫完立即删除 | **智能体** |
| 在手机 Shadowrocket 扫码或手工录入 `MY-SERVER` 节点、添加置顶分流规则 | **人** |
| 关 Wi-Fi 与 Tailscale 实测连通性、核对代理日志出口 | **人** |

## 步骤

### 1. 导入 VLESS + REALITY 节点

**方式一：电脑本地生成临时二维码扫码（推荐，免手抄）**
1. 标准 VLESS + REALITY 分享 URI 模板（参数名固定，切勿把 `pbk` / `sid` / `fp` 改名或漏掉 `encryption=none`）：
   ```text
   vless://<UUID>@<SERVER_IP>:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=<TARGET_SITE>&fp=chrome&pbk=<PUBLIC_KEY>&sid=<SHORT_ID>&type=tcp#MY-SERVER
   ```
   （如果你的服务器不是 `443` 端口，把 `:443` 换成实际端口；或在 `~/myserver-keys/port` 写端口号。）
2. 智能体在本地运行下面脚本（仅从 `~/myserver-keys/` 读文件、**绝不打印 URI 或密钥原文**，只输出各字段长度与写入路径；如本机未装 `qrcode`/`pillow` 且不想安装，直接用下方方式二手填）：
   ```python
   import os, pathlib, urllib.parse
   import qrcode

   k = pathlib.Path.home() / "myserver-keys"
   read = lambda name: (k / name).read_text(encoding="utf-8").strip()
   ip, uid, pbk, sid, sni = read("ip"), read("uuid"), read("public"), read("shortid"), read("target")
   port = read("port") if (k / "port").exists() else "443"

   query = urllib.parse.urlencode({
       "encryption": "none",
       "flow": "xtls-rprx-vision",
       "security": "reality",
       "sni": sni,
       "fp": "chrome",
       "pbk": pbk,
       "sid": sid,
       "type": "tcp",
   })
   uri = f"vless://{uid}@{ip}:{port}?{query}#MY-SERVER"
   out = pathlib.Path("/tmp/myserver-qr.png")
   qrcode.make(uri).save(out)
   try:
       os.chmod(out, 0o600)
   except OSError:
       pass
   print(f"QR_WRITTEN={out} lengths: ip={len(ip)} uuid={len(uid)} pbk={len(pbk)} sid={len(sid)} sni={len(sni)}")
   ```
   （Windows 可将 `out` 改为 `pathlib.Path.home() / "myserver-keys" / "tmp-myserver-qr.png"`，避免写入共享临时目录。）
3. 用户在电脑打开该图片，用手机 **Shadowrocket** 右上角扫一扫导入节点，确认备注为 `MY-SERVER`，并点开节点右侧 `i` 核对 **流控（`xtls-rprx-vision`）、TLS、SNI、指纹（`chrome`）、Reality 公钥与 ShortId** 均已自动填入。
4. 用户回复「已扫完」后，智能体立刻删除临时图片（Mac：`rm -f /tmp/myserver-qr.png`；Windows：删除 `tmp-myserver-qr.png`）并核验文件已不存在。

**方式二：手机端手工添加节点**
在 Shadowrocket 点击右上角 `+` → 类型选 **VLESS**，对照 `~/myserver-keys/` 填入：
- **地址**：`<SERVER_IP>`
- **端口**：`443`（或你的实际端口）
- **UUID**：`<UUID>`
- **流控（Flow）**：`xtls-rprx-vision`
- **传输方式**：`tcp`
- **TLS**：开启
- **SNI / Peer**：`<TARGET_SITE>`
- **uTLS / 指纹**：`chrome`
- **Reality 公钥（PublicKey）**：`<PUBLIC_KEY>`
- **Reality ShortId**：`<SHORT_ID>`
- **备注**：`MY-SERVER`

### 2. 配置 Claude 固定出口分流规则

在 Shadowrocket 底部切到 **配置（Config）** → 点击当前使用的 `.conf` 配置文件 → **编辑配置**（或「规则 → 添加规则」），将以下 5 条规则放到 `[Rule]` 段落的**最顶部**（排在任何机场自带的 AI/Proxy 规则之前）：

```ini
IP-CIDR,<SERVER_IP>/32,DIRECT,no-resolve
DOMAIN-SUFFIX,anthropic.com,MY-SERVER
DOMAIN-SUFFIX,claude.ai,MY-SERVER
DOMAIN-SUFFIX,claude.com,MY-SERVER
DOMAIN-SUFFIX,claudeusercontent.com,MY-SERVER
```

> 说明：
> - 底部 **全局路由** 必须选 **配置（Config）**，不要选「代理（Proxy）」全局模式。
> - 如果只让 Claude 走 `MY-SERVER`、其他全部直连，将 `[Rule]` 末尾兜底保留为 `FINAL,DIRECT` 即可。

## 怎么验证（每项只报：过 / 没过 / 没测）

1. **确认 Tailscale 已关闭**（两者互斥），手机**关闭 Wi-Fi 仅用蜂窝流量**（Wi-Fi 下也可另测一次）。
2. 在小火箭首页点 **连通性测试**，确认 `MY-SERVER` 有延迟数值（若一直 Timeout，说明当前网络无法直连该服务器 IP/端口，改用 [可选-手机-Tailscale出口节点.md](可选-手机-Tailscale出口节点.md)）。
3. 开启小火箭连接（全局路由为「配置」），用手机浏览器打开 `https://claude.ai` 首页（不登录），确认页面能加载。
4. 在小火箭 **数据 → 代理日志 / 连接** 搜索 `claude` 或 `anthropic`，确认命中 `DOMAIN-SUFFIX` 规则且出口为 `MY-SERVER`。
5. 打开一个国内网站或 App，确认仍走 `DIRECT`。

## 出错怎么退回

- 在小火箭关闭总开关，或删除上面新增的 5 条 `[Rule]` 规则与 `MY-SERVER` 节点即可恢复原状。

## 踩过的坑

- **部分机场屏蔽 Shadowrocket UA**：小火箭虽然支持节点「经由（Relay / Chain）」链式代理，但很多机场会识别 Shadowrocket User-Agent 只下发假节点或不给香港专线前置。如果直连不通且手头机场不支持小火箭前置，直接转用 [可选-手机-Tailscale出口节点.md](可选-手机-Tailscale出口节点.md) 更省事。
- **与 Tailscale 互斥**：iOS / Android 同一时间只能激活一个系统 VPN，开启小火箭前务必先关闭 Tailscale。
