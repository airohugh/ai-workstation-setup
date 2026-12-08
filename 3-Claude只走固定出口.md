# 第 3 步：三层分流——Claude 只走固定出口

> **给本地智能体的一句话**：请先完整阅读本文件。从 `~/myserver-keys/` 读取 5 项参数时，优先用 Node.js 或 Python 脚本按 UTF-8 无 BOM 编码替换写入全局扩展脚本并用 `node --check` 校验语法；若全新空白 Windows 电脑未安装 Node.js 和 Python，**必须改用 PowerShell `.NET` API 显式指定 UTF-8 无 BOM 读写**（严禁直接用默认编码的 `Get-Content`/`Set-Content` 破坏 `🔒Claude` 和 `MY-SERVER-经狗狗`）。对话里只打印文件写入结果和字段长度，绝不回显参数原文。写完脚本后停下，提示我「重新激活订阅、关 IPv6、关系统代理、开虚拟网卡（TUN）模式」，再继续验证。

## 目标

只用一个 Clash Verge，同时管好三层流量，互不打架：

| 流量类型 | 走哪条路 |
|---|---|
| 国内常规流量 | 直连（沿用订阅原有规则） |
| 普通海外流量（Google、GitHub 等） | 第 1 步钉选的机场快节点 |
| Claude 全家桶（网页、桌面 App、Claude Code） | 专用策略组 `🔒Claude`，**里面只放自己的美国服务器，不通就断，绝不飘移** |

两个专属入口、同一个出口：
- 网页版：用**独立配置目录的专用 Chrome**，走本机专用监听端口 `127.0.0.1:7898`（若 `7898` 被占用可改用空闲端口并在汇报中注明）；
- 桌面 App & Claude Code CLI：交给 **TUN（虚拟网卡）**，靠最顶部的规则进 `🔒Claude`。

做完的标志：Clash Verge「连接」面板里所有 `claude.ai` / `anthropic` 相关连接的链路（chains）全部是 `MY-SERVER`（**不拿普通查 IP 网站当判据**）。

## 准备什么

- 第 1、2 步「怎么验证」全部通过。
- 新电脑 `~/myserver-keys/`（或 Windows `%USERPROFILE%\myserver-keys\`）里已由你手工放入 5 个纯文本文件：`ip`、`uuid`、`public`、`shortid`、`target`。
- 电脑已安装 Google Chrome（日常浏览器照常使用，专用 Chrome 只用来开 Claude）。

## 谁做

| 动作 | 谁 |
|---|---|
| 读取 `~/myserver-keys/` 按 UTF-8 无 BOM 生成全局扩展脚本 `Script.js` 并做语法检查 | **智能体** |
| 在 Clash Verge 里点击重新激活当前订阅，查看「规则」页确认规则已置顶生效 | **人** |
| 「设置」页切换为「规则（Rule）」模式、关系统代理、核对关闭 IPv6、打开「虚拟网卡模式 / TUN」 | **人**（Windows 普通账户可能需要装服务或管理员权限） |
| 创建专用 Chrome 启动命令（Mac `.command` / Windows `.cmd` 或快捷方式） | **智能体** |
| 在专用 Chrome 打开 `claude.ai` 首页（不登录），人 + 智能体核对连接链路与 `7898` 出口 | **人 + 智能体** |

## 步骤

### 3.1 写入全局扩展脚本（注意编码、无依赖兜底与文件位置）

Clash Verge 的自定义分流必须写在**全局扩展脚本**里（官方说明：`https://www.clashverge.dev/guide/script.html` ）。它在每次订阅更新合并之后执行，不会被机场每日更新冲掉。**不要直接改生成出来的 `clash-verge.yaml`**。

不同系统的全局扩展脚本默认路径参考（以本机实际目录为准）：
- **Mac**：`~/Library/Application Support/io.github.clash-verge-rev.clash-verge-rev/profiles/Script.js`
- **Windows（12-08 实测）**：`%APPDATA%\io.github.clash-verge-rev.clash-verge-rev\profiles\Script.js`

