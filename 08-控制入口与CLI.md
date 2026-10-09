# 控制入口与 CLI

## 一、四个入口，一套数据

| 入口 | 定位 | 适合 |
|---|---|---|
| **Android 管理器** | 日常图形界面（仪表盘/节点/订阅/入站设置/网络匹配/内核配置/日志）+ 快捷设置磁贴 | 日常操作 |
| **模块 WebUI** | 从 Root 管理器的模块详情页打开，终端式界面（命令补全、历史、结果渲染） | 没装管理器时的临时操作与排障 |
| **`netproxyctl`** | 唯一 CLI，自动化与深度排查 | 脚本、远程、复现问题 |
| **面板** | Service API Dashboard（`127.0.0.1:9090/dashboard/`）与 Clash API（`127.0.0.1:9999`） | 看连接/切策略组/看核心原生状态 |

三者的调用链是同一个：**管理器 / WebUI / CLI → `netproxyctl` → Go 领域处理器 → sing-box**。不存在并行数据面。

## 二、CLI 基本形态

```text
/data/adb/modules/netproxy/netproxyctl <命令组> <命令>
```

- 设备上**不在 `PATH`**，必须 `su -c '完整路径 …'`。
- **机器接口固定 `schema=1` JSON，stdout 只有一份结果**，日志/诊断走 stderr：

```json
{ "schema": 1, "ok": true, "code": "service.status", "message": "服务状态", "data": {} }
```

- 脚本判据：**同时看退出码 + `ok` + `code` + `schema`**，不要从中文 `message` 猜状态。
- 默认超时 30s，`service start` 120s，可 `--timeout 5m` 覆盖。
- 命令组权威清单：`service catalog node sub mode network app ebpf config logs`。

## 三、常用命令

服务与模式：

```sh
su -c '/data/adb/modules/netproxy/netproxyctl service status'
su -c '/data/adb/modules/netproxy/netproxyctl service start|stop|restart|reload'
su -c '/data/adb/modules/netproxy/netproxyctl mode Rule|Global|Direct|AllowAds'
```

节点、订阅：

```sh
su -c '/data/adb/modules/netproxy/netproxyctl catalog list'
su -c '/data/adb/modules/netproxy/netproxyctl node list'
su -c '/data/adb/modules/netproxy/netproxyctl node use auto default'
su -c '/data/adb/modules/netproxy/netproxyctl node use default/<节点标签>'
su -c '/data/adb/modules/netproxy/netproxyctl node delay auto default'
su -c '/data/adb/modules/netproxy/netproxyctl sub update-all'
```

配置事务（关键：**读到的 `revision` 回填，防覆盖并发修改**）：

```sh
su -c '/data/adb/modules/netproxy/netproxyctl config list'
su -c '/data/adb/modules/netproxy/netproxyctl config read inbound'
su -c '/data/adb/modules/netproxy/netproxyctl config read singbox/config.json'
su -c '/data/adb/modules/netproxy/netproxyctl config validate --revision <rev> singbox/dns /sdcard/candidate.json'
su -c '/data/adb/modules/netproxy/netproxyctl config apply    --revision <rev> singbox/dns /sdcard/candidate.json'
su -c '/data/adb/modules/netproxy/netproxyctl config check'
```

版本不一致 → 返回 `config.conflict` 且不保存；省略 `--revision` = 主动覆盖该目标（分区写入仍不碰其他字段）。

日志与诊断：

```sh
su -c '/data/adb/modules/netproxy/netproxyctl logs show service 100'
su -c '/data/adb/modules/netproxy/netproxyctl logs show core 100'
su -c '/data/adb/modules/netproxy/netproxyctl logs export /sdcard/Download/netproxy-diagnostics.tar.gz'
su -c '/data/adb/modules/netproxy/netproxyctl ebpf status configured'
```

- `logs show service` 是结构化条目（Android 管理器显示的事实源）；`logs show core` 是 sing-box 文本日志。
- 核心日志：`/data/adb/modules/netproxy/logs/sing-box.log`（4 MiB 轮转，保留两份备份；**运行中不轮转**）；模块操作日志 `service.log` 同目录。
- **诊断包会脱敏**，且**不含 Catalog 节点内容** —— 反馈问题用它，别贴原始订阅/节点。

## 四、status 里要看的字段

| 字段 | 含义 | 判据 |
|---|---|---|
| 服务状态 | `stopped / preparing / starting / ready / stopping / failed` | `ready_at` 只在 sing-box API 与所选入站**都就绪**后才写 |
| `configured_backend` | 保存的入站选择（字符串） | 只是"我想用哪个" |
| `active_backend` | **实际**在跑的入站 | 仅在 `ready` + PID 与启动记录一致 + API 毫秒级身份一致时非空，**否则必须为 null** —— 不要拿保存值猜 |
| `outbound_mode` | 核心当前实际模式 | 运行时 API 不可用则 `unknown` |
| `configured_outbound_mode` | 主配置里的默认模式 | Wi-Fi 策略不改它 |
| `available_outbound_modes` | 可选模式列表 | 来自主配置规则里的 `clash_mode` |

## 五、API 与安全边界

- Service API：`127.0.0.1:9090`；Dashboard：`http://127.0.0.1:9090/dashboard/`
- Clash API：`127.0.0.1:9999`（兼容第三方 Clash 客户端）
- 默认 secret：`singbox`
- 固定监听与密钥在主配置 `services` 与 `experimental.clash_api`：**换整份配置时不要移除或乱改**，否则管理器与面板连不上核心。
- 默认只监听 loopback。要局域网访问，必须同时评估监听范围、独立密钥、TLS、CORS 与 Private Network Access —— **别只改监听地址还留着默认密钥**。
