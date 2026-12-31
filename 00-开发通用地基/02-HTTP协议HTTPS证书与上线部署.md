# 02 - HTTP 协议、HTTPS 证书与上线部署

> 所属模块：[00-开发通用地基](../README.md#00-开发通用地基) ｜ 上一篇：[01-计算机网络底层直觉与分层全景](./01-计算机网络底层直觉与分层全景.md) ｜ 下一篇：[03-终端命令行与密钥安全底线](./03-终端命令行与密钥安全底线.md)

打通了底层 IP、路由、TCP 和代理之后，我们来到开发者每天接触最密集的**应用层核心世界**：域名解析 DNS、HTTP/1.1 到 HTTP/3 协议演进、HTTPS 证书信任链、浏览器跨域与实时通信，以及如何把写好的代码通过 Docker 和 CI/CD 稳健交付到公网。

---

## 一、域名与 DNS：输入网址后第一步发生了什么？

浏览器不认识 `api.example.com`，发包前必须通过 **DNS（Domain Name System）** 把域名翻译成 IP。解析遵循**就近缓存优先、逐级向上查询**机制：浏览器缓存 → 操作系统 `hosts` → 递归 DNS（路由器/运营商/`1.1.1.1`）→ 根域 → 顶级域（`.com`）→ 权威域名服务器，并按 `TTL` 秒数缓存结果。

### 上线配置域名必懂的 5 种 DNS 记录

| 记录类型 | 工程用途 | 典型示例 |
| :--- | :--- | :--- |
| **`A`** | 将域名直接指向一个 **IPv4 地址** | `api.example.com` → `203.0.113.10` |
| **`AAAA`** | 将域名指向一个 **IPv6 地址** | `api.example.com` → `2001:db8::1` |
| **`CNAME`** | 域名别名，指向**另一个域名**（托管平台与 CDN 最常用） | `www.example.com` → `cname.hosting.example.com` |
| **`TXT`** | 存放纯文本记录，用于**域名所有权校验**与邮件反垃圾（SPF/DKIM） | 签发免费 HTTPS 证书或绑定平台时的验证串 |
| **`MX`** | 指定接收该域名电子邮件的邮件服务器地址 | 绑定企业邮箱必配 |

```bash
# 查询域名解析结果与生效的 TTL 缓存秒数
dig api.example.com A +noall +answer

# 指定公共 DNS（如 1.1.1.1）绕开本地运营商旧缓存，验证新改的解析是否已生效
dig @1.1.1.1 api.example.com CNAME +short

# Windows / macOS / Linux 通用的基础查询命令
nslookup api.example.com
```

---

## 二、HTTP 协议演进、报文结构与 `curl` 实战

### 1. HTTP/1.1 → HTTP/2 → HTTP/3 为什么不断升级？

- **HTTP/1.1**：明文文本报文，支持 `Keep-Alive` 复用连接，但在同一条 TCP 连接上请求必须**排队一问一答**（应用层队头阻塞），浏览器被迫同时开 6 条 TCP 连接并行拉图。
- **HTTP/2**：改为**二进制分帧 + 多路复用**——一条 TCP 连接上可以同时交错并发几十个请求，彻底消除 HTTP 层排队，还加入了头部压缩（HPACK）。但它底层仍跑在 TCP 上，一旦网络丢包仍会触发 TCP 层队头阻塞。
- **HTTP/3（QUIC）**：底层直接抛弃 TCP 改跑 **UDP + 内置 TLS 1.3**，实现更快的建连速度、独立数据流互不阻塞，以及手机从 Wi-Fi 切到 5G 时**不断连平滑迁移**。

### 2. HTTP 请求报文、方法与高频状态码速查

一条标准 HTTP 请求由四部分组成：请求行（方法 + 路径）、请求头、空行、请求体。

```http
POST /api/v1/orders HTTP/1.1
Host: api.example.com
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json

{"itemId": "book-01", "quantity": 2}
```

| 类别 | 高频项 | 工程准确语义 | 排错第一反应 |
| :--- | :--- | :--- | :--- |
| **请求方法** | `GET` / `POST` / `PUT` / `PATCH` / `DELETE` | 查询 / 新增 / 全量替换 / 局部更新 / 删除 | `GET` 不应修改服务端状态；敏感信息不要拼在 URL 参数里 |
| **2xx 成功** | `200 OK`、`201 Created`、`204 No Content` | 返回结果 / 资源创建成功 / 成功且无响应体 | 业务已正常执行 |
| **3xx 重定向** | `301`（永久）、`302`（临时）、`304`（未修改） | 跳转新地址，或本地缓存依然新鲜无需重传 | `304` 是缓存命中好现象，不是错误 |
| **4xx 客户端错** | `400`、`401`、`403`、`404`、`429` | 参数错 / **未登录或凭证失效** / **已登录但无权限** / 路径不存在 / 触发限流 | 优先查前端 URL、请求头 Token 与 JSON 入参 |
| **5xx 服务端错** | `500`、`502`、`503`、`504` | 后端抛未捕获异常 / 网关连不上上游服务 / 过载 / 上游超时 | 立刻查后端错误日志、进程是否存活与数据库慢查询 |

### 3. 用 `curl` 绕开浏览器直检接口

```bash
# -i 打印响应状态行与响应头，-X 指定方法，-H 添加头，-d 传递 JSON 请求体
curl -i -X POST "https://api.example.com/api/v1/orders" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"itemId":"book-01","quantity":2}'

# 排查耗时分布：打印 DNS 解析、TCP 握手、TLS 握手与首字节返回（TTFB）各花了几秒
curl -o /dev/null -s -w "dns:%{time_namelookup}s tcp:%{time_connect}s tls:%{time_appconnect}s ttfb:%{time_starttransfer}s total:%{time_total}s\n" "https://example.com"
```

---

## 三、HTTPS 加密直觉与 TLS 证书排错

HTTP 明文传输在公网极易被中间路由窃听或篡改。**HTTPS = HTTP + TLS 加密层**，同时提供**防窃听（对称加密数据）、防篡改（完整性校验）、防冒充（CA 证书验明正身）**三大保障。

### 为什么线上经常遇到“证书报错”？

浏览器内置了一批受信任的根证书颁发机构（CA）。访问 `https://api.example.com` 时，服务器会发来自己的数字证书（包含域名、有效期、公钥与 CA 签名），并且通过 **SNI（Server Name Indication）** 扩展支持同一台服务器 IP 下托管多个不同域名的证书。

常见三大证书坑与排查命令：
1. **证书过期**：免费证书（如 Let's Encrypt）默认有效期仅 90 天，必须配好自动续期（如 Caddy 自动续期或 Certbot 定时任务）；
2. **证书链不完整**：Nginx 只配了站点证书却漏配了中间证书（应使用 `fullchain.pem`），导致部分手机或 `curl` 报 `unable to verify the first certificate`；
3. **自签名证书 / 系统时间错误**：本机系统时间差了几个月，或者用了自签证书但未加入信任根，直接触发握手拒绝。

```bash
# 用 openssl 直连检查目标域名的证书颁发者、生效域名与过期时间
openssl s_client -servername example.com -connect example.com:443 </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

---

## 四、同源策略、CORS 跨域与实时通信

### 1. CORS 是浏览器替用户执行的门禁

只要请求的**协议、域名、端口**三者有任意一项与当前页面不同，即触发跨域。携带自定义头（如 `Authorization`）或 `application/json` 时，浏览器会先发一条 `OPTIONS` 预检请求询问服务端是否放行：

```mermaid
sequenceDiagram
    participant B as 浏览器 app.example.com
    participant S as API 服务端 api.example.com

    Note over B,S: 1. 建立 HTTPS (TLS) 加密通道
    B->>S: TLS 握手与证书链校验
    S-->>B: 加密通道就绪

    Note over B,S: 2. 触发 CORS 预检请求
    B->>S: OPTIONS /api/v1/orders (携带 Origin 来源头)
    S-->>B: 204 No Content (返回 Access-Control-Allow-Origin)

    Note over B,S: 3. 预检放行后发送真实业务请求
    B->>S: POST /api/v1/orders (JSON 业务数据)
    S-->>B: 201 Created (返回订单结果)
```

**工程解法**：要么在服务端精确配置允许的源（带 Cookie/凭证时严禁配 `*`），要么用同源反向代理（如 Nginx 把 `/api` 转发给后端）从架构上彻底消除跨域。

### 2. WebSocket vs SSE 实时通信速选

- **SSE（Server-Sent Events）**：基于标准 HTTP 的**服务端单向持续推送**，天然穿透代理、自动重连，非常适合 **AI 流式打字机回复、构建日志流、实时通知**；
- **WebSocket（`ws://` / `wss://`）**：通过 HTTP Upgrade 升级为**全双工双向持久连接**，适合在线聊天室、多人协同编辑、游戏同步与高频双向硬件控制。

---

## 五、从本机开发到公网上线：Docker 与基础 CI/CD 直觉

代码在本机跑通后，要稳定交付给公网用户，还差两块核心拼图：

### 1. Docker 容器化：终结“在我电脑上好好的”

**Docker 像软件世界的标准集装箱**：把你的代码、精确版本的运行时（Node/Python/Go）和依赖库打包成不可变的**镜像（Image）**，在任何装了 Docker 的服务器上拉起**容器（Container）**，运行环境几乎完全一致。

```dockerfile
# 基于官方轻量 Node 22 镜像，锁定运行时版本
FROM node:22-alpine
WORKDIR /app
# 先拷依赖清单并安装，充分利用构建分层缓存
COPY package*.json ./
RUN npm ci --omit=dev
# 再拷业务源码，改代码时无需反复重装依赖
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

### 2. 基础 CI/CD：把重复检查与发布交给流水线

- **CI（持续集成）**：每次 `git push` 或提 PR，自动在干净环境里跑代码检查、类型检查与测试，不通过直接拦下；
- **CD（持续部署）**：主分支通过 CI 后，自动构建镜像或静态产物并发布上线。

```yaml
# .github/workflows/ci.yml 极简自动验证流水线
name: CI Check
on:
  push:
    branches: [main]
  pull_request:

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "22"
      - run: npm ci && npm run lint && npm test
```

```mermaid
flowchart LR
    DEV["本机开发 localhost:3000"] -->|"临时演示"| TUN["内网穿透隧道"]
    DEV -->|"git push"| GIT["代码托管仓库"]
    GIT -->|"触发流水线"| CI["CI/CD 自动测试与构建"]
    CI -->|"打包标准镜像"| IMG["Docker 容器镜像"]
    IMG -->|"自动发布"| SRV["公网服务器 / 云平台 (配 HTTPS 证书)"]
    USER["公网用户浏览器"] -->|"DNS 解析域名"| DNS["DNS 域名系统"]
    USER -->|"HTTPS 访问"| SRV
    USER -->|"临时联调访问"| TUN
```

---

## 本章速查小结

1. **DNS 与协议**：上线常用 `A`/`CNAME`/`TXT` 记录，改完不生效先用 `dig @1.1.1.1` 排除本地缓存；HTTP/2 多路复用、HTTP/3 用 QUIC 摆脱 TCP 队头阻塞。
2. **排查两板斧**：先看状态码分 4xx/5xx，再用 `curl -i` 与 `openssl s_client` 绕开浏览器定位接口和证书链根因。
3. **交付护城河**：CORS 靠服务端放行或同源反代解决；用 Docker 固化运行环境，用最小 CI 流水线守住合入质量。

---

> 返回目录：[总导航 README](../README.md) ｜ 上一篇：[01-计算机网络底层直觉与分层全景](./01-计算机网络底层直觉与分层全景.md) ｜ 下一篇：[03-终端命令行与密钥安全底线](./03-终端命令行与密钥安全底线.md)
