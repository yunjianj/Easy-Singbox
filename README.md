# easy-singbox

面向 Linux 服务器的 **sing-box 一键部署脚本**。

## 一键安装

以普通用户执行以下任一命令，脚本会自动请求管理员权限（通过 `sudo` 输入当前用户密码；没有 `sudo` 时尝试 `su` 输入 root 密码），然后下载并进入安装主页面。无需在 `sudo` 后使用进程替换：

```bash
bash <(wget -qO- https://raw.githubusercontent.com/yunjianj/Easy-Singbox/main/sb.sh)
```

或（使用 curl）：

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/yunjianj/Easy-Singbox/main/sb.sh)
```

> 默认使用 GitHub raw 官方域名（避免第三方 CDN 缓存被投毒）。若拉取缓慢可改用 jsDelivr 镜像（仅引导下载，安装后自更新同样默认走官方源）：
> `bash <(wget -qO- https://cdn.jsdelivr.net/gh/yunjianj/Easy-Singbox@main/sb.sh)`

也可先克隆再安装（已装 git 时）：

```bash
git clone https://github.com/yunjianj/Easy-Singbox.git && cd Easy-Singbox && bash install.sh
```

> 安装后脚本本体存放于 `/usr/local/share/easy-singbox`，管理命令 `sb` 软链到 `/usr/local/bin/sb`。卸载请另执行仓库内 `uninstall.sh`。

- **强制 TLS（SOCKS5 除外）**：AnyTLS / Hysteria2 / TUIC v5 共享同一份真实证书，`tls.enabled` 均为 `true`，**不支持无证书模式、不支持手动上传证书**。**SOCKS5 例外（v1.4.0 起）**：sing-box 官方 socks inbound 不支持 TLS 字段，属明文协议——仅在明确选择启用时生成，默认强认证并显著告警。
- **协议自选（v1.4.0 起）**：安装/变更时用字母编号选择启用哪些协议（如 `bc` = 仅 Hysteria2 + TUIC），未选中的不生成 inbound 与节点。
- **不生成订阅链接**：安装完成后直接在终端打印已启用协议的节点 URI，并写入 `/etc/sing-box/nodes.txt`（权限 600）。
- **证书自动申请**：通过 acme.sh 向 Let's Encrypt 自动签发，支持 HTTP-01 与 DNS-01(Cloudflare) 两种验证方式。

## 支持系统

- Debian 11/12、Ubuntu 20.04/22.04/24.04 等 systemd 发行版（x86_64 / aarch64）
- **Arch Linux**（systemd，启用 `extra` 仓库）
- **Alpine Linux 3.19+**（OpenRC init，v1.2.0 起支持，x86_64 / aarch64；容器环境内的 Alpine 不支持，因容器通常不运行 init 系统）
- 防火墙**不做任何自动配置**，端口由用户自行放行（v1.6.0 起；HTTP-01 签发期临时放行 80 除外）。诊断功能会只读探测 `ufw → firewalld → iptables` 后端并展示现状

## 依赖

脚本仅依赖 `curl` + `bash` + 常见 coreutils。其余工具在安装时自动安装：

> **依赖分级（v1.3.2 起）**：`curl` / `openssl` 为**必需**（缺失会中止安装）；`ss`（iproute2）与 `iptables`/`nftables` 为**可选**，缺失只降级不阻断——
> `ss` 缺失时端口监听校验自动改用 `/proc/net` 直读回退（零依赖），`iptables` 缺失时端口跳跃不启用。
> Alpine 3.21+ 的 `ss` 位于独立子包 `iproute2-ss`，脚本会自动补装；手动安装可用 `apk add iproute2 iproute2-ss`。

- `sing-box`（Arch Linux 由 pacman 安装和校验。其他系统从 GitHub Releases 下载，下载后比对 GitHub Release API 官方 digest（SHA256））
- **内核基线**：本脚本适配 sing-box **1.14.x**（`SB_VER_BASE=1.14`），所有协议使用这一基线的配置语法。其他系统的选项 7 会升级至基线的最新补丁。
- `acme.sh`（证书申请，先落盘校验 shebang 再执行，不再 `curl | sh` 盲执行）
- `ncurses`（可选，提供 `tput` 彩色输出；缺失时静默降级为无色，不影响功能。Alpine 上安装：`apk add ncurses`）
- **Arch Linux**：首次安装前请执行 `sudo pacman -Syu`。脚本通过 pacman 安装 `sing-box` 和缺少的依赖，包括 `curl`、`openssl`、`iproute2`、`iptables`、`acme.sh`、`socat` 和 `cronie`。已有 easy-singbox 安装的旧内核可通过选项 1 迁移，保留节点配置和证书。

## 协议（安装/变更时可自选）

| 编号 | 协议 | 传输 | 凭证 | 说明 |
| --- | --- | --- | --- | --- |
| a | AnyTLS (TCP) | TCP | password | 抗探测，需服务端默认 padding，强制 TLS |
| b | Hysteria2 (QUIC) | UDP | password | 可选 salamander obfs，强制 TLS |
| c | TUIC v5 (QUIC) | UDP | uuid + password | 双字段，强制 TLS |
| d | SOCKS5 | TCP | user + password | **明文（官方无 TLS 字段）**，默认随机认证；仅 TCP 可用——其 UDP ASSOCIATE 走内核随机分配的临时端口，需放行整个临时端口范围才能穿透云安全组，不推荐 |

- AnyTLS / Hysteria2 / TUIC 共用同一份 TLS 证书，由证书模块统一签发到 `/etc/sing-box/ssl/`。
- 输入编号组合即可启用部分协议（如 `bc` 仅启用 Hysteria2 + TUIC）；SOCKS5 是唯一不受强制 TLS 约束的协议，启用前会显著告警，默认生成随机用户名/密码，留空即关闭认证（**等同开放代理，不推荐**）。

## 两种证书模式

1. **HTTP-01**：域名 A 记录指向本机 IP，签发阶段需 80 端口空闲。脚本在签发前临时放行 80、完成后回收。
2. **DNS-01 (Cloudflare)**：填入 Cloudflare API Token（需 `Zone:DNS:Edit` 权限），无需 80 端口。Token 持久化于 `/etc/sing-box/.cf.env`（权限 600）以便续期。

证书续期由 acme.sh 自带 cron 负责，续期后执行 `systemctl reload sing-box`。

**证书复用与重签**：
- 卸载时若保留 acme.sh 账户，重装同一域名会**自动复用**既有有效证书（不再重复签发、不报错）；换域名或无有效证书时才真正发起签发。
- 需要**强制重新签发**（如怀疑证书被吊销、想更换密钥）时，用主页面选项 3「变更证书配置」→ 1「一键重签」。脚本沿用当前域名和 acme.sh 记录的验证方式，DNS-01 自动读取已保存的 Cloudflare Token。若记录缺失或需要更换 Token，选 2「手动配置」。

## 端口与防火墙（v1.6.0 起完全自管）

**本脚本不再自动修改任何防火墙规则**，安装/变更时只会打印一份「需自行放行」的端口清单，请对照配置云安全组与本机防火墙：

| 协议 | 需放行 |
| --- | --- |
| AnyTLS | TCP `<端口>` |
| Hysteria2 | UDP `<端口>`；若启用端口跳跃，另需整段放行跳跃段（如 `50001-51000`） |
| TUIC v5 | UDP `<端口>` |
| SOCKS5 | 仅 TCP `<端口>`（其 UDP ASSOCIATE 走内核随机临时端口，非本端口） |

两点务必注意：

- **本机防火墙与云安全组是两套独立机制**，两边都要放行才生效。常见「本机能连、客户端超时」就是只配了一边。
- 若启用防火墙，**务必先放行 22/SSH**，否则远程操作会把自己锁在门外。不需要防火墙的用户可用主菜单 `[11] 一键关闭防火墙`（会开放所有端口，含 SSH）。

HTTP-01 证书签发期脚本会临时放行 80 并在签发结束后自动收回，这是唯一保留的自动改规则动作。

默认随机高位端口（49152–65535，避让 Hy2 跳跃段），可在「变更代理配置」中逐个自定义。

Hysteria2 的可选增强（salamander obfs / 端口跳跃）**不在安装流程中询问**，安装后通过主菜单 `[2] 变更代理配置` 设置（只有启用 Hysteria2 时才会出现这两项提示）。

## 使用

```bash
# 首次运行（进入统一主页面）
bash install.sh

# 安装后，任意位置输入管理命令
sb
```

主页面菜单：

```
==============================================================
      easy-singbox  管理面板  v1.6.9
--------------------------------------------------------------
 系统      : Debian 12 (Bookworm) x86_64
 指令集    : amd64 (AES-NI: 支持)
 虚拟化    : KVM
 BBR       : 已开启 (bbr)
 IP / 地区 :
             IPv4 1.2.3.4  |  中国/香港 / HKBN
             IPv6 2001:db8::1  |  日本/东京 / 某ISP
 Sing-Box  : 已运行  v1.14.0  (2 协议在线)
             [内核 1.14.x 已达标]
 脚本版本  : v1.6.9  [已是最新]
--------------------------------------------------------------
 [1] 一键安装 / 卸载 Sing-Box
 [2] 变更代理配置      (协议 / 端口 / 凭证)
 [3] 变更证书配置      (一键重签 / 手动配置)
 [4] 启动 Sing-Box
 [5] 停止 Sing-Box
 [6] 重启 / 查看节点
 [7] 升级内核版本        (适配 sing-box 1.14.x，升到最新补丁)
 [8] 更新脚本            (当前 v1.6.9)
 [9] 诊断与日志        (排查节点不通，生成可发送的报告)
 [10] BBR + FQ 拥塞控制  (一键启用 / 禁用，独立于 sing-box)
 [11] 一键关闭防火墙      (开放所有端口；本脚本不再自动配置防火墙)
 [0] 退出
==============================================================
```

## 排查节点不通

选项 `[9]` 提供一键诊断，把定位问题所需的信息一次性收集齐（凭证自动脱敏，可直接复制发送）：

```bash
sb            # 选 [9] → [1] 生成完整诊断报告
sb debug      # 等效的命令行入口，报告同时写入 /etc/sing-box/diag.log
sb log        # 直接查看最近 200 行服务日志
```

报告包含 13 个小节：系统/内核环境（含 `bindv6only`）、服务状态、`journalctl` 日志、`sing-box check` 结果、状态文件端口、**端口监听实况**、本机自连测试（IPv4/回环分别验证）、防火墙规则、端口跳跃 REDIRECT 规则、证书有效期与 SAN、`singbox` 用户可读性、域名解析与出口 IP、脱敏后的 `config.json`，最后附「自动结论」小节依据以上信息直接给出最可能原因与下一步。

判读要点：

| 客户端现象 | 含义 | 看报告哪一节 |
| --- | --- | --- |
| `connection refused`（主动拒绝，收到 RST） | 包已到达机器，但**端口无监听** | 第 6 节端口监听实况、第 3 节服务日志 |
| 连接超时（无响应） | 包被丢弃，通常是**防火墙/云安全组**未放行 | 第 8 节防火墙规则 + 云厂商安全组 |
| TLS 握手失败 / 证书错误 | 证书或 SNI 不匹配 | 第 10 节证书、第 11 节域名解析 |

若需更详细日志，选 `[9] → [3]` 把 sing-box 日志级别切到 `debug`，复现问题后再生成一次报告。

## 节点导入方式

安装完成（或选「查看节点」）后，终端显示已启用协议的 URI，并写入 `/etc/sing-box/nodes.txt`。

- **Hysteria2 / TUIC**：直接复制 URI 导入客户端。
- **Hysteria2 端口跳跃**：若启用了跳跃段，URI 会携带 `mport=段`（如 `50001-51000`），客户端将向该 UDP 范围随机跳变发包。需在**云安全组/上游防火墙放行整个 UDP 范围**，否则 Hy2 会超时连不上（本机无需放行该段，由 REDIRECT 自动转发到基础端口）。

  ⚠️ **跳跃规则是非持久的内核状态**（iptables/nftables 规则重启即失，且 1Panel / Docker / firewalld 改写规则表时会被清掉），而 `.state` 里的 `HOP_HY2` 与节点 URI 的 `mport` 仍在 —— 此时服务端「端口监听 + 自连」全绿，客户端却必然超时。执行 `sb` 选项 **4（启动）** 或 **6（重启）** 即可重建；选项 9 诊断的第 6/9/13 节会明确指出该状态。
- **AnyTLS**：部分 GUI 客户端尚不识别 `anytls://`，此时终端会额外输出该节点的 sing-box outbound JSON 片段，可手动粘贴导入。
- **SOCKS5**：`socks5://user:pass@host:port`（带认证）或 `socks5://host:port`（未设认证）。终端会额外输出 sing-box outbound JSON 兜底。
- **严禁订阅链接**：脚本不会输出任何 `http(s)://.../sub` 形式的订阅地址。

## 卸载与更新

- **卸载**：主页面选项 1（已安装时变为卸载），或独立执行 `bash uninstall.sh`。会二次确认是否一并删除证书目录与 acme.sh 账户。
- **升级内核（选项 7）**：Arch Linux 上会提示运行 `sudo pacman -Syu`，更新后可选 6 重启服务。其他系统的选项 7 自动下载该大版本最新补丁，下载前备份当前二进制（`/usr/local/bin/sing-box.bak`），失败可手动恢复。下载的二进制强制比对 GitHub Release API 的官方 asset digest（sha256；该 release 本身不附带 `checksums.sha256`），校验失败打印期望/实际哈希并拒绝安装。升级成功后按基线语法重建存量配置并刷新节点。
- **更新脚本**：选项 8，从 GitHub raw 官方源（`sb` 顶部 `SB_UPDATE_BASE`）拉取最新代码，保留本机 `/etc/sing-box/config.json` 与证书。覆盖本地前会先用 `cmp -s` 列出所有变更文件并要求确认，拒绝则本地不被改动。
- **版本自检**：主面板标题与「脚本版本」行显示当前版本（`sb` 内 `SB_SCRIPT_VERSION` 常量），并自动对比仓库根 `VERSION` 文件——已最新显示绿色 `[已是最新]`，有新版本显示红色 `[发现新版本 vX，可执行选项 8 更新]`，检测失败（网络受限）显示黄色 `[远程版本未知]`。检测结果本地缓存 10 分钟，不会拖慢菜单。发布新版本时请同步修改 `SB_SCRIPT_VERSION` 与 `VERSION` 文件。

## 安全设计

**供应链完整性（v1.1.2）**

- **sing-box 二进制**：Arch Linux 由 pacman 验证软件包。其他系统每次下载（安装/切换内核版本）都会比对 **GitHub Release API 官方 asset digest（sha256）**——GitHub 为每个资产签发的 digest 无法伪造，比"与二进制同 release 的 checksums 文件"更强（sing-box 官方也未附带该文件）。校验失败打印期望/实际 SHA256 并拒绝安装、清理临时文件；API 不可用或缺失 `sha256sum`/`shasum` 时显著警告并要求显式确认，绝不静默跳过。
- **脚本自更新**：更新源固定为 GitHub raw 官方域名（`SB_UPDATE_BASE`），覆盖本地前列出变更文件并要求确认；拒绝则本地不被改动。
- **acme.sh 安装**：不再 `curl | sh` 盲执行，改为 git clone 官方仓库或下载官方 master 单文件，先落盘、校验非空与 shebang，再本地执行；兜底 `get.acme.sh` 同样先落盘校验并要求确认。
- **引导脚本 sb.sh**：解压后校验 `install.sh` shebang 及 `sb`/`lib/*.sh` 齐套，不完整即中止。

**最小权限（v1.1.2）**

- **精确授权**：服务以 `singbox` 系统用户降权运行，仅 `config.json` 与证书两文件（`ssl/fullchain.pem`、`ssl/privkey.pem`）授予 `singbox`；`.state`、`nodes.txt`、`.cf.env`（Cloudflare Token）、`diag.log` 一律保持 `root:root 600`，即使进程沦陷也不泄漏 DNS 编辑权与全部节点凭证。旧版本被 `chown -R` 污染的存量文件在安装/重签时会自动纠回。
- **umask 077**：脚本内敏感文件从创建起即为 600，无 644 暴露窗口。
- **systemd 加固**：单元删除多余的 `AmbientCapabilities=CAP_NET_BIND_SERVICE`，增加 `NoNewPrivileges=true`、`ProtectSystem=strict`、`ReadOnlyPaths=/etc/sing-box`、`ProtectHome=true`、`PrivateTmp=true`。OpenRC（Alpine）下等价实现：`supervise-daemon` 崩溃自动重启（`respawn_max=0`）、`rc_ulimit="-n 100000"`、`checkpath` 限权日志目录。

**双 init 支持（v1.2.0）**

- 新增 `lib/init.sh` init 系统探测层：自动识别 systemd / OpenRC，服务管理（启停/状态/自启/日志）全部按 init 系统适配。Debian/Ubuntu 走 systemd，Alpine 走 OpenRC（`rc-service` / `rc-update`）。
- OpenRC 下日志写入 `/var/log/sing-box/sing-box.log`，`sb log` / 诊断报告 / 安装提示均已适配；`reload` 语义等价 `restart`（sing-box 不支持 SIGHUP 热重载）。

## BBR + FQ 拥塞控制

主页面选项 `[10]` 或命令行 `sb bbr` 可一键启用 / 禁用 BBR 拥塞控制 + FQ 队列纪律。

- **独立于 sing-box 安装**：不随一键安装自动开启，需用户手动选择。
- **一键启用**：运行时立即生效，并持久化到 `/etc/sysctl.d/99-easy-singbox-bbr.conf`（重启后保持）。
- **一键禁用**：恢复内核默认（cubic + pfifo_fast），移除持久化文件。
- **内核要求**：BBR 需内核 >= 4.9，FQ 默认队列纪律需 >= 4.13。
- **sysctl 文件独立**：BBR 使用独立的 `99-easy-singbox-bbr.conf`，与双栈配置 `99-easy-singbox.conf` 分离，互不覆写；运行时仅用 `sysctl -w`，不会重放全量配置干扰 Docker 的 `ip_forward`。

BBR 对 Hysteria2 / TUIC (QUIC) 和 AnyTLS (TCP) 流量均有显著加速效果，尤其在高延迟 / 跨境链路上。

## 已知限制

- **AnyTLS 客户端兼容性**：部分客户端不识别 `anytls://` URI，需使用 outbound JSON 兜底导入（见上）。
- **SOCKS5 明文（v1.4.0 起）**：sing-box 官方 socks inbound **不支持 TLS**，为唯一不受强制 TLS 约束的协议。握手与目标地址明文可见，可能被链路识别/封锁；必须设置用户名密码，严禁无认证对外开放（等同开放代理）。启动时**仅 bind TCP**（v1.5.9 起明确，依据 sing-box 1.14 源码），故放行时只放行 TCP；其 UDP ASSOCIATE 走内核随机分配的临时高位端口，非本端口。需要 UDP 的流量请走 Hysteria2 / TUIC。仅按需启用。

- 降权运行以 `singbox` 系统用户执行；端口均为高位随机，无需 `CAP_NET_BIND_SERVICE`（systemd 单元已移除该 capability）。
- DNS-01 仅支持 Cloudflare，其他 DNS 服务商本期未实现。
- 自更新默认从 GitHub raw 官方源拉取（非 jsDelivr），网络受 GitHub 限制的区域需代理或手动更新。
- **Alpine 容器环境不支持**（OpenRC 依赖真实 PID1），仅支持 Alpine 虚拟机/物理机。

## 目录结构

```
easy-singbox/
├── install.sh          # 主入口
├── sb                  # 管理命令本体（软链到 /usr/local/bin/sb）
├── uninstall.sh        # 独立卸载入口
├── lib/
│   ├── core.sh         # 工具/系统探测/日志/颜色
│   ├── init.sh         # init 系统探测（systemd/OpenRC）
│   ├── service.sh      # 服务管理（systemd/OpenRC 双适配）+ 降权
│   ├── firewall.sh     # 防火墙：只读探测 + 80 临时放行 + 显式关闭（不自动配置）
│   ├── cert.sh         # 证书管理（acme.sh）
│   ├── config.sh       # 生成 config.json
│   ├── node.sh         # 节点 URI 生成
│   ├── port_hop.sh     # Hy2 端口跳跃 REDIRECT 规则
│   ├── bbrfq.sh        # BBR + FQ 拥塞控制管理（选项 10 / sb bbr）
│   ├── diag.sh         # 一键诊断（选项 9 / sb debug）
│   └── protocol/       # anytls / hysteria2 / tuic / socks 片段
├── templates/config.json.tpl
├── AGENTS.md           # 开发约定（协议适配约定、代码组织）
├── README.md
└── TESTING.md
```
