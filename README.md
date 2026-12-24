# 陈俊宇 / RicardoMLu777

湘潭大学网络空间安全，2027 届。

平时写点和安全、AI Agent 有关的东西。仓库不多，但能跑的都尽量把测试和 CI 配齐了。

## 在做的

**[secagent](https://github.com/RicardoMLu777/secagent)** — 把 nmap、httpx、sqlmap、ffuf 封成 MCP Server，让模型自己规划、调工具、出报告。

写着写着发现，花时间最多的其实不是扫描，是怎么管住它：哪些工具能直接跑，哪些要人点头，目标不在白名单里怎么办，解析出来的域名指向内网又怎么办。所以 `policy.py` 最后写得比扫描逻辑还长。

中途自己审自己，揪出两个洞——scope 白名单能被后缀域名绕过、nmap 的 target 以 `-` 开头会变成 nmap 自己的参数。都修了，补了测试，过程记在 CHANGELOG 里。

**[netioc](https://github.com/RicardoMLu777/netioc)** — 从 pcap 里抠 IOC 的小工具，取 DNS 域名、HTTP Host/URI、TLS SNI 和外部 IP。纯标准库，没依赖。

起因是做流量分析的作业，装 scapy 或者 tshark 都太重。输出里会单独列出来跳过了多少个包、为什么跳过——不想让「没解析」看起来像「没问题」。

毕业设计在做医疗编码（ICD-10 到 DRG）的映射系统，答辩之后开源。

## 在用的

Python 为主，后端写过 Java / Spring Boot。安全工具常用 Burp Suite、nmap、sqlmap、Wireshark。Rust 在学。

## 联系

- 邮箱：822210782@qq.com
- 找 2027 届的实习或校招，应用安全、安全研发、AI 安全都可以

---

仓库里的工具只在自己有权限的目标上用。