> **全局脚本 vs 配置级脚本（12-08 实测提示）**：Clash Verge 里如果在「订阅」页新建了本地配置，可能会自带一份配置级脚本；全局扩展脚本与配置级脚本的叠加优先级在部分场景尚未完全确认（标「未确认」）。推荐只把本脚本写进全局扩展脚本；如果本机启用了配置级脚本且规则未生效，可检查该配置自带的脚本是否覆盖了规则。

**怎么安全写入（按本机环境二选一）**：
- **首选（有 Node.js 或 Python）**：智能体写简短脚本以 **UTF-8 无 BOM** 读取 `~/myserver-keys/` 替换 `<...>` 后写入 `Script.js`，并运行 `node --check Script.js` 校验语法；对话里只报字段长度。
- **纯白板 Win11 兜底（既无 Node.js 也无 Python）**：使用 PowerShell 的 `.NET` API 显式指定 UTF-8 无 BOM 读写（读：`[System.IO.File]::ReadAllText($file, [System.Text.Encoding]::UTF8).Trim()`；写：`[System.IO.File]::WriteAllText($outPath, $content, [System.Text.UTF8Encoding]::new($false))`），**绝不可用 PowerShell 5.1 默认编码的 `Get-Content`/`Set-Content`/`Out-File`**。语法检验可在用户重新激活订阅后查看 `logs\latest.log` 是否无 JS 报错、且「规则」页成功出现置顶规则来确认。

脚本模板如下：

```js
// ===== 由本地脚本从 myserver-keys 读取替换 =====
const MY = {
  name: "MY-SERVER", type: "vless", server: "<SERVER_IP>", port: 443,
  uuid: "<UUID>", network: "tcp", tls: true, udp: true,
  flow: "xtls-rprx-vision", servername: "<TARGET_SITE>", "client-fingerprint": "chrome",
  "reality-opts": { "public-key": "<PUBLIC_KEY>", "short-id": "<SHORT_ID>" },
};
const USE_CHAIN_BACKUP = false;   // 默认 false（跳过香港备用）；如需开启「可选-香港链式备用.md」再改为 true
// ================================================

const CLAUDE = "🔒Claude";
const FRONT = "🐶前置";
const VIA = Object.assign({}, MY, { name: "MY-SERVER-经狗狗", "dialer-proxy": FRONT });

const CLAUDE_RULES = [
  "IP-CIDR," + MY.server + "/32,DIRECT,no-resolve",   // 本机直连 SSH 到服务器时不绕代理
  "DOMAIN-SUFFIX,anthropic.com," + CLAUDE,
  "DOMAIN-SUFFIX,claude.ai," + CLAUDE,
  "DOMAIN-SUFFIX,claude.com," + CLAUDE,
  "DOMAIN-SUFFIX,claudeusercontent.com," + CLAUDE,
  "PROCESS-NAME,Claude," + CLAUDE,                    // Mac 桌面 App（以实际连接面板进程名为准）
  "PROCESS-NAME,Claude Helper," + CLAUDE,             // Mac 桌面 App 子进程
  "PROCESS-NAME,Claude Helper (Renderer)," + CLAUDE,
  "PROCESS-NAME,claude," + CLAUDE,                    // Claude Code CLI（以实际连接面板进程名为准）
  "PROCESS-NAME,claude.exe," + CLAUDE,                // Windows 桌面 App / CLI
];

function upsert(list, item) {
  return (list || []).filter((x) => x.name !== item.name).concat([item]);
}

function main(config, profileName) {
  config.proxies = upsert(config.proxies, MY);
  const groups = config["proxy-groups"] || [];

  if (USE_CHAIN_BACKUP) {
    // 前置节点：筛选订阅里名字带「香港 / HK」的节点手工钉选；若没有则列出全部
    const dog = (config.proxies || []).filter((p) => p.name !== MY.name && p.name !== VIA.name);
    let front = dog.filter((p) => /香港|HK/i.test(p.name)).map((p) => p.name);
    if (front.length === 0) front = dog.map((p) => p.name);
    config.proxies = upsert(config.proxies, VIA);
    config["proxy-groups"] = upsert(upsert(groups, { name: FRONT, type: "select", proxies: front }), {
      name: CLAUDE, type: "fallback", proxies: [MY.name, VIA.name],
      url: "https://www.gstatic.com/generate_204", interval: 300,
    });
  } else {
    config["proxy-groups"] = upsert(groups, { name: CLAUDE, type: "select", proxies: [MY.name] });
  }

  // 专用 Chrome 的本地专属入口：只听本机，不看规则直接进 🔒Claude
  // 注意：7898 是专用于 Claude Chrome 的端口，不要与设置页的混合端口混淆
  config.listeners = upsert(config.listeners, {
    name: "claude-chrome", type: "mixed", listen: "127.0.0.1", port: 7898, udp: true, proxy: CLAUDE,
  });

  // Claude 规则置顶，排在订阅自带 AI 规则之前
  config.rules = CLAUDE_RULES.concat((config.rules || []).filter((r) => CLAUDE_RULES.indexOf(r) === -1));
  return config;
}
```

