# 网络拓扑搭建与连通性验证实验报告

> 计算机科学与技术专业个人实践 · Cisco Packet Tracer
> 本报告基于实际完成的拓扑、配置与验证结果撰写。涉及本机真实流量的抓包数据因隐私考虑未纳入公开内容，说明见第 6 节。

---

## 1. 实验目的与环境

**目的**

- 在 Cisco Packet Tracer 中搭建跨网段的小型网络，完成路由器接口与终端 IP 配置
- 验证跨网段连通性，并结合实测结果理解 ARP 解析、直连路由与 ICMP 转发过程
- 从安全角度分析该拓扑中的风险点及对应防护思路

**环境**

| 项 | 内容 |
|---|---|
| 软件 | Cisco Packet Tracer（中文界面） |
| 设备 | 2911 路由器 R1 ×1、PC-PT 终端 PC0 / PC1 ×2 |
| 线缆 | 铜直通线（Copper Straight-Through）×2 |
| 系统 | Windows |
| 模式 | Realtime |

**产物**：`lab.pkt`（可复现拓扑文件）、`images/`（拓扑、配置输出、ping 结果截图）

---

## 2. 拓扑与 IP 规划

![实验拓扑](images/拓扑.png)

```
PC0 (192.168.1.10/24) ── Gig0/0 (192.168.1.1) ┌──────┐ Gig0/1 (192.168.2.1) ── PC1 (192.168.2.10/24)
                                                │  R1  │
                                                └──────┘
```

| 设备 | 接口 | IP 地址 | 子网掩码 | 默认网关 |
|---|---|---|---|---|
| PC0 | FastEthernet0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| R1 | GigabitEthernet0/0 | 192.168.1.1 | 255.255.255.0 | — |
| R1 | GigabitEthernet0/1 | 192.168.2.1 | 255.255.255.0 | — |
| PC1 | FastEthernet0 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |

PC0 与 PC1 分属不同 IP 网段，必须经 R1 三层转发才能通信。两个网段都是 R1 的**直连网段**，路由表自动生成直连路由，因此无需配置静态路由或动态路由协议。

---

## 3. 关键配置

### 3.1 终端 IP

PC0 → `Desktop` → `IP Configuration` → 选择 `Static`，填入 `192.168.1.10` / `255.255.255.0` / 网关 `192.168.1.1`；PC1 同理填 `192.168.2.10` / `255.255.255.0` / `192.168.2.1`。输入即生效。

> 网关漏填是跨网段 ping 不通最常见的原因，两台终端都需配置。

### 3.2 路由器

单击 R1 → `CLI`，对 `Would you like to enter the initial configuration dialog? [yes/no]:` 输入 `no`，随后：

```
enable
configure terminal
interface gigabitEthernet 0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit
interface gigabitEthernet 0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
exit
end
write memory
```

- `enable` 进入特权模式（`Router#`），`configure terminal` 进入全局配置（`Router(config)#`），`interface ...` 进入接口配置（`Router(config-if)#`）
- `no shutdown` 开启被默认关闭的物理接口，配置后系统返回：

```
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up
```

两个接口的链路指示灯由红变绿，物理层与协议层均为 up。`write memory` 将 running-config 保存到 startup-config，返回 `[OK]`。

> 实际输入时使用了 IOS 命令简写与 Tab 补全（如 `interface giga`、`ip ad`、`show ip int brief`、`show ip ro`），完整过程见 `images/show.png`。

---

## 4. 连通性验证

### 4.1 路由器侧

![配置与路由输出](images/show.png)

`show ip interface brief`：

| Interface | IP-Address | Method | Status | Protocol |
|---|---|---|---|---|
| GigabitEthernet0/0 | 192.168.1.1 | manual | up | up |
| GigabitEthernet0/1 | 192.168.2.1 | manual | up | up |
| Vlan1 | unassigned | unset | administratively down | down |

`show ip route` 显示 `Gateway of last resort is not set`，并有：

- `C 192.168.1.0/24 is directly connected, GigabitEthernet0/0`
- `C 192.168.2.0/24 is directly connected, GigabitEthernet0/1`
- 以及对应的 `L` 本地主机路由（/32）

即两个目的网段均可通过直连路由直接查表转发，无需配置默认路由。

### 4.2 终端侧

PC0 → `Desktop` → `Command Prompt` → 执行 `ping 192.168.2.10`

![ping 结果](images/ping.png)

