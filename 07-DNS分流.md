# DNS 分流

## 一、DNS 配置在哪

主配置 `config/singbox/config.json` 的 `dns` 分区。默认结构（取自模块内置配置）：

```json
{
  "servers": [
    { "tag": "dns-proxy",  "type": "group", "servers": ["cloudflare", "google"] },
    { "tag": "dns-direct", "type": "group", "servers": ["ali", "tencent"] },
    { "type": "hosts", "tag": "hosts",
      "predefined": {
        "doh.pub": ["120.53.53.53", "1.12.12.12"],
        "cloudflare-dns.com": ["1.1.1.1", "1.0.0.1"],
        "dns.google": ["8.8.8.8", "8.8.4.4"],
        "dns.alidns.com": ["223.5.5.5", "223.6.6.6"]
      } },
    { "tag": "cloudflare", "type": "https", "server": "cloudflare-dns.com",
      "domain_resolver": "hosts", "detour": "Proxy" },
    { "tag": "google",     "type": "https", "server": "dns.google",
      "domain_resolver": "hosts", "detour": "Proxy" },
    { "tag": "ali",     "type": "https", "server": "dns.alidns.com", "domain_resolver": "hosts" },
    { "tag": "tencent", "type": "https", "server": "doh.pub",        "domain_resolver": "hosts" }
  ]
}
```

三个设计点：

1. **两套 DoH 服务器组**：`dns-proxy`（Cloudflare + Google，`detour: Proxy` → 走代理出去）与 `dns-direct`（阿里 + 腾讯，直连）。
2. **`hosts` 段解决 bootstrap**：DoH 域名先解析成写死的 IP，避免"解析 DoH 域名又要 DNS"的死循环。
3. **默认不用 FakeIP 地址池**：A/AAAA 查询拿真实 IP。

## 二、DNS 也按规则分流

`dns.rules` 与 `route.rules` 平行，条件同样用 `rule_set` / `clash_mode`：

| 条件（顺序） | 服务器 |
|---|---|
| `clash_mode=Global` | `dns-proxy` |
| `clash_mode=Direct` | `dns-direct` |
| `rule_set: [direct, geosite/apple-cn]` | `dns-direct` |
| `rule_set: [proxy]` | `dns-proxy` |
| 其余（含 `AllowAds` 相关逻辑） | 按配置继续匹配 |

效果：`geosite/category-ai-!cn`、`geosite/google` 在中国域名规则**之前**命中 → 解析与连接都走代理；`geosite/cn` 用直连 DNS；未命中的查询以 `dns-proxy` 兜底。

**判据**：DNS 的最终出站由 `dns` 分区 + 核心实际模式共同决定。**如果把兜底 DNS 配成直连，解析就可能不经代理** —— 这是配置取舍，不是故障（FAQ 里明确这么答）。

## 三、入站层的 DNS 接管（和 DNS 分区是两件事）

| 后端 | 字段 | 取值 |
|---|---|---|
| eBPF | `local.dns_mode` / `shared.dns_mode` | `respect_policy`（本机默认：先过该路径的 UID/来源/地址策略，再接管）/ `hijack`（共享默认：优先接管 53）/ `off` |
| TUN | `dns_mode` | `hijack`（默认）/ `disabled` / 高级 `native`（`dns_address` 默认由上游推导；**`native` 不等于设置 Android 系统全局 DNS**） |

- eBPF 的接管是"拦下 TCP/UDP 53 交给 sing-box DNS 路由"，**与 `dns` 分区决定用哪台服务器**是两层。
- 系统代发的 DNS（`dnsresolver`/`netd` 这类）按**实际执行进程或 socket 的 UID** 判断，不按发起查询的应用名判断 —— 这也是"某些系统组件的解析不走你预期的策略"的原因。

## 四、"DNS 泄漏"怎么理解

检测站把"DNS 请求没有经过当前代理出口"叫 DNS 泄漏。默认配置的最终 DNS 用 `dns-proxy` 且 `detour: Proxy`，所以默认是走代理的。要改就编辑 `dns` 分区：

```sh
su -c '/data/adb/modules/netproxy/netproxyctl config read singbox/dns'      # 拿 content + revision
su -c '/data/adb/modules/netproxy/netproxyctl config apply --revision <rev> singbox/dns /sdcard/candidate.json'
```

（候选文件必须写成 `{"dns": {…}}`，不能夹带其他分区；写 `{}` = 删除 `dns` 分区。）

取舍：

- 全走代理解析 ⇒ 代理不可用时解析一起挂、首包延迟略增。
- 直连解析 ⇒ 快，但可能污染/泄漏。

## 五、排查

1. 先看 `service status` 的实际模式与后端。
2. 查入站层 `dns_mode` 与 `bypass_*`（DNS 被提前绕过 = 根本进不了核心的 DNS 模块）。
3. 查 `dns.servers` / `dns.rules` 的实际匹配（哪个 tag 生效）。
4. 看核心日志里该域名走的是 `dns-proxy` 还是 `dns-direct`。
5. 用 Dashboard 的连接列表交叉验证"这条连接是不是解析后直连了"。
