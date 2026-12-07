# 第 3 步：Claude 只走固定出口

## 目标

一个 Clash 管三层流量：

| 流量 | 走哪 |
|---|---|
| 国内 | 直连（订阅原有规则） |
| 普通海外（Google、GitHub 等） | 狗狗的快节点（第 1 步钉的那个） |
| Claude（网页、桌面 App、Claude Code） | 专用策略组 `🔒Claude`，**只有自己服务器一个节点，不通就断，不换出口** |

两个入口、一个出口：网页版用**专用 Chrome**，走本机专用端口 `127.0.0.1:7898`；桌面 App 和 Claude Code 交给 **TUN**，靠规则进 `🔒Claude`。

做完的标志：Clash Verge 连接面板里 claude.ai 那几条连接的链路是 `MY-SERVER`（不用查 IP 网站验）。

## 准备什么

- 第 1、2 步已过；手上有 `<SERVER_IP>`、`<UUID>`、`<PUBLIC_KEY>`、`<SHORT_ID>`、`<TARGET_SITE>`。
- Google Chrome（日常浏览器用别的也行，专用 Chrome 只开 Claude）。

## 谁做

| 动作 | 谁 |
|---|---|
| 写全局扩展脚本、重新激活订阅 | 智能体（参数从 `~/myserver-keys/` 读，不回显） |
| 开 TUN（Mac 可能要装服务模式、输密码；Windows 要管理员） | 人 |
| 建专用 Chrome 快捷方式 | 智能体 |
| 看连接面板确认链路 | 人 + 智能体 |

## 步骤

### 3.1 全局扩展脚本

Clash Verge 里自定义内容写在**全局扩展脚本**（官方叫「扩展脚本」，入口：订阅页右键全局配置 → 编辑扩展脚本；说明 https://www.clashverge.dev/guide/script.html ）。它在订阅合并之后才执行，订阅每天更新不会把它冲掉。**不要直接改生成出来的 `clash-verge.yaml`**，下次生成会被覆盖。

```js
// ===== 只改这一段 =====
const MY = {
  name: "MY-SERVER", type: "vless", server: "<SERVER_IP>", port: 443,
  uuid: "<UUID>", network: "tcp", tls: true, udp: true,
  flow: "xtls-rprx-vision", servername: "<TARGET_SITE>", "client-fingerprint": "chrome",
  "reality-opts": { "public-key": "<PUBLIC_KEY>", "short-id": "<SHORT_ID>" },
};
const USE_CHAIN_BACKUP = false;   // 第 4 步改成 true
// ======================

const CLAUDE = "🔒Claude";
const FRONT = "🐶前置";
const VIA = Object.assign({}, MY, { name: "MY-SERVER-经狗狗", "dialer-proxy": FRONT });

const CLAUDE_RULES = [
  "IP-CIDR," + MY.server + "/32,DIRECT,no-resolve",   // 电脑直接 SSH 服务器时不绕代理
  "DOMAIN-SUFFIX,anthropic.com," + CLAUDE,
  "DOMAIN-SUFFIX,claude.ai," + CLAUDE,
  "DOMAIN-SUFFIX,claude.com," + CLAUDE,
  "DOMAIN-SUFFIX,claudeusercontent.com," + CLAUDE,
  "PROCESS-NAME,Claude," + CLAUDE,                    // Mac 桌面 App（未实测）
  "PROCESS-NAME,Claude Helper," + CLAUDE,             // Mac 桌面 App 子进程（未实测）
  "PROCESS-NAME,Claude Helper (Renderer)," + CLAUDE,  // （未实测）
  "PROCESS-NAME,claude," + CLAUDE,                    // Claude Code 命令行（未实测，以连接面板里的进程名为准）
  "PROCESS-NAME,claude.exe," + CLAUDE,                // Windows 桌面 App（未实测）
];

function upsert(list, item) {
  return (list || []).filter((x) => x.name !== item.name).concat([item]);
}

function main(config, profileName) {
  config.proxies = upsert(config.proxies, MY);
  const groups = config["proxy-groups"] || [];

  if (USE_CHAIN_BACKUP) {
    // 前置节点：狗狗里名字带「香港 / HK」的，手动钉一个；没有就列全部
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

  // 专用 Chrome 的入口：只听本机，进来的流量不看规则，直接进 🔒Claude
  config.listeners = upsert(config.listeners, {
    name: "claude-chrome", type: "mixed", listen: "127.0.0.1", port: 7898, udp: true, proxy: CLAUDE,
  });

  // Claude 规则放最前面，排在订阅自带的 AI 规则之前
  config.rules = CLAUDE_RULES.concat((config.rules || []).filter((r) => CLAUDE_RULES.indexOf(r) === -1));
  return config;
}
```