**写完保存后（关键动作，人做）**：回到 Clash Verge「订阅」页，**重新点一下当前激活的订阅（或点击重启内核）**，让脚本真正执行并生成新配置！

> 原理依据：mihomo `listeners` `proxy` 字段原文 `"Uses an outbound proxy or proxy group directly. When empty, rules is used by default."`（https://wiki.metacubex.one/en/config/inbound/listeners/ ）；规则匹配顺序 `"matched in order from top to bottom"`（https://wiki.metacubex.one/en/config/rules/ ）。

### 3.2 设置页切换：规则模式、开 TUN、关系统代理

1. **代理模式必须为「规则（Rule）」**，绝不是「全局（Global）」：如果误开全局模式，走 TUN 的桌面 App 和命令行会跟着走第 1 步机场节点，而 `7898` 专用 Chrome 却依然正常，极易产生错觉。模式、混合端口、TUN 开关均由「设置」页最高优先级接管，**写进 `Script.js` 会失效**。
2. **打开「虚拟网卡模式（TUN）」，关闭「系统代理」**：两者同时开容易打架。
   - **Windows（12-08 实测更新）**：内置 `Administrator` 账户下直接点击开启「虚拟网卡模式」即可生效，不会弹出额外确认框；若为普通用户权限账户（**普通账户未实测**），按官方 FAQ 需安装「服务模式」或「以管理员身份运行 Clash Verge」，并在系统防火墙放行内核 `verge-mihomo.exe`（注：部分杀毒软件如 360/金山毒霸会拦截服务模式安装）。
   - **Mac**：通常启用服务模式（按界面提示授权一次即可）。
3. **复查 IPv6**：开启 TUN 后再次确认设置页里的 IPv6 开关仍处于关闭状态。

### 3.3 创建专用 Chrome 启动方式

通过 `--user-data-dir` 与 `--proxy-server` 参数，把 Claude 浏览器数据与代理入口完全隔离（Chromium 官方参数文档：`https://www.chromium.org/developers/how-tos/run-chromium-with-flags/` ）：

- **Mac**：智能体把下面命令写入 `~/ClaudeChrome.command` 并 `chmod +x ~/ClaudeChrome.command`（以后双击即开）：
  ```bash
  #!/bin/bash
  open -na "Google Chrome" --args --user-data-dir="$HOME/ClaudeChrome" --proxy-server="http://127.0.0.1:7898"
  ```
