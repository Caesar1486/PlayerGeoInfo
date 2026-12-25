# 'PlayerGeoInfo

下载：[PlayerGeoInfo-1.0.2.zip](https://github.com/Caesar1486/PlayerGeoInfo/releases/latest)

适用核心：Nukkit-MOT 2026-12-25 快照（api 1.0.9）

## 功能
- 玩家进服时在后台打印 IP 归属地（省/市/运营商）
- 离线本地库与在线 API 双模式，支持 IP 掩码

## 命令
| 命令 | 说明 |
|---|---|
| `/geoinfo help` | 查看帮助 |
| `/geoinfo reload` | 重载配置 |
| `/geoinfo query <IP>` | 手动查询指定 IP |

权限：`geoinfo.use`（默认 true）、`geoinfo.admin`（默认 OP）

## 配置
`enable`、`mode`（offline / api）、`show-ip-mask`、`print-to-console`、`api-url`

## 安装
1. 把 `PlayerGeoInfo-1.0.2.jar` 放进 `plugins/`
2. 重启，日志出现 `Enabling PlayerGeoInfo v1.0.2`
3. 选 `offline` 或 `api` 模式后重启

## 更新记录

### 1.0.2
1. 适配 Nukkit-MOT 2026-12-25 快照（git-9f7f41f），重新编译并通过服务端启动验证

### 1.0.1
1. 离线库优先，离线未命中才走 API
2. API 连接/读取超时压到 2 秒，结果缓存 10 分钟，缓存上限 4096
3. README 明确说明 `api` 模式会把完整 IP 上报给第三方
4. 归属地查询改为强制异步执行，玩家进服不再因查询阻塞主线程
5. 离线库/API 查询失败会写入后台日志，不再静默失败

## 已知限制
- **`api` 模式会把完整玩家 IP 发送给第三方服务**（默认 ip-api.com），涉及隐私合规请自行评估
- 离线库需自行更新，库过旧会导致新 IP 段查不到
