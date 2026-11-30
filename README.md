# nodews-node

shiper 云端 app 用的 WS 节点程序。协议逻辑来自 [`eooce/node-ws`](https://github.com/eooce/node-ws)（GPL-3.0）；本仓库在它上面只做了三件事：所有变量给默认值、加 `/healthz`、打印启动自检日志。

> 纯 Node 环境：不下载任何二进制、不 exec 子进程、不碰 docker。
> 暴露协议：vless / trojan / shadowsocks，全部走 **WS + TLS**。

---

## 一、shiper 建 Project 时照抄的四栏

| 栏位 | 填这个 |
|---|---|
| Framework | `Node.js` |
| Build Command | `npm install` |
| Start Command | `node index.js` |
| Port | `3000` |

分支 `main`；Root Directory / Base Path 留空。

> `package.json` 里已备好 `start` / `serve` / `build`（`build` 是空操作，只为兼容会自动跑 `npm run build` 的平台），并带 `package-lock.json`，`npm ci` 也能装。

---

## 二、环境变量

```
UUID=71e7497a-c7b8-4eb4-81b1-ff1bf82d2b3a
PORT=3000
SUB_PATH=9eaabc76
AUTO_ACCESS=false
```

| 变量 | 说明 |
|---|---|
| `UUID` | 节点凭据，建议换一个新的。**不填会退回到代码里的公开默认值 `5efabea4-…`，那是公开可见的，等于谁都能连** |
| `PORT` | 不填默认 3000；平台若注入 `PORT`，以平台为准，Project 的 Port 栏要和它一致 |
| `SUB_PATH` | 订阅路径，现在是 `https://<DOMAIN>/9eaabc76`；不填默认 `sub` |
| `DOMAIN`（可选） | **可以完全不填**：程序会按请求的 `X-Forwarded-Host` / `Host` 头自动补，并把 `X-Forwarded-Proto: https` 判定为 TLS:443。要写就写裸域名，不带 `https://` |
| `AUTO_ACCESS` | 必须 `false`。设 `true` 会向第三方保活站 `oooo.serv00.net` 上报域名 |
| `WSPATH`（可选） | 节点路径，默认 = UUID 前 8 位（示例 `71e7497a`） |
| `NAME`（可选） | 订阅里显示的节点名前缀 |

---

## 三、验证顺序（四条）

0. **`GET /healthz` → `200 ok`**：不依赖任何变量、不查外网，先看它，通了说明进程和端口没问题。
1. 运行日志有两行：`Server is running on port 3000` 与 `[env] PORT=… UUID=前8位… DOMAIN=… WSPATH=… SUB_PATH=…`——`[env]` 那行一眼看出哪个变量没进去（UUID 只打前 8 位与长度）。
2. `curl -s https://<DOMAIN>/9eaabc76` 返回 200，base64 解码后含
   `vless://…@<DOMAIN>:443?…security=tls&…type=ws&…path=%2F71e7497a`。
3. WS 升级：
   ```
   curl -i -N https://<DOMAIN>/71e7497a \
     -H "Connection: Upgrade" -H "Upgrade: websocket" \
     -H "Sec-WebSocket-Version: 13" -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ=="
   ```
   期待 `HTTP/1.1 101 Switching Protocols`。
4. 客户端导入订阅，连上后 `curl -x socks5://127.0.0.1:7891 https://ipinfo.io/ip`，出口 IP 在 Hetzner 段（`138.199.x` / `65.108.x` / `91.107.x` / `116.203.x`）。

---

## 四、日志 → 病因 → 修法

| 日志里看到 | 病因 | 修法 |
|---|---|---|
| `Cannot find module 'ws'` / `npm ERR!` / `ETARGET` / `403` | 依赖没装上：无 lockfile、registry 被限、网络断 | 仓库已带 `package-lock.json`；Build 改成 `npm install --no-audit --no-fund`，再不行换 `npm ci` |
| `EADDRINUSE` | 端口被占，通常 `PORT` 变量和 Project 的 Port 栏不是一个值 | 删 `PORT` 变量让平台注入，或把两处统一成 3000 |
| `listen EACCES` | 用了 1024 以下端口 | 用 3000 |
| `SyntaxError` / `Unexpected token` / `??=` 报错 | Node 版本过低 | 仓库已写 `engines.node >=18`；Project 里选 Node 18/20/22 |
| `Missing script: "build"` | 平台会跑 `npm run build` | 已内置空的 `build` 脚本，无需处理 |
| `Killed` / 构建超时 / `heap out of memory` | 256 MiB 打满（npm 安装峰值最容易撞） | Build 改 `npm install --omit=dev --no-audit --no-fund`；仍撞就上 Builder $5（512 MiB） |

---

## 五、客户端要用的地址

```
节点入口   wss://<DOMAIN>/71e7497a
订阅       https://<DOMAIN>/9eaabc76
健康检查   https://<DOMAIN>/healthz
```

订阅内容同时给出 vless / trojan / ss 三种写法，任选其一导入 mihomo、sing-box、v2rayN、小火箭。

---

## 六、注意事项

- 仓库不放任何 token、cookie、私钥。代码里的默认 UUID 是**公开值**，务必用项目变量覆盖。
- 不要开 `AUTO_ACCESS`，不要填 `NEZHA_*`（探针），本部署不需要。
- 免费档 0.25 vCPU / 256 MiB，程序常驻约 55–60 MB；个人低流量够用，别跑大并发。
- 许可证：GPL-3.0，来源 `eooce/node-ws`；本仓库改动见 `git log`（变量默认值、`/healthz`、启动自检日志、Host 回退、`build` 脚本、lockfile）。
