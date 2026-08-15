# SIEM Lab Environment

A hands-on Wazuh-based SIEM lab for learning SOC operations — built to practice log analysis, detection engineering, alert investigation, and incident documentation, not to build a large network for its own sake.

## Objective

Most of the time in this lab is spent **inside the SIEM**, not building infrastructure. The goal is to get comfortable with:

- Searching and pivoting through logs
- Reading raw Windows Event and Sysmon data
- Writing and tuning Wazuh detection rules
- Investigating alerts and building timelines
- Telling true positives from false positives
- Mapping detections to MITRE ATT&CK
- Writing short, clear incident reports

## Lab Architecture


```
┌───────────────────────────────────────────────┐
│ Ubuntu VM (Wazuh-Manager) │
│ Wazuh Manager + Indexer + Dashboard │
│ (native install via wazuh-install.sh) │
└──────────────────────┬──────────────────────────┘
│ agent traffic (bridged network)
▼
┌─────────────────┐
│ Windows VM │
│ - Sysmon │
│ - Wazuh Agent │
└─────────────────┘
```
Both VMs run on a **Bridged** network adapter so they can reach each other directly and still access the internet.

### What's in scope

- Wazuh Manager, Indexer, and Dashboard — native install on Ubuntu
- One Windows VM with Sysmon (SwiftOnSecurity config) + Wazuh agent
- [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) to simulate attacker behaviour safely and repeatably
- Optional Linux/Nginx container as a second log source

### What's explicitly out of scope (for now)

- Permanent Kali VM
- Active Directory at the start
- Multiple SIEM platforms running at once
- Large network infrastructure
- Complex, multi-stage attack chains

## Detection Scenarios

1. Multiple failed logins — ✅ complete
2. Suspicious PowerShell — in progress
3. Encoded PowerShell
4. New Windows service
5. User added to local administrators
6. Windows event logs cleared

### Workflow per scenario

1. Generate or replay the activity
2. Find the raw events in Wazuh
3. Identify the important fields
4. Create/confirm a detection rule
5. Trigger the alert
6. Investigate related activity
7. Record whether it's malicious or benign
8. Add a false-positive example
9. Tune the rule
10. Document the final result

## Repository Structure

SIEM-Lab-Environment/
├── README.md
├── detections/
├── investigations/
│ └── case-001/
│ ├── summary.txt
│ ├── detection.txt
│ ├── queries.txt
│ ├── timeline.txt
│ ├── false-positives.txt
│ └── screenshots/
├── queries/
├── runbooks/
└── screenshots/

## Progress Log

### Wazuh install on the Ubuntu Manager VM

- Set up the Ubuntu VM with a graphical (XFCE) UI.
- Ran the official `wazuh-install.sh -a` installer on the manager VM.
- Installer checked OS compatibility, flagged that the current system wasn't on Wazuh's officially recommended distro list (informational, not blocking).
- Installer installed dependencies, added the Wazuh repository, generated config files, and created the TLS certificates (root, admin, indexer, filebeat, dashboard), bundling them into `wazuh-install-files.tar`.
- Indexer and manager installed, and the installer printed dashboard login credentials at the end.
- Identified the VM's IP and logged into the dashboard via browser.
- Installed Sysmon on the Windows VM using the [SwiftOnSecurity config](https://github.com/swiftonsecurity/sysmon-config).

### First test — failed logins

- Locked the Windows VM and deliberately failed the login password at least 10 times.
- Checked the Wazuh dashboard's Discover view and confirmed the failed logon attempts (Windows Event ID 4625) were captured and matched to rule ID 60122.
- Documented the raw event fields (`targetUserName`, `status: 0xc000006d`, `ipAddress`) as part of case-001.

## Getting Started

- [x] Install Wazuh (native install) on Ubuntu VM
- [x] Build Windows VM
- [x] Install Sysmon on the Windows VM (SwiftOnSecurity config)
- [x] Set both VMs to Bridged networking so they can reach each other
- [x] Install Wazuh agent on the Windows VM, confirm events flowing
- [x] Scenario 1 — multiple failed logins
- [ ] Install Atomic Red Team on the Windows VM
- [ ] Work through remaining detection scenarios end-to-end
- [ ] Build out `investigations/` case folders as scenarios are completed
- [ ] Write runbooks for repeatable investigation steps

## Optional Second Phase

Once the Wazuh lab is complete, run Splunk in Docker and recreate 2–3 of the same detections using SPL — to confirm the underlying telemetry and detection logic transfers between tools, not to rebuild the whole lab.

## Resources & References

- [Wazuh Official Docs](https://documentation.wazuh.com/)
- [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team)
- [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [SwiftOnSecurity Sysmon Config](https://github.com/SwiftOnSecurity/sysmon-config)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)

<img width="1145" height="696" alt="image" src="https://github.com/user-attachments/assets/b21d5d23-7f89-46fc-a224-868b3bef4424" />

After the Wazuh installation is finished we then have to identify the machines IP to use it in our browser to provide us with the login page. Once the credentials have been used and have gained access we are then able to move on to the next step.

<img width="1018" height="760" alt="image" src="https://github.com/user-attachments/assets/b19d2b4d-70fc-4ccd-893a-8ea6816027a2" />

<img width="972" height="682" alt="image" src="https://github.com/user-attachments/assets/17b462f4-0aa2-4b5f-a4e9-ac61841575b2" />
https://github.com/swiftonsecurity/sysmon-config 

<img width="647" height="272" alt="image" src="https://github.com/user-attachments/assets/94a35c62-2754-4143-bee2-c00bdac7efc1" />

<img width="757" height="537" alt="image" src="https://github.com/user-attachments/assets/8de2bc05-fb8b-425d-aaa1-f384122753a9" />

<img width="526" height="218" alt="image" src="https://github.com/user-attachments/assets/406b3669-8e6f-44ac-aa6f-fde8bc320585" />

<img width="1067" height="387" alt="image" src="https://github.com/user-attachments/assets/85160ef7-d037-49ac-b2f9-b9f88d58cccb" />

<img width="1151" height="423" alt="image" src="https://github.com/user-attachments/assets/360a7191-e80a-46f5-9791-4fce5a03b5d8" />

### First test — failed logins

- Locked the Windows VM and deliberately failed the login password at least 10 times.
- Checked the Wazuh dashboard's Discover view and confirmed the failed logon attempts (Windows Event ID 4625) were captured and matched to rule ID 60122.
- Documented the raw event fields (`targetUserName`, `status: 0xc000006d`, `ipAddress`) as part of case-001.


<img width="204" height="171" alt="image" src="https://github.com/user-attachments/assets/e88281a9-39da-408f-817c-b4d60f2a1331" />

<img width="577" height="31" alt="image" src="https://github.com/user-attachments/assets/f5187b6f-02d3-49c6-97ca-1ca01f69f105" />

<img width="501" height="32" alt="image" src="https://github.com/user-attachments/assets/78584348-6c16-4df0-a18f-f995867970e5" />

<img width="542" height="68" alt="image" src="https://github.com/user-attachments/assets/5f6ff77c-939d-43a6-af9f-271690bef517" />
