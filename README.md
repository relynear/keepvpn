# KeepVPN — 企业级零信任内网专网与安全接入平台

> **替代传统 OpenVPN 的下一代开源内网安全接入方案**：基于 WireGuard 内核隧道、应用端口级微隔离、物理硬件指纹（UUID + MAC）绑定与全链路 IP 欺骗溯源阻断，**完全开源免费，支持企业自有服务器全栈独立私有化部署**。

![KeepVPN 版本](https://img.shields.io/badge/Version-v1.0.1-2563eb?style=flat-square)
![Backend](https://img.shields.io/badge/Backend-Go%201.25+-00ADD8?style=flat-square&logo=go)
![Frontend](https://img.shields.io/badge/Frontend-Vue%203%20%2B%20TS-4FC08D?style=flat-square&logo=vue.js)
![Client](https://img.shields.io/badge/Client-Wails%20v2-DF0000?style=flat-square)
![Deploy](https://img.shields.io/badge/Deploy-Docker%20Compose-2496ED?style=flat-square&logo=docker)
![License](https://img.shields.io/badge/Cost-100%25%20%E5%BC%80%E6%BA%90%E5%85%8D%E8%B4%B9-10b981?style=flat-square)

---

## 📖 目录

- [一、产品特点与核心能力](#一产品特点与核心能力)
- [二、产品实景展示](#二产品实景展示)
- [三、技术架构](#三技术架构)
- [四、安全机制与企业级防护](#四安全机制与企业级防护)
- [五、Docker Compose 一键部署](#五docker-compose-一键部署)
- [六、开源与免费使用声明](#六开源与免费使用声明)

---

## 一、产品特点与核心能力

传统 VPN（如 OpenVPN / PPTP / L2TP）往往只负责“把网络连上”，一旦接入就相当于敞开整个内网，且面临配置繁琐、账号外借难以追责、用户态加解密性能瓶颈等问题。**KeepVPN** 专为现代企业研发与安全合规团队打造，具备以下核心特点：

1. **应用与端口级微隔离（拒绝内网裸奔）**
   - 告别“连上即通全内网”的粗放模式，支持按研发、核心数据、运维中台划分受控资产组，精细控制指定人员/部门对特定 `IP:端口`（HTTPS / SSH / 连续 IP 段）的放行或一键阻断。
   - 内置 TCP Handshake、Multi-Port Probe 与 ICMP 延迟探针监测，以及影子资产测绘发现池。
2. **一机一指纹硬件准入（防账号外借）**
   - 每台接入端均提取并绑定物理电脑硬件芯片 `UUID` + 物理 `MAC` 地址 + 固定专属内网 VIP，配合 TOTP 动态口令（MFA），即使配置文件或密码外泄，陌生设备也无法接入。
3. **全链路溯源与威胁阻断（防 IP 欺骗与越权）**
   - 网关实时核验数据包来源真实性，自动识别并秒级阻断 `IP Spoofing`（源 IP 伪造发包）与越权扫描。
   - 每一条告警日志精准归因到**员工姓名、工号、所属部门、硬件 UUID、MAC 与目的资产**，支持一键踢出与终端拉黑。
4. **WireGuard 内核级高性能数据面**
   - 基于现代化 WireGuard 内核隧道引擎构建（`kvpn-tun0`），彻底摆脱传统 OpenVPN 用户态加解密瓶颈，低延迟、低功耗、笔记本盒盖休眠唤醒秒级重连。
   - 支持多地域边缘网关纳管、实时吞吐监控与一键「排空维护」平滑切流。
5. **`.keepvpn` 单一专属证书体系**
   - 抛弃繁琐的 `CA / crt / key / ovpn` 多文件手工拼装，控制台直接签发 Curve25519 单人专属独享 `.keepvpn` 凭证，员工导入即连；员工离职或设备遗失时支持一键吊销。
6. **企业组织架构与三方身份源集成**
   - 原生支持 **Windows Active Directory (LDAP/Kerberos)、飞书、企业微信、钉钉** 组织架构同步，配备通信端点一键调试功能，按真实部门树批量下发授权。
7. **极简跨平台桌面客户端**
   - 覆盖 **Windows**（内置 Wintun 虚拟网卡驱动）、**macOS**（Apple Silicon M1–M4 与 Intel 双架构 + 钥匙串保护）及 **Linux**（静态无依赖二进制 + Systemd / Headless 守护运行）。
   - 支持**智能内网分流**：仅企业受控内网资产走加密隧道，日常外网流量走本地宽带高速直连。

---

## 二、产品实景展示

### 后端演示demo
http://openvpn.12345168.xyz:18899/
admin
admin123

注：数据会定期清理，演示只做演示查看不要提交无效数据

### 1. 资源微隔离与探针健康监控
按业务线划分受控资产，实时统计放行与策略拦截次数，内置端口探针与影子资产发现：
![资源微隔离管控](images/1.webp)

### 2. 威胁溯源事件中心与 IP 欺骗阻断
全链路审计越权访问与 IP 欺骗行为，精确锁定责任人与物理设备，一键闭环止损：
![威胁溯源事件中心](images/6.webp)

### 3. 物理终端资产台账（UUID + MAC 绑定）
完整纳管员工授信终端的硬件指纹、内网 VIP 与在线状态，支持异常设备一键拉黑隔离：
![物理终端资产台账](images/3.webp)

### 4. WireGuard 边缘网关集群监控
实时监控各边缘网关的在线隧道容量、上下行吞吐流速与 CPU/内存负载，支持排空维护：
![WireGuard 集群网关](images/4.webp)

### 5. `.keepvpn` 专属证书颁发与并发管控
基于 Curve25519 签发单人专属独享证书，直观查看并发设备详情并支持即时吊销：
![证书管理](images/5.webp)

### 6. 企业多级组织架构与 MFA 二次验证
按集团/子部门树形检索成员，掌握身份源渠道、绑定终端数与 TOTP 二次验证状态：
![企业组织与人员管控](images/2.webp)

### 7. 主流办公身份源接入与通信联调
支持 Windows AD、飞书、企业微信、钉钉四大通道，独立开关与即时调试：
![三方身份源集成](images/7.webp)

### 8. 极简跨平台桌面客户端
开箱即用的员工终端入口，支持一键启停隧道、智能分流、节点延迟切换与受控资产地址一键复制：

<p align="center">
  <img src="images/kehuduan1.webp" alt="KeepVPN 零信任安全客户端" width="360" />
</p>

---

## 三、技术架构

KeepVPN 采用前后端分离与控制面/数据面解耦的现代化架构设计，兼顾高并发性能与企业级可维护性：

```mermaid
flowchart TD
    UserClient["跨平台桌面客户端<br/>(Wails v2 + Vue 3 + Go 1.25 / WireGuard)"] -->|"认证 / 配置下发 / 心跳 (HTTPS)"| NginxProxy
    AdminBrowser["管理员浏览器"] -->|"HTTPS / WebSocket"| NginxProxy

    subgraph DockerCluster ["服务端独立私有化集群 (Docker Compose)"]
        NginxProxy["keepvpn-frontend<br/>(Nginx + Vue 3 + Ant Design Vue)"] -->|"/api/ 反向代理 & WS 透传"| GoServer["keepvpn-server<br/>(Go 1.25 + Gin + GORM + Zap)"]
        GoServer -->|"元数据 / 审计日志 / 策略持久化"| Postgres[("PostgreSQL 18")]
        GoServer -->|"会话状态 / 限流 / 网关实时心跳"| Redis[("Redis 8.2.2")]
    end

    UserClient <-->|"kvpn-tun0 WireGuard 内核加密隧道"| EdgeGateway["WireGuard 边缘网关节点<br/>(微隔离转发 / 防 IP 欺骗审计)"]
    EdgeGateway -->|"受控应用与端口放行"| InternalNet["企业内部受控资产<br/>(GitLab / DB / ERP / SSH)"]
```

| 层级 | 核心技术栈 | 职责说明 |
| :--- | :--- | :--- |
| **控制面后端 (`server`)** | **Go 1.25+**、Gin、GORM、Zap 结构化日志、JWT | 负责组织同步、证书签发、微隔离策略下发、终端指纹校验与威胁告警审计 |
| **数据持久化与缓存** | **PostgreSQL 18**、**Redis 8.2.2** | 分别承担关系型配置/审计日志持久化存储与高频网关节点心跳、限流计数缓存 |
| **管理控制台 (`frontend`)** | **Vue 3** (Composition API + TypeScript)、Ant Design Vue、Pinia、Vite | 企业级零信任管理后台，Nginx 静态托管并代理后端 API 与 WebSocket 实时推送 |
| **桌面客户端 (`client`)** | **Wails v2**、Vue 3、Go 1.25、Wintun / 内核 TUN | 轻量原生跨平台客户端，完成硬件指纹采集、证书导入、WireGuard 隧道与智能分流 |

---

## 四、安全机制与企业级防护

针对企业远程办公与内网接入过程中最核心的安全风险，KeepVPN 在设计层面构建了五重纵深防御体系：

1. **防凭证泄露与账号外借**：
   - 客户端接入强制校验物理设备硬件指纹（芯片 `UUID` + `MAC` 地址）并可叠加 `TOTP` 动态验证码（MFA）。即使员工将 `.keepvpn` 凭证或密码转交他人，非授信设备在接入关口即被直接拦截。
2. **防内网横向渗透（最小权限原则）**：
   - 实施严格的应用与端口级微隔离。员工只能访问被显式授权的内部资产及指定端口，未授权服务器与端口对终端完全隐身不可达，彻底杜绝单台终端沦陷波及整个内网。
3. **防源地址伪造与流量欺骗（Anti-IP Spoofing）**：
   - 网关数据面严格绑定用户身份与固定内网 VIP，实时核验隧道内数据包源地址合法性；一旦检测到伪造发包或越权探测，立即触发秒级阻断并上报威胁事件中心。
4. **传输加密与现代密码学防护**：
   - 控制面 API 全链路支持 HTTPS/TLS 加密，挂载全局防暴力破解限流（`LoginBruteForceLimit`）、CORS 校验与 JWT 鉴权；数据面使用 WireGuard + Curve25519 现代加密套件，兼顾前向安全性与高吞吐。
5. **敏感配置零硬编码与数据主权可控**：
   - 所有数据库密码、Redis 密钥与 `JWT_SECRET` 均支持通过 `.env` 环境变量注入；全栈完全私有化部署在企业内部，**所有业务数据、证书私钥与审计日志 100% 留存企业自有服务器**，无任何外部云控回传依赖。

---

## 五、Docker Compose 一键部署

项目根目录已提供标准的生产级 `docker-compose.yml` 与前后端多阶段构建 `Dockerfile`，并**针对中国大陆网络环境内置了全链路加速**（阿里云 Alpine 软件源、`goproxy.cn`、`npmmirror` 镜像源），可快速在 Linux 服务器上一键拉起完整集群。

### 1. 环境要求
- 安装 **Docker** 与 **Docker Compose**（`docker compose version`）
- 宿主机建议配置国内 Docker 镜像加速器（详见根目录 `DEPLOY.md`）

### 2. 部署步骤

```bash
# 1. 克隆仓库并进入项目根目录
git clone https://github.com/relynear/keepvpn.git
cd keepvpn

# 2. 复制环境变量模板（生产环境请务必修改其中的数据库密码与 JWT_SECRET）
cp .env.example .env
vim .env

# 3. 一键构建并后台启动全部服务 (PostgreSQL 18 + Redis 8.2.2 + Go 后端 + Nginx 前端)
docker compose up -d

# 4. 查看集群容器健康状态
docker compose ps
```

正常启动后，4 个核心容器状态如下：
- `keepvpn-postgres` (`healthy`)
- `keepvpn-redis` (`healthy`)
- `keepvpn-server` (`healthy`)
- `keepvpn-frontend` (`Up`)

### 3. 访问与验证

- **Web 管理控制台**：浏览器访问 `http://<服务器IP>:8899`（端口可在 `.env` 中通过 `FRONTEND_PORT` 自定义）
  - 默认管理员账号：`admin`
  - 默认初始密码：`admin123456`（**首次登录后请立即修改密码**）
- **后端健康探针**：访问 `http://<服务器IP>:8080/ping` 或 `http://<服务器IP>:8080/api/v1/ping` 验证服务连通性。

> 更多生产运维命令（日志查看、数据库一键备份、国内镜像加速配置）请查阅项目根目录下的 `DEPLOY.md`。

---

## 六、开源与免费使用声明

KeepVPN 坚持**完全开源、永久免费使用**的理念：

- ✅ **零商业捆绑**：无外部云控授权依赖，不设 30 天试用期或倒计时限制。
- ✅ **无规模限制**：不按员工账号数、终端设备数或边缘网关并发节点数收取任何授权费用。
- ✅ **全栈自主可控**：支持企业自由部署至自有物理机、虚拟机或私有云中，欢迎企业团队使用、二次开发与社区共建。
