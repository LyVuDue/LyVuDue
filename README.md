### Lý Vũ Duệ

Information Technology undergraduate focusing on **Network Security, Blue Team / SOC, and DevSecOps** at **HCMUTE** (Ho Chi Minh City, Vietnam).

- Portfolio: **[lyvudue.github.io](https://lyvudue.github.io)**
- Resume (1-Page ATS PDF): **[Tiếng Việt](https://lyvudue.github.io/CV-LyVuDue-VI.pdf)** · **[English](https://lyvudue.github.io/CV-LyVuDue-EN.pdf)**
- Contact: **[lyvudue@gmail.com](mailto:lyvudue@gmail.com)**

---

#### Security Engineering Projects (Zero-Dependency Node.js · Automated CI)

| Project | Domain | Core Capabilities | CI |
|---|---|---|---|
| **[RedBlue-Lab](https://github.com/LyVuDue/RedBlue-Lab)** | Purple Team / AppSec | Dual-mode DMZ sandbox (`vulnerable` vs `hardened`) automating an 11-stage attack chain (CEH Web/SSH, JWT `alg: none`, Cloud Metadata SSRF `169.254.169.254`), HTTP Packet Inspector & MITRE Navigator v4.5 export | [![CI](https://github.com/LyVuDue/RedBlue-Lab/actions/workflows/ci.yml/badge.svg)](https://github.com/LyVuDue/RedBlue-Lab/actions/workflows/ci.yml) |
| **[NetAudit](https://github.com/LyVuDue/NetAudit)** | Network Security | Stateful Cisco IOS/IOS-XE `running-config` auditor across 21 CIS & NIST 800-53 controls; detects Orphaned ACLs & ACL Rule Shadowing, supports multi-device Fleet Audit & turnkey `.ios` hardening scripts | [![CI](https://github.com/LyVuDue/NetAudit/actions/workflows/ci.yml/badge.svg)](https://github.com/LyVuDue/NetAudit/actions/workflows/ci.yml) |
| **[SentinelLog](https://github.com/LyVuDue/SentinelLog)** | SOC / Mini-SIEM | Dual-stack IPv4/IPv6 Nginx/Apache & OpenSSH `auth.log` threat engine with Sigma-style YAML rules (Log4Shell, Cloud SSRF), 60s sliding time-window correlation, MITRE Navigator export & `iptables`/`ufw`/`nginx` blocklists | [![CI](https://github.com/LyVuDue/SentinelLog/actions/workflows/ci.yml/badge.svg)](https://github.com/LyVuDue/SentinelLog/actions/workflows/ci.yml) |
| **[SecretShield](https://github.com/LyVuDue/SecretShield)** | DevSecOps | Scans working trees, `git diff --cached`, and deleted commits in `git log -p` via 15 regexes + Shannon Entropy (`>= 3.85`); automated Git `pre-commit` hook installer, SHA-256 baseline fingerprinting & SARIF 2.1.0 | [![CI](https://github.com/LyVuDue/SecretShield/actions/workflows/secretshield.yml/badge.svg)](https://github.com/LyVuDue/SecretShield/actions/workflows/secretshield.yml) |
| **[GuardFolder](https://github.com/LyVuDue/GuardFolder)** | FIM / DFIR | SHA-256 File Integrity Monitor with HMAC-SHA256 signed baselines (`timingSafeEqual`), tamper-evident SHA-256 hash-chained DFIR audit log, 1-click Canary ransomware tripwire, `fs.watch` & Telegram Bot alerts | [![CI](https://github.com/LyVuDue/GuardFolder/actions/workflows/ci.yml/badge.svg)](https://github.com/LyVuDue/GuardFolder/actions/workflows/ci.yml) |

#### Technical Focus
- **Network Security:** Cisco IOS/IOS-XE, VLAN/802.1Q, LACP EtherChannel, Inter-VLAN Routing, Static NAT/PAT, Extended ACLs, Port Security, DHCP Snooping, Wireshark.
- **Blue Team & DevSecOps:** Log Threat Hunting, Sigma & MITRE ATT&CK Mapping, CIS Benchmark Hardening, File Integrity Monitoring, GitHub Actions CI/CD, SARIF 2.1.0, Linux (Ubuntu/Kali), Node.js, Python.
