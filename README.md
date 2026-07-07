# SIEM Lab Environment

A hands-on Wazuh-based Security Information and Event Management (SIEM) lab environment for learning SOC operations. This lab simulates real-world security monitoring by ingesting attack logs from Kali Linux, tuning detection rules to reduce false positives, and practicing incident response.

## Objective

Build practical SOC skills by:
- Deploying Wazuh as a centralized SIEM platform
- Generating realistic security events and attack traffic
- Tuning detection rules to distinguish true positives from false positives
- Implementing proper logging and alerting workflows

## Lab Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Monitoring Network                       │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────────┐         ┌──────────────────┐           │
│  │   Wazuh Server   │◄────┐   │  Kali Linux      │           │
│  │  (Manager)       │     └───┤  (Attacker)      │           │
│  │  - Parser        │         │  - Attack Tools  │           │
│  │  - Decoder       │         │  - Log Gen       │           │
│  │  - Rules         │         └──────────────────┘           │
│  │  - Alerts        │                                         │
│  └──────────────────┘         ┌──────────────────┐           │
│         ▲                     │  Windows Server  │           │
│         │                     │  (AD + Target)   │           │
│         └─────────────────────┤  - Event Logs    │           │
│                               │  - Sysmon        │           │
│                               └──────────────────┘           │
│                                                               │
│                    ┌──────────────────┐                      │
│                    │  Ubuntu/Linux    │                      │
│                    │  (Target Host)   │                      │
│                    │  - Syslog        │                      │
│                    │  - Auditd        │                      │
│                    └──────────────────┘                      │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

## Recommended VM Configuration

### Minimum Setup (3 VMs)
1. **Wazuh Manager** (Ubuntu/CentOS, 4GB RAM, 2 vCPU)
   - Central SIEM server
   - Receives and processes all logs
   - Generates alerts

2. **Windows Server + Active Directory** (Windows Server 2019/2022, 4GB RAM, 2 vCPU)
   - Active Directory domain controller
   - Domain-joined targets
   - Rich Windows Event Logs + Sysmon
   - Demonstrates enterprise environment

3. **Kali Linux** (4GB RAM, 2 vCPU)
   - Attack platform for generating traffic
   - Tools: Metasploit, hashcat, web attack tools, brute force utilities
   - Sends malicious traffic to Windows/Linux targets

### Recommended Extended Setup (5 VMs)
Add for more realistic SOC experience:

4. **Ubuntu/Linux Target** (2GB RAM, 1 vCPU)
   - Additional log source
   - Auditd + syslog monitoring
   - Simulates mixed infrastructure (Windows + Linux)

5. **Windows 10 Workstation** (2GB RAM, 2 vCPU)
   - AD-joined client
   - User activity logs
   - Endpoint attack scenarios

**Total Resources for Extended Lab:** ~18GB RAM, allowing all VMs to run simultaneously

## Why Active Directory?

Yes, absolutely setup AD. Here's why:

- **Enterprise realism** — Most SOCs monitor AD-joined networks
- **Rich event logs** — Logon events, group policy changes, privilege escalation attempts
- **Attack scenarios** — Kerberoasting, Pass-the-Hash, lateral movement, privilege escalation
- **Wazuh integrations** — Better log correlation and rules specifically for AD environments
- **Career relevance** — Most companies you'll work for use AD

## Key Components

### Wazuh Server
- Receives agent data from all VMs
- Parses and decodes logs
- Applies custom detection rules
- Indexes data (Elasticsearch backend)
- Generates alerts via dashboard

### Log Sources

**Windows Server (AD + Sysmon)**
- Windows Event IDs (logon, privilege escalation, service creation)
- Sysmon logs (process creation, network connections, file modifications)
- Active Directory events

**Linux Targets**
- Auditd (system call monitoring)
- Syslog (general system events)
- Application logs (SSH, sudo, web services)

**Kali Linux**
- Custom logging of attack activity
- Network traffic (captured for review)

### Detection & Tuning Workflow
1. **Generate false positives** — Launch benign and malicious traffic
2. **Collect alerts** — Review Wazuh dashboard
3. **Analyze logs** — Use Wazuh query tool to review raw logs
4. **Tune rules** — Modify decoders, rules, and thresholds
5. **Validate** — Re-run scenarios to confirm improvements

## Getting Started

*To be completed as the lab is built out:*

- [ ] Deploy Wazuh Manager on Ubuntu
- [ ] Install Wazuh Agent on Windows Server + configure AD monitoring
- [ ] Setup Active Directory on Windows Server
- [ ] Install Wazuh Agent on Linux target
- [ ] Configure Sysmon on Windows (process telemetry)
- [ ] Prepare Kali Linux attack toolkit
- [ ] Create initial detection rules
- [ ] Run baseline traffic scenarios
- [ ] Document false positives and tuning
- [ ] Build incident response playbooks

## Resources & References

- [Wazuh Official Docs](https://documentation.wazuh.com/)
- [Wazuh Ruleset](https://github.com/wazuh/wazuh-ruleset)
- [Sysmon Setup Guide](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [MITRE ATT&CK Framework](https://attack.mitre.org/) — Map attacks to techniques
- [Kali Linux Tools](https://www.kali.org/tools/)

## Lab Evolution Path

**Phase 1 (Foundation)** → Deploy VMs, configure Wazuh + AD
**Phase 2 (Log Ingestion)** → Get logs flowing, baseline false positives
**Phase 3 (Tuning)** → Reduce noise, improve signal-to-noise ratio
**Phase 4 (Detection)** → Build custom rules for specific attack patterns
**Phase 5 (Response)** → Create playbooks and practice incident handling
