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

This repo documents my hands-on Wazuh SIEM lab.

## Recent progress — Wazuh install on the Ubuntu Manager VM

What I did
- Set up the Ubuntu VM with a graphical UI.
- Downloaded and ran the Wazuh installer on the manager VM.
- Watched the installer output shown in the screenshot (installer running in the Wazuh-Manager user session).

About the screenshot
- The installer checks OS compatibility and prints a warning that the current system may not exactly match Wazuh's recommended distributions — informational, but worth watching for errors.
- The installer installs dependencies, adds the Wazuh repository, and generates configuration files.
- Multiple TLS certificates are created (root, admin, indexer, filebeat, dashboard), and the installer bundles keys/certs/passwords into `wazuh-install-files.tar`.
- The installer then starts the Wazuh indexer installation, proceeds to install the Wazuh manager, and provides the credentials needed to log in to the Wazuh web interface and access the dashboard.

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

**First Test**
Now I am going to be testing if the Wazuh Manager picks up the login attempts by simply locking the windows VM account and failing the password attempts a couple times see if it registers back to the Wazuh Manager.

After entering the wrong password credentials atleast 10 times we then go over to our Wazuh dashboard to see if it has detected anything on the discovery dashboard

<img width="204" height="171" alt="image" src="https://github.com/user-attachments/assets/e88281a9-39da-408f-817c-b4d60f2a1331" />

<img width="577" height="31" alt="image" src="https://github.com/user-attachments/assets/f5187b6f-02d3-49c6-97ca-1ca01f69f105" />

<img width="501" height="32" alt="image" src="https://github.com/user-attachments/assets/78584348-6c16-4df0-a18f-f995867970e5" />

<img width="542" height="68" alt="image" src="https://github.com/user-attachments/assets/5f6ff77c-939d-43a6-af9f-271690bef517" />
