# nodews-node

shiper 云端 app 用的 WS 节点程序。代码来自 [`eooce/node-ws`](https://github.com/eooce/node-ws)（GPL-3.0），本仓库只做两件事：保留 `index.js` 原文、把 `package.json` 调整成 `engines.node >= 18` + `npm start`。

> 只有 Node 环境，不下载任何二进制、不 exec 子进程、不碰 docker。
> 明文协议：vless / trojan / shadowsocks，全部走 **WS + TLS**。

---

## 一、shiper 建 Project 时照抄的四栏

| 栏位 | 填这个 |
|---|---|
| Framework | `Node.js` |
| Build Command | `npm install` |
| Start Command | `node index.js` |
| Port | `3000` |

分支选 `main`，其它（Root Directory / Base Path）留空。

---

## 二、环境变量（原样粘贴）

```
UUID=71e7497a-c7b8-4eb4-81b1-ff1bf82d2b3a
DOMAIN=<project>.shiper.app
PORT=3000
SUB_PATH=9eaabc76
AUTO_ACCESS=false
```

| 变量 | 说明 |
|---|---|
| `UUID` | 节点凭据。想换号就换一个 UUID 重新部署 |
| `DOMAIN` | **建完 Project 后 shiper 给的那个域名**，不要写 `https://`，不要带斜杠 |
| `PORT` | 固定 3000，必须和上面四栏里的 Port 一致 |
| `SUB_PATH` | 订阅路径，现在就是 `https://DOMAIN/9eaabc76` |
| `AUTO_ACCESS` | 必须 `false`。设 `true` 会向第三方保活站 `oooo.serv00.net` 上报你的域名 |
| `WSPATH`（可选） | 节点路径，默认 = UUID 前 8 位，即 `71e7497a` |
| `NAME`（可选） | 订阅里显示的节点名前缀 |

---

## 三、部署完怎么确认通了（四条，从上往下做）

1. **进程起来了**：Deployment 状态 `deployed`，运行日志里有一行 `Server is running on port 3000`。
2. **订阅能取**：`curl -s https://<DOMAIN>/9eaabc76` 返回 200，内容是 base64；解码后应含
   `vless://71e7497a-…@<DOMAIN>:443?…&security=tls&…&type=ws&…&path=%2F71e7497a`。
3. **WS 升级放行**（关键一条，决定能不能当节点用）：
   ```
   curl -i -N https://<DOMAIN>/71e7497a \
     -H "Connection: Upgrade" -H "Upgrade: websocket" \
     -H "Sec-WebSocket-Version: 13" -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ=="
   ```
   期待响应 `HTTP/1.1 101 Switching Protocols`。回 `200`/`426` 说明前面的反代没放行 Upgrade，节点用不了。
4. **出口对**：客户端导入订阅、连上后执行
   `curl -x socks5://127.0.0.1:7891 https://ipinfo.io/ip`
   出口 IP 应落在 Hetzner 段（常见 `138.199.x` / `65.108.x` / `91.107.x` / `116.203.x`），而不是本机出口。

---

## 四、客户端要用的两个地址

```
节点入口   wss://<DOMAIN>/71e7497a
订阅       https://<DOMAIN>/9eaabc76
```

订阅内容同时给出 vless / trojan / ss 三种写法，任选其一导入 mihomo、sing-box、v2rayN、小火箭。

---

## 五、注意事项

- 本仓库不放任何 token、cookie、私钥。`UUID` 是节点凭据而非账号密钥；如果仓库被公开抓取滥用，改 `UUID` 重新部署即可作废旧的。
- 不要开 `AUTO_ACCESS`，不要装哪吒探针（`NEZHA_*` 变量留空），这套只需要最小依赖。
- 免费档是 0.25 vCPU / 256 MiB，程序常驻约 55–60 MB 内存；个人低流量够用，别拿它跑大并发。
- 许可证：GPL-3.0，来源 `eooce/node-ws`，修改仅限 `package.json`。