保存后**重新激活一次订阅**（点一下当前订阅，或「重启内核」），脚本才会跑、配置才会重新生成。

依据：`listeners` 的 `proxy` 字段原文 "Uses an outbound proxy or proxy group directly. When empty, rules is used by default."（https://wiki.metacubex.one/en/config/inbound/listeners/ ）；规则 "matched in order from top to bottom"（https://wiki.metacubex.one/en/config/rules/ ）。

### 3.2 开 TUN，关系统代理

- 设置里代理模式是「规则」（rule），不是「全局」：全局模式下 TUN 上的桌面 App 和 Claude Code 会走第 1 步钉的节点，7898 入口却照样全绿，看不出来。模式、混合端口、TUN 开关这几项归设置页管（脚本里自己加的 `listeners` 7898 不在此列），**写在扩展脚本里会被丢掉**（官方原文：设置页里的选项优先级高于订阅原文、扩展配置和扩展脚本），只在设置页改。
- 设置里开「虚拟网卡模式 / TUN」，**系统代理关掉**（两个同时开容易互相打架，现有两台 Mac 都是 TUN 开、系统代理关）。
- Windows（**未实测**）：官方 FAQ 原文「以普通用户权限运行时无法使用 TUN」，可装服务模式，或「直接以管理员身份运行」；还要在系统防火墙放行内核 `verge-mihomo`。
- Mac：现有两台用的是服务模式；官方没写 Mac 必须装服务模式，按界面提示做。
- TUN 打开后 IPv6 再查一次是关的。

### 3.3 专用 Chrome

独立用户目录 + 指定代理，和日常浏览器不混 Cookie、不混入口：

```bash
# Mac
open -na "Google Chrome" --args --user-data-dir="$HOME/ClaudeChrome" --proxy-server="http://127.0.0.1:7898"
```

Windows：**未实测**，同样是给 Chrome 加 `--user-data-dir` 和 `--proxy-server` 两个启动参数，做法到时按 Chrome 官方说明来。

这个 Chrome 只开 Claude，不登 Google 账号、不装扩展。Mac 上把命令存成 `~/ClaudeChrome.command`（`chmod +x`），双击就开。

## 怎么验证

1. **专用端口**（Mac 终端）：`curl -s -x http://127.0.0.1:7898 https://api.ipify.org; echo` → 等于 `<SERVER_IP>`。这一条同时补验第 2 步的「经服务器出去」。只有这个入口可以拿查 IP 网站查：7898 不看规则、只走 `🔒Claude`；别拿普通 `curl` 或浏览器去查。
2. **规则在最前**：Clash Verge「规则」页，最上面几条是 `IP-CIDR,<你的真实服务器 IP>/32,DIRECT` 和 `anthropic.com` 等指向 `🔒Claude` 的规则（看到字面的 `<SERVER_IP>` 就是没替换）；设置页的代理模式是「规则」。
3. **连接面板**（做完的标志）：用专用 Chrome 打开 claude.ai，Clash Verge「连接」页搜 `claude`，每条连接的链路（chains）都是 `MY-SERVER`、策略组 `🔒Claude`。面板列名以界面为准。
4. **Mac 上用内核接口复核**（比看界面硬）：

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

   先在专用 Chrome 里刷新一下 claude.ai 再跑（连接是实时的，没流量就是 `NO_MATCH`、退出码 1）。退出码 0 才算过；有 `BAD` 行就是漏了，按下面「出错」补规则。`inboundName` 是 `claude-chrome` 的来自 7898。第 3 步只需看到这一种；来自 TUN 的（桌面 App、Claude Code）要到第 5 步装好再跑一次，那时还要人眼确认确实出现了非 `claude-chrome` 的行（脚本不检查入站种类）。Windows 下内核接口的位置**未实测**，只看界面。
