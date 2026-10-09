# NetProxy 使用与实现笔记

> 本 Wiki 是 **Vstory/NetProxy-Magisk**（fork 自 [Fanju6/NetProxy-Magisk](https://github.com/Fanju6/NetProxy-Magisk)）的自用整理：一半是**照着能用的配置说明**，一半是**从源码读出来的实现要点与能力边界**。
> fork 本身与上游一致（未改源码）；上游版本以 v8.4.x 为准，内核为 sing-box（reF1nd 分支）。

---

## 一、它是什么

面向 **已 Root 的 arm64 Android 设备**的系统级透明代理**模块**（不是 App）：

```text
Root 管理器（Magisk / KernelSU / APatch）
        │  安装 .zip（模块 + 可选管理器 APK）
        ▼
/data/adb/modules/netproxy/          模块目录（配置 / 节点 / 日志 / 运行时）
        │
        ├── netproxyctl              唯一入口：Go 原生组件，CLI / 管理器 / WebUI 都调它
        │        ├── 生成运行时配置（providers / outbounds / inbound）
        │        ├── 生命周期（起停、状态、日志、诊断包）
        │        └── 后台 Worker（订阅自动更新、Wi-Fi 策略评估）
        ▼
sing-box（reF1nd 分支）              真正的数据面：eBPF 或 TUN 入站
        │
        └── 控制面：Service API 127.0.0.1:9090 · Clash API 127.0.0.1:9999（secret 默认 singbox）
```

三个设计要点（决定了它和普通 GUI 客户端的差别）：

1. **不依赖任何 App 存活**：服务由模块（root 域）承载，管理器只是控制面，App 死了代理照跑。
2. **不制造第二个代理核心**：模块只管生命周期/配置/节点/入口，数据面 100% 交给 sing-box。
3. **持久配置与运行状态严格分离**：`config/` 是配置，`data/catalog/` 是节点与订阅，`runtime/` 与 `/dev/netproxy/` 是产物与状态 —— 后者随时可重建，**不要手工编辑**。

## 二、五分钟上手

```text
1. 刷模块 zip（音量键选择安装方式；首次建议"全新安装"）
2. 安装并打开 Android 管理器（Root 授权）
3. 节点页导入：节点链接 / 本地文件（Clash YAML、sing-box JSON）/ 订阅 URL
4. 节点页选分组与节点：选 Auto = URLTest 自动优选；选具体节点 = 手动
5. 仪表盘打开服务开关 → 状态"运行中"即 API 与入站都就绪
```

没有管理器时用 CLI（设备上不存在 `PATH`，必须全路径 + root）：

```sh
su -c '/data/adb/modules/netproxy/netproxyctl service status'
su -c '/data/adb/modules/netproxy/netproxyctl config check'
su -c '/data/adb/modules/netproxy/netproxyctl logs show core 100'
```

## 三、目录

| 页面 | 内容 |
|---|---|
| [[01-安装与升级]] | 环境要求、三种数据保留方式、**升级配置不兼容的坑** |
| [[02-入站与流量接管]] | eBPF 与 TUN 二选一、内核能力要求与自检、共享网络（热点） |
| [[03-节点订阅与自动优选]] | Catalog 概念、导入格式、Auto/Select、测速 |
| [[04-分应用与网络策略]] | 黑白名单、UID 0、多用户/分身、Wi-Fi 自动策略、出站模式 |
| [[05-路由分流规则与规则集]] | 分流四层模型、默认规则骨架、管理器规则页字段边界 |
| [[06-策略分组按业务选出口]] | **按业务/地区把规则送到不同出口的完整做法** |
| [[07-DNS分流]] | DNS 服务器组、DoH、bootstrap、按规则集分流、DNS 泄漏口径 |
| [[08-控制入口与CLI]] | 管理器 / WebUI / CLI / Service API / Clash API 对照 |
| [[09-源码地图]] | 目录结构、关键文件职责、运行时配置怎么生成 |
| [[10-与Mishka对照]] | 与 mihomo 系（Mishka）的能力矩阵、差异、迁移成本 |
| [[11-故障排查]] | 按症状的检查步骤、诊断包 |

## 四、最容易踩的三件事

| 现象 | 原因 | 怎么办 |
|---|---|---|
| 升级后配置检查失败、节点在但设置全没了 | 大版本**不转换旧配置结构**（如 8.2→8.3 移除 `ebpf.conf`、8.3→8.4 改 `module.conf` 出站模式字段） | 升级时主动选「仅保留节点与订阅」，之后按当前格式重配；**不要**选"保留现有数据"硬撑 |
| Global 模式还有直连 | eBPF 的 `bypass_rule_set` / 私网绕过 / 应用名单，TUN 的路由范围与接口排除，都在普通路由**之前**放行 | 见 [[05-路由分流规则与规则集]]"Global 不绝对" |
| 自定义业务分组在管理器里看不到、切不了 | 管理器的节点页只列 Catalog 分组；自定义 selector 属于 sing-box 出站 | 用 Service API Dashboard 切：`http://127.0.0.1:9090/dashboard/`（secret `singbox`），见 [[06-策略分组按业务选出口]] |
