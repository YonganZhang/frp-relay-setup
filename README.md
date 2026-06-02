# FRP 加密中转架构（香港中转机）

> 本仓库为**脱敏说明文档**，用于向协作方介绍当前 FRP 中转架构、接入方式与可靠性最佳实践。
> 🔒 所有 token / secretKey / 密码 / 公网 IP 均已用占位符替换，真实凭证通过私密渠道单独提供。

---

## 1. 这是什么

一套基于 [frp](https://github.com/fatedier/frp) (v0.61.1) 的 **STCP 加密中转**，
用一台有公网 IP 的腾讯云**香港中转机**（运行 `frps`），把 NAT/校园网内网后面的机器
（无公网入口的 PolyU 服务器）安全地暴露出来，供外部访问 SSH / VNC / HTTP 服务。

**核心设计原则：公网零暴露 SSH 端口**。早期用 TCP 模式直接把内网 SSH 映射到公网端口，
被持续爆破（触发 `sshd MaxStartups`）。现已全面切换为 **STCP**——公网上扫不到任何
SSH 端口，只有持有 `secretKey` 的访问方（visitor）才能建立隧道。

---

## 2. 架构拓扑

```
                    [ 香港中转机 / 公网 IP ]
                        frps (bindPort 7000)
                              ▲   ▲
            STCP 加密隧道      │   │      STCP 加密隧道
        ┌─────────────────────┘   └─────────────────────┐
        │ (被访问方 frpc 反连)              (访问方 frpc visitor) │
        │                                                │
 [ 内网机器 / PolyU ]                              [ 外部客户端 / 笔记本 / 手机 ]
   frpc 注册 proxy:                                  frpc 注册 visitor:
   - SSH  (127.0.0.1:22)                             监听本地 127.0.0.1:6122
   - VNC  (127.0.0.1:5901)                              → ssh 到此端口即进内网机
   - HTTP 服务 (多个 web app)
```

- **被访问方（proxy）**：内网机器上的 frpc，把本地服务（SSH/VNC/HTTP）反向注册到 frps。
- **访问方（visitor）**：外部客户端上的 frpc，凭 `secretKey` 在本地开一个监听端口，
  流量经 frps 盲中转（frps 看不到明文）到内网机器。
- **frps 只做加密盲转发**：不解密 STCP 流量，仅靠 `secretKey` 配对撮合两端。

---

## 3. 当前运行的代理（脱敏清单）

| 名称 | 类型 | 后端 | 用途 |
|---|---|---|---|
| `polyu_hk_ssh` | stcp | 内网 127.0.0.1:22 | 内网机 SSH 加密隧道 |
| `polyu_hk_vnc` | stcp | 内网 127.0.0.1:5901 | 内网机 VNC 加密隧道 |
| `laptop_sshd` | stcp | 笔记本 127.0.0.1:2222 | 反向通道：内网机推文件到笔记本 |
| `*_http` × N | http | 内网各 web app 端口 | 多个 web 服务经 vhost 出公网（自定义域名） |

> HTTP 类代理走另一台中转机（北京备线）的 vhost；本仓库聚焦香港机的 STCP SSH/VNC 主链路。

---

## 4. frps 服务端（香港中转机）

- 二进制：`frps` v0.61.1，systemd 服务（已 enable）
- 配置：`/etc/frp/frps.toml`
- 监听：`bindPort = 7000`（frpc 接入）；管理面板 `7500`（仅本地）
- 安全组：**只开 TCP 7000**（frpc 接入）+ 22（SSH）。STCP 改造后无需开放任何业务端口段。

最小化 frps 配置见 [`examples/frps.toml.example`](examples/frps.toml.example)。

---

## 5. 如何接入（最新推荐配置）

### 5.1 暴露一个内网服务（被访问方 / proxy）

在内网机器上跑 frpc，配置见 [`examples/frpc-proxy.toml.example`](examples/frpc-proxy.toml.example)。
关键：`type = "stcp"` + 与访问方一致的 `secretKey`。

### 5.2 访问一个内网服务（访问方 / visitor）

在外部客户端跑 frpc visitor，配置见 [`examples/frpc-visitor.toml.example`](examples/frpc-visitor.toml.example)。
启动后本地 `127.0.0.1:<bindPort>` 即代表内网服务，例如：

```bash
ssh -p 6122 user@127.0.0.1   # 经隧道直达内网机 SSH
```

### 5.3 🔑 可靠性必加参数（跨境链路重点）

跨境网络（香港 ↔ 内地/校园网）偶发丢包，**默认配置会周期性断连甚至永久退出**。
以下参数是 2026-06-02 一次断网故障复盘后定下的**标准接入模板**，每个 frpc 都应加：

```toml
loginFailExit = false                 # 关键：首次连不上不退出，持续重连（默认 true 会直接进程自杀）
transport.heartbeatInterval = 10      # 心跳更勤（默认 30），跨境丢包冗余
transport.heartbeatTimeout  = 180     # 客户端容忍更久（须 > frps 端 heartbeatTimeout）
transport.tcpMux = true               # TCP 多路复用（须与 frps 端一致）
transport.poolCount = 5               # 预建连接，重连秒级
transport.dialServerKeepalive = 7200  # 长连接保活
```

> **故障教训**：frp 默认 `loginFailExit = true`，意味着 frpc 启动那一刻若网络抖动，
> 进程会**直接退出且不重试**，隧道从此死掉无人守。设为 `false` 后，瞬时断网只会触发重连。

---

## 6. 故障排查速查

| 症状 | 排查 | 处理 |
|---|---|---|
| 访问方连不上（connection reset） | 查 frps 面板该 proxy 是否 `online` | offline → 被访问方 frpc 挂了，重启它 |
| frps 面板 proxy 长时间 offline | 内网机 `pgrep -af frpc` 看进程是否存活 | 不在 → 重启 frpc（见下） |
| proxy 频繁 `heartbeat timeout` 重连 | 该 frpc 缺跨境心跳参数 | 加 §5.3 参数 |
| 重启机器后隧道不通 | frpc 没自启 | 配 `@reboot` crontab 或 systemd |

**手动重启 frpc（需脱离 SSH 会话存活）**：

```bash
cd <frpc 目录> && setsid bash -c 'exec frpc -c <config>.toml >> /tmp/frpc.log 2>&1' </dev/null &
```

> 注意：直接 `nohup frpc ... &` 在某些 ssh 非交互会话下仍会被 SIGHUP 杀掉，用 `setsid` 更稳。
> 改配置后先 `frpc verify -c <config>.toml` 校验语法，再重启，避免起不来。

---

## 7. 安全注意事项

- `secretKey` / `token` 是隧道唯一凭证，**绝不进公开仓库**，仅经私密渠道传递。
- frps 管理面板（7500）只监听 `127.0.0.1`，不对公网开放。
- STCP 模式下公网无任何 SSH 端口可被扫描——这是相比 TCP 模式的核心安全收益。
- 定期检查中转机安全组，只保留 frpc 接入端口（7000）+ 必要管理端口。

---

*文档版本：2026-06-02 · 基于一次跨境断连故障复盘整理*