5. **其余两层没被带走**：普通浏览器打开 google.com（连接面板链路是狗狗节点）、打开一个国内网站（链路 DIRECT）。

## 出错怎么退回

- 退回第 2 步状态：扩展脚本整段清空（或把 `main` 改成直接 `return config;`），重新激活订阅，关 TUN 开系统代理。
- 连接面板里有 Claude 相关连接走了别的节点：看它的 `rule` 列命中的是哪条，把那个域名补进 `CLAUDE_RULES`（放在 `DOMAIN-SUFFIX` 那几条旁边），重新激活订阅再验。
- `PROCESS-NAME` 规则不命中：进程名以连接面板里看到的为准改；仍不命中，在扩展脚本里加一行 `config["find-process-mode"] = "always";` 再试（Clash Verge 官方扩展示例里出现过这个字段）。

### 网页打不开时的 DNS 排查顺序

节点在面板里出现了、网页还是打不开，**先别换节点**，按顺序查：

1. 连接面板里这条连接有没有出现、命中了哪条规则、链路是什么。没出现 → 请求没进 Clash（入口问题：专用 Chrome 是不是带了 `--proxy-server`；TUN 是不是开着）。
2. 链路对、但连接马上断 → 给 `MY-SERVER` 测速；不通回第 2 步查服务器。
3. 出现 `198.18.x.x` 一类的地址且超时 → fake-ip 映射的问题：域名拿到了假地址，但规则没把它送到能出去的地方。核规则顺序（Claude 规则必须在最前）。
4. 狗狗节点全部超时 → 机场节点的域名要靠订阅里自带的 DNS 设置解析。**别整段改订阅的 `dns`**（官方原文：v2.5.5 起扩展配置写的 `dns` 字段「会整体替换原有的值」），要改只在扩展脚本里按字段补。
5. 开 TUN 后国内网站变慢 → 多半是国内域名被海外 DNS 解析到了不合适的 CDN。先记下来，不急着改；要改，只在扩展脚本里给已有的 `config.dns["nameserver-policy"]` 加或改 `geosite:cn` 那一项指向国内 DNS（`config.dns` 或 `nameserver-policy` 不存在时先判断再建，别直接写下标），**不要给 `config.dns` 整个重新赋值**（会把机场节点的解析弄坏）。
6. 国内 IPv6 流量超时 → IPv6 没关。

## 踩过的坑

- **别用查 IP 网站判断 Claude 的出口**（09-07 栽过：查 IP 网站显示机场 IP，实际 anthropic.com 早被规则钉在自建节点上）。唯一硬判据是连接面板 / `/connections` 的 chains。
- **改了扩展脚本不生效**：Clash Verge 只在重新激活配置时跑脚本，内核读的一直是旧生成物；判断有没有生效看「规则」页，不看你编辑的文件。
- **`Merge` 里写 `prepend-rules` 不生效**：mihomo 不认这个键，用扩展脚本。
- **热重载后约 1 分钟内健康检查是空的**，这时连接失败和节点坏了长得一样；等一分钟或手动测速后再判。
- `🔒Claude` 组只放自己服务器：不要为了「更稳」把狗狗节点也放进去，那样服务器一断 Claude 就换了出口。要备用走第 4 步的链式，出口不变。
- 规则用 `DOMAIN-SUFFIX`，别用 `DOMAIN-KEYWORD`（子串匹配，容易误伤别的域名）。
- 设置页接管的字段（模式、混合端口、TUN 开关等）写进扩展脚本会「保存成功、实际不生效」，只在设置页改。
