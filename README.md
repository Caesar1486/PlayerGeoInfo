# PlayerGeoInfo

玩家进服时在后台打印 IP 归属地（省 / 市 / 运营商），离线库和在线 API 两种查询模式。

`offline` 用内置精简 IP 库，不联网；`api` 把完整 IP 发给外部接口（默认 `ip-api.com`），2 秒超时，结果缓存 10 分钟、最多 4096 条。查询一律异步执行，玩家进服不会被查询卡住。IP 默认打码（`111.**.**.22`），离线库或 API 查询失败会写进后台日志，不再静默吞掉。

## English

**PlayerGeoInfo — prints a joining player's IP region (province / city / ISP) to the Nukkit-MOT console.**

`offline` mode reads a bundled compact IP database and never touches the network; `api` mode sends the full IP to an external endpoint (ip-api.com by default) with a 2-second timeout and a 10-minute result cache. Lookups run asynchronously, IPs are masked by default, and failures are logged instead of swallowed.

[![Release](https://img.shields.io/github/v/release/Caesar1486/PlayerGeoInfo)](https://github.com/Caesar1486/PlayerGeoInfo/releases)
![Nukkit-MOT](https://img.shields.io/badge/Nukkit--MOT-2026--12--25%20snapshot-blue)
![Java](https://img.shields.io/badge/Java-17%2B-orange)

## 安装

1. 把 `PlayerGeoInfo-1.0.2.jar` 放进服务端 `plugins/`
2. 重启服务端，日志出现 `Enabling PlayerGeoInfo v1.0.2`
3. 选 `offline` 或 `api` 模式，重启生效

Linux 服务端一条命令：

```bash
cd /path/to/server && curl -fL -o /tmp/PlayerGeoInfo.zip https://github.com/Caesar1486/PlayerGeoInfo/releases/latest/download/PlayerGeoInfo-1.0.2.zip && unzip -o /tmp/PlayerGeoInfo.zip '*.jar' -d plugins/ && rm /tmp/PlayerGeoInfo.zip
```

## 环境要求

| 项 | 要求 |
| --- | --- |
| 服务端 | Nukkit-MOT（2026-12-25 快照实测，git 9f7f41f） |
| plugin api | 1.0.9 |
| Java | 17+ |
| `offline` 模式 | 无外网要求 |
| `api` 模式 | 服务端能访问 `api-url` |

## 命令

| 命令 | 说明 |
| --- | --- |
| `/geoinfo help` | 查看帮助 |
| `/geoinfo reload` | 重载配置 |
| `/geoinfo query <IP>` | 手动查询指定 IP |

权限：`geoinfo.use`（默认 true）、`geoinfo.admin`（默认 OP）。

## 配置

文件在 `plugins/PlayerGeoInfo/config.yml`。

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `enable` | `true` | 总开关 |
| `mode` | `offline` | `offline` 内置库 / `api` 外部接口 |
| `show-ip-mask` | `true` | IP 打码显示 |
| `print-to-console` | `true` | 打印到服务端后台 |
| `api-url` | `http://ip-api.com/json/%ip%?lang=zh-CN&...` | `api` 模式查询地址，`%ip%` 为占位符 |
| `prefix` | 见配置 | 消息前缀 |

## 更新记录

### 1.0.2
1. 适配 Nukkit-MOT 2026-12-25 快照（git 9f7f41f），重新编译并实测启动

### 1.0.1
1. 离线库优先，离线未命中才走 API
2. API 超时压到 2 秒，结果缓存 10 分钟、上限 4096 条
3. 归属地查询改为强制异步，不再阻塞玩家进服
4. 离线库 / API 查询失败写入后台日志

## 已知限制

- `api` 模式会把完整玩家 IP 发送给第三方服务，涉及隐私合规请自行评估
- 离线库需自行更新，库太旧会查不到新 IP 段
- 不采集、不存储手机号，客户端也不会提供

## 许可

闭源发布。下载的压缩包可自由用于自己的服务器，不要二次分发或转卖。