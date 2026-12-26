# 网络拓扑搭建与连通性验证实验

计科个人实践：使用 Cisco Packet Tracer 搭建双网段拓扑、完成路由器与终端配置，并通过实测结果分析跨网段转发过程与相关安全风险。

## 内容

- 2911 路由器双接口配置、终端静态 IP 与默认网关
- `show ip interface brief` / `show ip route` / `ping` 实测验证
- ARP 解析、直连路由与 TTL 变化分析，以及首包超时原因
- 安全观察：ARP 欺骗、明文传输、访问控制缺失
- 真实流量抓包数据的脱敏说明

## 目录

- `report.md` —— 完整实验报告
- `images/` —— 拓扑图、配置输出、ping 结果截图
- `lab.pkt` —— Cisco Packet Tracer 拓扑文件（可直接打开复现）

## 环境

Cisco Packet Tracer（中文界面）、Windows；实验地址使用私有网段 `192.168.1.0/24` 与 `192.168.2.0/24`。

## 说明

本机 Wireshark 抓包涉及真实网络流量，可能包含账号口令、Cookie / Token 与内网信息，出于隐私与脱敏考虑未纳入本仓库；详见报告第 6 节。