- **Windows（12-08 实测更新）**：
  - 部分本地智能体（如 WorkBuddy）自身安全策略会拦截 `WScript.Shell` COM 对象导致无法自动建 `.lnk` 桌面快捷方式。如果遇到拦截，**直接让智能体在桌面生成一个批处理脚本 `Claude-Chrome.cmd`**（双击即用，无需 COM）：
    ```bat
    @echo off
    start "" chrome.exe --user-data-dir="%LOCALAPPDATA%\ClaudeChrome" --proxy-server="http://127.0.0.1:7898"
    ```
  - 如果 `chrome.exe` 不在系统 PATH 中，先从注册表 `HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\App Paths\chrome.exe` 读取完整路径写进 `.cmd` 里（或手工右键桌面新建 Chrome 快捷方式，在「目标」末尾加上上面两个参数，把 `%LOCALAPPDATA%` 展开为完整绝对路径）。

**使用纪律**：这个专用 Chrome 里**只开 Claude**，不登录 Google 账号、不装杂七杂八的扩展插件。

## 怎么验证

按以下 5 项逐一验证，结论只能填「过 / 没过 / 没测（原因）」：

1. **专用端口出口验证（同时补验第 2 步目标）**：
   - Mac：`curl -s -x http://127.0.0.1:7898 https://api.ipify.org; echo`
   - Windows PowerShell：`curl.exe -fsS -x http://127.0.0.1:7898 https://api.ipify.org`
   - 输出必须严格等于 `<SERVER_IP>`。**只有这个专用端口可以拿查 IP 网站核对出口**（因为它直通 `🔒Claude`）；切忌用普通 `curl` 或日常浏览器查 IP 网站来判断。
2. **规则置顶验证**：打开 Clash Verge「规则」页，确认最顶部几条是 `IP-CIDR,<你的真实服务器 IP>/32,DIRECT` 和 `anthropic.com`、`claude.ai` 等指向 `🔒Claude` 的规则（如果看到字面上的 `<SERVER_IP>` 说明脚本未替换成功）。确认「设置」页代理模式为「规则」。
3. **连接面板链路验证（最硬判据）**：用专用 Chrome 打开 `https://claude.ai` 首页（不登录，若页面能加载即代表穿过代理到达网站），同时打开 Clash Verge「连接」页搜索 `claude`，确认每条连接的链路（chains）都包含 `MY-SERVER`、命中规则指向 `🔒Claude`。
   > 提醒：不要用命令行直接 `curl https://claude.ai` 判通断——命令行请求会命中 Cloudflare 的人机校验返回 `HTTP 403`（响应头 `cf-mitigated: challenge`），这在所有出口上都一样，必须用真浏览器看页面或用连接面板看 chains。
4. **Mac 内核接口复核（Mac 必跑；Windows 内核命名管道接口目前「未实测」，Windows 看第 3 条界面即可）**：
   先在专用 Chrome 刷新一次 `claude.ai`，立即在 Mac 终端运行：
   ```bash
   D="$HOME/Library/Application Support/io.github.clash-verge-rev.clash-verge-rev"
   SEC=$(grep -E '^secret:' "$D/clash-verge.yaml" | sed -E "s/.*: *[\"']?([^\"']*)[\"']?/\1/")
   curl -s --unix-socket /tmp/verge/verge-mihomo.sock -H "Authorization: Bearer $SEC" http://localhost/connections \
   | /usr/bin/python3 -c "import json,sys
   n=bad=0
   for c in json.load(sys.stdin).get('connections') or []:
       m=c['metadata']; h=m.get('host') or m.get('destinationIP') or ''
       p=(m.get('process') or '').lower()
       if 'claude' in h or 'anthropic' in h or p.startswith('claude'):
           n+=1; ch=c['chains']; ok='🔒Claude' in ch and ('MY-SERVER' in ch or 'MY-SERVER-经狗狗' in ch); bad+= not ok
           print('OK ' if ok else 'BAD', h, m.get('process'), m.get('inboundName'), c['chains'], c['rule'])
   print('NO_MATCH' if n==0 else 'total=%d bad=%d'%(n,bad)); sys.exit(1 if n==0 or bad else 0)"
   ```
   输出 `bad=0` 且退出码为 `0` 才算「过」（后续进入板块二 [账号-注册订阅与三端接入.md](账号-注册订阅与三端接入.md) 装好桌面 App 和 Claude Code 后还要再跑一次，届时要看到非 `claude-chrome` 入站即 TUN 的行全部 OK）。
