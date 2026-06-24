
# Wazuh-SIEM-lab
# 🛡️ Home SOC Lab — Wazuh SIEM on Ubuntu Server

> Built from scratch in one day. Real alerts. Real compliance mapping. No pre-built environment.

---

## 📌 Project Overview

This project documents the end-to-end setup of a home Security Operations Center (SOC) lab using **Wazuh 4.8.2** — an open-source SIEM platform used by real security teams worldwide.

The goal was to build a functional detection environment that mirrors what analysts work with in professional SOC roles, and to connect technical detections to compliance frameworks like **GDPR**, **PCI DSS**, and **MITRE ATT&CK**.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────┐
│           Windows 11 Host               │
│         (Dell i7, 16GB RAM)             │
│                                         │
│  ┌─────────────────────────────────┐    │
│  │     VirtualBox VM               │    │
│  │                                 │    │
│  │   Ubuntu Server 26.04 LTS       │    │
│  │   Wazuh Manager  ←──────────────┼────┼── Wazuh Agent
│  │   Wazuh Indexer                 │    │   (Windows-Host)
│  │   Wazuh Dashboard               │    │
│  │   IP: 192.168.1.10              │    │
│  └─────────────────────────────────┘    │
│                                         │
│  Dashboard: https://192.168.1.10        │
└─────────────────────────────────────────┘
```

**Network:** Bridged Adapter (VM gets real network IP)
**Communication:** Wazuh Agent on Windows → Wazuh Manager on Ubuntu via port 1514

---

## 🛠️ Tools & Technologies

| Component | Tool | Version |
|---|---|---|
| SIEM Platform | Wazuh | 4.8.2 |
| Server OS | Ubuntu Server | 26.04 LTS |
| Virtualization | Oracle VirtualBox | Latest |
| Monitored Endpoint | Windows 11 Home | 10.0.26200 |
| Threat Framework | MITRE ATT&CK | — |
| Compliance | GDPR, PCI DSS, CIS Benchmarks | — |

---

## ⚙️ Setup Steps

### 1. Virtual Machine Setup
- Downloaded Ubuntu Server 26.04 LTS ISO
- Created VM in VirtualBox: 4096MB RAM, 2 CPUs, 50GB disk
- Configured Bridged Adapter networking for direct host communication

### 2. Wazuh Installation
- Downloaded official Wazuh installer script
- Ran all-in-one installation (Manager + Indexer + Dashboard)
- Used `--ignore-check` flag for Ubuntu 26.04 compatibility
- Reset admin credentials using the Wazuh passwords tool

### 3. Windows Agent Deployment
- Installed Wazuh Agent 4.8.2 on Windows 11 host
- Configured agent to connect to VM IP (192.168.1.10) on port 1514
- Started WazuhSvc Windows service
- Verified active connection in dashboard

---

## 📊 Results

### Agent Status
![Endpoints Dashboard](screenshots/endpoints-agent.png)
- **1 Active Agent:** Windows-Host (001)
- **OS:** Microsoft Windows 11 Home Single Language
- **Agent Coverage:** 100%
- **Registration:** Jun 23, 2026

### Threat Detection
![Threat Hunting Events](screenshots/threat-hunting-events.png)
- **402 total security events** collected within 24 hours
- **Alert categories detected:**
  - SCA (Security Configuration Assessment)
  - OSSEC system events
  - Authentication success/failure
  - Windows security events

### MITRE ATT&CK Mapping
![MITRE ATT&CK and Compliance](screenshots/mitre-compliance.png)

Wazuh automatically mapped detected events to MITRE ATT&CK tactics:

| Tactic | Count |
|---|---|
| Defense Evasion | 2 |
| Initial Access | 1 |
| Persistence | 1 |
| Privilege Escalation | 1 |

### Compliance Mapping (PCI DSS)
| Control | Events |
|---|---|
| 2.2 | 397 |
| 2.2.5 | 53 |
| 4.1 | 44 |
| 10.6.1 | 24 |
| 7.1 | 24 |

---

## 🔍 Key Finding — CIS Benchmark + GDPR

The most significant detection was the **CIS Microsoft Windows 11 Enterprise Benchmark scan** (Rule 19004, Level 7):

- Windows 11 machine scored **less than 50%** on CIS security benchmarks
- This finding was automatically mapped to **GDPR Article IV.35.7.d** (Data Protection Impact Assessment requirements)
- This demonstrates how a single technical misconfiguration creates a **regulatory compliance obligation**

This is the core of SOC + GRC work — connecting technical detection to business risk and regulatory requirements.

---

## 🧠 What I Learned

**Technical:**
- SIEM architecture — how managers, indexers, and agents communicate
- VirtualBox networking — NAT vs Bridged adapter behavior
- Linux server administration — package installation, service management, network configuration
- Wazuh rule structure — how rule IDs, levels, and groups work

**Security concepts:**
- How endpoint agents collect and forward logs
- How SCA (Security Configuration Assessment) works against CIS benchmarks
- How MITRE ATT&CK tactics map to real system events
- How compliance frameworks (GDPR, PCI DSS) connect to technical controls

**SOC analyst skills:**
- Alert triage — understanding rule levels and severity
- Event correlation — connecting multiple events to a pattern
- Compliance reporting — mapping findings to regulatory requirements

---

## 🔜 Next Steps

- [ ] Write custom Wazuh detection rules for specific attack scenarios
- [ ] Simulate brute force attacks and verify detection
- [ ] Enable File Integrity Monitoring (FIM) on critical directories
- [ ] Set up email/Slack alerting for high-severity events
- [ ] Add a second Linux endpoint as monitored agent
- [ ] Document incident response playbook for top 3 alert types

---

## 📁 Repository Structure

```
wazuh-siem-lab/
├── README.md              ← This file
├── screenshots/
│   ├── endpoints-agent.png
│   ├── threat-hunting-events.png
│   └── mitre-compliance.png
└── custom-rules/          ← Coming soon
    └── local_rules.xml
```

---

## 🔗 Related Projects

- [GRC Risk Assessment — FinTech Case Study](#) *(Coming soon)*
- [Incident Response Plan + GDPR Compliance](#) *(Coming soon)*

---

*Built by Kashish Kundu — Cybersecurity student targeting SOC and GRC roles*
*[LinkedIn](https://www.linkedin.com/in/kashish-kundu-407629400/) · [GitHub](https://github.com/kanekisfav)*
