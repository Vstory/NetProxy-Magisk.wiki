# 与 Mishka（mihomo 系）的能力对照

> 对照对象：本项目 NetProxy（模块 + sing-box）与自用 fork 的 Mishka（Android GUI + mihomo）。
> 用途：决定"要不要换、换要付什么代价、哪些操作在哪个工具里更顺手"。

## 一、形态差异（决定了其余的差别）

| | NetProxy | Mishka |
|---|---|---|
| 载体 | Root **模块**（Magisk / KernelSU / APatch），1:1 部署到 `/data/adb/modules/netproxy/` | **Android 应用**（含 ROOT 子模式），有自己的 CI 出包线与 fork 身份 |
| 内核 | sing-box（reF1nd 分支） | mihomo（Mishka fork） |
| 是否依赖 App 存活 | **不依赖**（服务在 root 域，且 sing-box 被放进 cgroup v2 根组避免被冻结） | ROOT 模式不依赖（内核进程脱离 app）；VPN 模式依赖 app 维持 tun fd |
| 数据面 | eBPF（默认，socket/TC 层）或 TUN + auto_redirect | VPN / ROOT TUN / ROOT TPROXY 三选一 |
| 配置载体 | `config/inbound/inbound.json` + `config/singbox/config.json` + `module.conf`（模块目录，root 可读） | 应用内订阅/配置 + `files/mihomo/`（app 私有目录） |

## 二、分流能力对照

| 能力 | NetProxy | Mishka |
|---|---|---|
| 规则分流引擎 | sing-box `route.rules` + `rule_set`（local JSON / 远程 SRS），支持 `logical` + `invert`、`clash_mode`、`port(_range)`、`process_name`、`package_name`、`domain*`、`ip_cidr`、`ip_is_private` 等 | mihomo `rules` + `rule-providers`（classical/domain/ipcidr）、`GEOSITE`/`GEOIP`、`PROCESS-NAME`、`SRC-PORT` 等 |
| 默认规则骨架 | 广告 reject；AI/Google → 代理；apple-cn/cn → 直连；geolocation-!cn → 代理；geoip/cn → 直连；telegram → 代理；私网 → 直连；兜底 Proxy | 取决于订阅；常见配置等价 |
| **在 App 里编辑规则** | ✅ 管理器「路由规则」页（三档 proxy/direct/block + 7 个域名/IP/端口字段；复杂规则走 JSON） | ❌ 规则来自订阅/配置文件 |
| 自动优选（按延迟选节点） | ✅ `Auto/<分组>` = URLTest（3 分钟一轮、容差 50 ms），顶层 `Proxy` 默认指向它 | ✅ 订阅里的 `url-test` 组 |
| 手动选节点 | ✅ `Select/<分组>`，或 `SELECTED_NODE_TAG` 指定具体节点 | ✅ 策略组页选节点 |
| **在 App 里切"业务出口"** | ⚠️ **不行**：自定义 selector 只在 Service API Dashboard 切换（节点页只列 Catalog 分组） | ✅ 策略组页直接切 |
| **按业务分不同出口** | ✅ 支持，但要在「自定义出站」+「路由规则」里写 sing-box JSON，然后去 Dashboard 切 | ✅ 用 mihomo 的 proxy-groups + rules（同样要写配置，但切换在 App 里） |
| 订阅格式 | 节点链接、节点文本、**Clash YAML**、sing-box JSON | Clash 订阅原生（`proxy-providers` / `rule-providers`） |
| 规则集格式 | `rule_set`：本地 JSON 或远程 `.srs`（MetaCubeX meta-rules-dat sing 分支） | `rule-providers`：yaml/text/mrs |
| DNS 分流 | `dns.servers` + `dns.rules`（按 `rule_set`/`clash_mode` 选 DoH 组，`detour: Proxy` 走代理）+ `hosts` 做 bootstrap；默认 **real-ip**（不用 FakeIP） | `nameserver` / `fallback` / `nameserver-policy` + `fake-ip`（默认 FakeIP 常见） |
| 流量接管粒度 | eBPF：socket 层按 UID/包名（**UID 0 可手动加/排**）、共享网络按 CIDR/MAC | TPROXY：iptables `-m owner --uid-owner`（**uid 0 是整片放行，无开关**）；TUN：`dns-hijack` 不看 UID |
| 热点/共享网络 | ✅ 独立参数（eBPF `shared.*`：接口 + 来源 CIDR/MAC） | ✅ RootTetherHijacker（BYPS/PROXY 两档） |
| ICMP | eBPF 不接管；TUN 可承载 | ROOT TUN 可承载；TPROXY 不接管 |
| 出站模式 | Rule / Global / Direct / AllowAds（+ 自定义名，来自 `clash_mode`） | rule / global / direct（+ 订阅自带模式） |
| 控制面 | `netproxyctl`（`schema=1` JSON）、Service API 9090、Clash API 9999、模块 WebUI、管理器 | 应用内 UI + external-controller（默认 9090，可被订阅覆盖） |

## 三、迁移成本（把 mihomo 那套搬到 sing-box）

| 项 | 需要做什么 |
|---|---|
| 节点 | 直接导入 Clash YAML 即可（本地文件路径），订阅 URL 也能用 |
| 规则集 | `rule-provider`（yaml/mrs）→ `rule_set`（本地 JSON 或 `.srs`）：标签与格式都要换，**顺序敏感** |
| 分组 | mihomo `proxy-groups`（select/url-test/fallback/load-balance）→ sing-box `selector` / `urltest`（**没有 fallback / load-balance 的同名对应**，要用 route 规则或 `urltest` 变通） |
| DNS | `fake-ip` + `nameserver-policy` → `dns.servers`（DoH + `detour`）+ `dns.rules`；默认从 FakeIP 变 real-ip，**依赖 FakeIP 反查的规则要重新审视** |
| 面板 | external-controller 换成 9090（Service API）/ 9999（Clash API），secret 默认 `singbox` |
| 自建业务分流 | 按 [[06-策略分组按业务选出口]] 重写：自定义出站 → 规则集标签 → 路由规则 → final |

## 四、结论性判据

- **功能上不缺**：规则分流、自动优选、按业务选出口，这三件 NetProxy 都有；粒度（进程名、逻辑组合、clash_mode）甚至更规整，DNS 还自带"直连/代理两套 DoH"的分流。
- **便利性上更弱**：mihomo 系把策略组做成 App 里的页面，NetProxy 的自建分组要写 JSON、并在 Dashboard 里切。**日常"随手换个出口"的手感不如 Mishka。**
- **可靠性上更强**：模块化 + cgroup 根组 ⇒ 不受 App 冻结/电池优化影响；eBPF 路线在 DNS 与 UID 粒度上比 TPROXY 干净（UID 0 可配置）。
- **稳定性上有代价**：上游迭代很快，且**大版本会改配置结构**（升级要选「仅保留节点与订阅」），手写的自定义出站/规则每轮大版本都要复核。Mishka 这类自编译 fork 的配置反而是"改一次管很久"。