5. **日常两层流量不受影响**：用普通日常浏览器打开 `google.com`（连接面板链路为第 1 步机场节点），打开一个国内网站（链路为 `DIRECT`）。

## 出错怎么退回

- 退回第 2 步：把 `Script.js` 清空（或 `main` 只留 `return config;`），重新激活订阅，关闭 TUN、打开系统代理。
- 发现有 Claude 相关连接走了机场节点：在连接面板看它命中的 `rule` 与域名，把该域名补进 `CLAUDE_RULES` 的 `DOMAIN-SUFFIX` 列表旁边，重新激活订阅后再验。
- `PROCESS-NAME` 没命中：以连接面板实际看到的 `process` 名称为准修改脚本；若仍未识别，在 `Script.js` 的 `main` 里增加 `config["find-process-mode"] = "always";` 重试。

### 网页打不开时的 DNS 6 步排查顺序

如果节点已经加载、网页还是转圈打不开，**先别急着换节点**，按顺序排查：
1. **看连接面板有没有这条请求**：没有 → 流量根本没进 Clash（查专用 Chrome 的 `--proxy-server` 参数，或确认 TUN 已开）。
2. **链路对但秒断**：代理页手动给 `MY-SERVER` 测速；超时则返回第 2 步排查服务器与 443 端口。
3. **看到 `198.18.x.x` 假地址超时**：fake-ip 映射出去了，但没命中正确规则；复查「规则」页 Claude 规则是否真的排在最前面。
4. **机场节点全超时**：机场域名依赖订阅自带 DNS 解析，切勿整段覆盖 `config.dns`（Clash Verge v2.5.5+ 文档注明扩展配置写的 `dns` 会整体替换原值）。
5. **开 TUN 后国内网站明显变慢**：国内域名可能被海外 DNS 污染或解析到了境外 CDN。只在确认存在时，在 `Script.js` 中先判断 `config.dns` 与 `config.dns["nameserver-policy"]` 是否存在，仅补充 `geosite:cn` 指向国内 DNS，**绝不整个重写 `config.dns`**。
6. **国内 IPv6 流量超时**：确认设置页里的 IPv6 开关依然是关闭的。

## 踩过的坑

- **PowerShell 5.1 默认编码破坏中文（12-08 Windows 实测）**：在 Windows 用 PowerShell 原生命令读写 `Script.js` 会按 GBK 乱码，把 `🔒Claude` 和 `MY-SERVER-经狗狗` 写坏导致 Mihomo 报语法错。优先交由 Node.js / Python 按 UTF-8 无 BOM 执行，无工具时用 PowerShell `.NET UTF8Encoding($false)` 兜底。
- **忘了重新激活订阅**：修改 `Script.js` 保存后必须重新点击激活当前订阅，否则内核一直跑着旧配置；判断是否生效永远看「规则」页，不看源码文件。
- **别用查 IP 网站判断分流结果**：规则模式下查 IP 网站本身通常走机场，看到机场 IP 不代表 `claude.ai` 也走了机场，唯一硬判据是连接面板 chains 与专用端口 `7898`。
- **热重载后约 1 分钟健康检查为空**：每次重新激活订阅后大约 1 分钟内测速结果为空，此时判「不通」不算数，等一分钟或手动点测速。
- **规则只用 `DOMAIN-SUFFIX`**：不要用 `DOMAIN-KEYWORD`，子串模糊匹配容易误伤其他业务域名。
- **`🔒Claude` 严禁混入机场节点**：不要为了「防断」把机场节点直接放进 `🔒Claude` 组里，那样服务器一抖动 Claude 就立刻飘移到万人共用 IP。需要备用请看 [可选-香港链式备用.md](可选-香港链式备用.md)。

全部验证通过后，进入网络主线收尾 [4-长期稳定.md](4-长期稳定.md)（香港链式备用可先跳过）。