```
Pinging 192.168.2.10 with 32 bytes of data:
Request timed out.
Reply from 192.168.2.10: bytes=32 time<1ms TTL=127
Reply from 192.168.2.10: bytes=32 time<1ms TTL=127
Reply from 192.168.2.10: bytes=32 time<1ms TTL=127

Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)
```

**结果分析**

- **首包超时**：PC0 首次与该目的网段通信时，需先通过 ARP 获取网关 `192.168.1.1` 的 MAC 地址；解析期间第一个 ICMP 请求超时，属正常现象，再次 ping 即可全通。
- **TTL = 127**：Windows 主机发出的 IP 包初始 TTL 通常为 128，经 R1 一跳三层转发后减 1，与「经一台路由器跨网段转发」的拓扑一致，可作为转发路径的实测佐证。
- **25% loss**：仅由首包 ARP 解析造成，后三个包全部 `time<1ms` 正常返回，链路稳定。

---

## 5. 协议过程分析

> 本节为基于实测连通性结果与协议原理的分析，**未使用本机 Wireshark 抓包数据**，原因见第 6 节。

**ARP 解析与网关的作用**
PC0 判断目的地址 `192.168.2.10` 与自身 `192.168.1.10` 不在同一网段后，不会直接 ARP 请求目的主机，而是请求**默认网关 `192.168.1.1` 的 MAC 地址**：先以广播发送 `Who has 192.168.1.1? Tell 192.168.1.10`，网关单播应答 `192.168.1.1 is at <MAC>`。随后 PC0 把 ICMP 包封装进以网关 MAC 为目的的以太网帧交给 R1；R1 解封装后查直连路由，从 Gig0/1 转发，并在该侧完成对 PC1 的 ARP 解析。首包超时正是这一过程耗时的体现。

**ICMP 与直连路由**
`ping` 使用 ICMP Echo Request（Type 8）/ Echo Reply（Type 0），通过序号与往返时间判断可达性与时延。`show ip route` 中两条 `C` 直连路由说明 R1 无需任何静态/动态路由配置即可在两个网段间转发，这也是本拓扑能 ping 通的关键。

**TCP 三次握手（原理层面）**
若在该链路上建立 TCP 连接，应为 SYN（Seq=x）→ SYN,ACK（Seq=y, Ack=x+1）→ ACK（Ack=y+1），Ack 为「期望收到的下一字节序号」故为 x+1。本次实验未采集该部分报文，故仅作原理说明，不附抓包截图。

---

## 6. 关于抓包数据未公开的说明

Wireshark 采集的是**本机真实网络流量**，其中可能包含账号口令、Cookie / Token、内网地址与设备标识等敏感信息。出于隐私保护与数据脱敏考虑，本次未将本机抓包文件（`.pcapng`）及对应截图写入报告或公开仓库。

报告与截图仅使用 Packet Tracer 实验环境中的私有地址（`192.168.1.0/24`、`192.168.2.0/24`）和实验设备名，不含真实公网 IP、真实 MAC 或个人账号信息。

如需补充流量分析，应在隔离的实验网段内抓包，并用显示过滤器配合 `File → Export Specified Packets → Displayed`（仅导出显示分组）生成脱敏文件后再公开。

---

## 7. 安全观察

- **ARP 欺骗风险**：ARP 无认证、无状态校验，攻击者可伪造应答把网关 MAC 指向自己，形成中间人；对应防护为静态 ARP 绑定、交换机 DHCP Snooping / DAI。第 4.2 节的首包超时也侧面反映了主机对 ARP 应答的依赖。
- **明文传输风险**：HTTP、Telnet 等明文协议在链路上可被直接读取，应改用 HTTPS/TLS、SSH。
- **缺少访问控制**：本拓扑中 R1 未配置任何 ACL，两个网段可完全互访；实际网络应通过 ACL、安全组或微分段做最小权限隔离。这一点也是云上网络安全组（Security Group）设计的基本出发点。

---

## 8. 结论与收获

本次实验完成了双网段拓扑搭建、终端与路由器接口配置、连通性验证与结果分析，并用 `show ip interface brief`、`show ip route` 与 `ping` 的实测输出相互印证了直连路由转发与 ARP 解析过程。过程中明确了「跨网段先解析网关 MAC」这一关键机制，并从 ARP 欺骗、明文传输、访问控制三个角度梳理了小型网络的安全风险。

同时在数据公开环节意识到：真实流量抓包必须先做脱敏处理，不能直接上传公开仓库——这本身也是网络安全实践中需要养成的习惯。
