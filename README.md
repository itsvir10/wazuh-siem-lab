 # Wazuh Home Lab — SIEM & File Integrity Monitoring

Kali Linux as the SIEM manager, Windows 11 as the monitored endpoint. Built to get hands-on with core SOC/blue-team tooling rather than just reading about it.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Lab Architecture](#2-lab-architecture)
3. [Prerequisites](#3-prerequisites)
4. [Installing the Wazuh Manager (Kali)](#4-installing-the-wazuh-manager-kali)
5. [Accessing the Wazuh Dashboard](#5-accessing-the-wazuh-dashboard)
6. [Installing the Wazuh Agent (Windows)](#6-installing-the-wazuh-agent-windows)
7. [Registering the Agent with the Manager](#7-registering-the-agent-with-the-manager)
8. [Debugging: Agent/Manager Version Mismatch](#8-debugging-agentmanager-version-mismatch)
9. [File Integrity Monitoring Setup](#9-file-integrity-monitoring-setup)
10. [Verifying Detection](#10-verifying-detection)
11. [What This Demonstrates](#11-what-this-demonstrates)
12. [Next Steps](#12-next-steps)

---

## 1. Overview

Wazuh is a free, open-source security platform offering:

- Log analysis
- File integrity monitoring
- Intrusion detection
- Vulnerability detection
- Real-time alerting

This lab stands up a minimal but complete Wazuh deployment — one manager, one agent — to understand the full data flow: an event happens on an endpoint → the agent reports it → the manager analyzes and rules it → it shows up as an alert on the dashboard.

---

## 2. Lab Architecture

| Component      | Host                      | Role                                                                  |
|---------------|----------------------------|-----------------------------------------------------------------------|
| Wazuh Manager | Kali Linux (VirtualBox VM) | Collects, analyzes, and stores data from agents. Hosts the dashboard. |
| Wazuh Agent | Windows 11 (VirtualBox VM) | Monitored endpoint. Sends file-integrity events to the manager. |

**Network Configuration:** Both VMs run on **Bridged Adapter** in VirtualBox, placing them on the same physical network as the host and allowing direct communication between guest machines.

```
Kali (172.20.10.2)  <──── bridged network ────>  Windows 11 (172.20.10.3)
   Wazuh Manager                                      Wazuh Agent
   - Indexer                                           - Syscheck (FIM)
   - Manager
   - Dashboard
```

---

## 3. Prerequisites

- VirtualBox installed on host (Ubuntu, used only to run the VMs)
- Kali Linux VM (bridged networking)
- Windows 11 VM (bridged networking)
- Internet access on the Kali VM
- Administrative access on Windows

---

## 4. Installing the Wazuh Manager (Kali)

### 4.1 Add the Wazuh GPG key

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --dearmor -o /usr/share/keyrings/wazuh-archive-keyring.gpg
```

### 4.2 Download and run the install script

```bash
curl -sO https://packages.wazuh.com/4.12/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i
```

- `-a` — installs all components (manager, indexer, dashboard)
- `-i` — interactive mode

Kali isn't on Wazuh's officially recommended OS list (Ubuntu/RHEL/CentOS/Amazon Linux only) — the installer throws a compatibility warning but proceeds fine, since Kali is Debian-based and the `.deb` packages install normally.

Install pulls roughly **1.5GB** of packages and takes 20–40 minutes depending on connection and VM specs. At the end, the script prints the dashboard admin credentials — save these immediately, they aren't shown again.

---

## 5. Accessing the Wazuh Dashboard

Check the manager's IP:
```bash
ip a
```

From a browser:
```
https://<kali-vm-ip>
```

- Accept the self-signed certificate warning
- Log in with the `admin` credentials printed at the end of installation

---

## 6. Installing the Wazuh Agent (Windows)

Download the agent MSI from Wazuh's official documentation and install with default settings.

**Version compatibility matters here** — see [Section 8](#8-debugging-agentmanager-version-mismatch) for what happens if you skip this.

---

## 7. Registering the Agent with the Manager

### 7.1 Generate an agent key (on Kali)

```bash
sudo /var/ossec/bin/manage_agents
```

- `A` → add agent
- Name: `WindowsHost`
- IP: left blank (dynamic)
- `E` → extract key, copy the output

### 7.2 Apply the key (on Windows)

1. Open **Wazuh Agent Manager** from the Start Menu
2. Paste the key
3. Set Manager IP to the Kali VM's address
4. Save and restart the agent service

---

## 8. Debugging: Agent/Manager Version Mismatch

The agent showed **"Running"** locally in the Windows GUI, but never appeared as connected on the Kali dashboard's Agents page.

**Diagnosis** — checked the agent log directly rather than guessing at network/firewall causes:

```powershell
Get-Content "C:\Program Files (x86)\ossec-agent\ossec.log" -Tail 30
```

The log showed the actual failure:

```
WARNING: Couldn't connect to server '172.20.10.2': 'Agent version must be lower or equal to manager version'
ERROR: Agent version must be lower or equal to manager version (from manager)
ERROR: Unable to add agent (from manager)
```

**Root cause:** the Windows agent MSI downloaded was a newer release (v4.14.6) than the Kali manager (v4.12.0). Wazuh enforces that agents cannot run a newer version than their manager.

**Fix:** uninstalled the mismatched agent and installed the version-matched MSI instead:

```cmd
msiexec.exe /i wazuh-agent-4.12.0.msi /q WAZUH_MANAGER="172.20.10.2" WAZUH_AGENT_NAME="WindowsHost"
```

Re-applied the same authentication key, restarted the service — agent connected immediately and appeared as **Active** on the dashboard.

**Takeaway:** ping/network connectivity being fine doesn't rule out an application-layer rejection. The agent log had the exact error the whole time.

---

## 9. File Integrity Monitoring Setup

### 9.1 Edit the agent configuration

File: `C:\Program Files (x86)\ossec-agent\ossec.conf`

Inside the `<syscheck>` block:

```xml
<directories realtime="yes">C:\Users\virdh\Test</directories>
```

`realtime="yes"` means changes are detected immediately rather than on a periodic scan interval.

### 9.2 Restart the agent

```cmd
net stop WazuhSvc
net start WazuhSvc
```

---

## 10. Verifying Detection

1. Dashboard → **Agents** → confirm `WindowsHost` shows **Active**
2. Dashboard → **File Integrity Monitoring** → **Events**
3. On Windows, inside the monitored folder: create a file, edit it, delete it
4. Events appear on the dashboard within seconds, each with:
   - Event type (`added` / `modified` / `deleted`)
   - Full file path
   - Rule ID and severity level
   - Old vs. new MD5 / SHA1 / SHA256 hashes
   - Auto-mapped compliance tags (PCI-DSS, HIPAA, GDPR, GPG13)

**Sample detected event:**

```
File 'c:\users\virdh\test\hi.txt' modified
Mode: realtime
Changed attributes: size, mtime, md5, sha1, sha256
Old md5sum was: 'd41d8cd98f00b204e9800998ecf8427e'
New md5sum is:  '9f52717975101dbaf3f2b32d8a523721'
```

---

## 11. What This Demonstrates

File Integrity Monitoring is a foundational blue-team/SOC capability — often the first signal that something has been tampered with:

- Ransomware encrypting files
- A configuration file silently modified
- A malicious script planted in an unexpected location

This is the same category of tooling deployed on real company endpoints, quietly reporting file-level changes back to a central security team, and it's directly tied to compliance requirements (PCI-DSS, HIPAA, GDPR) for organizations handling sensitive data.

---

## 12. Next Steps

- Simulate basic attacks from Kali against the Windows endpoint (brute-force login attempts, port scans) and evaluate what Wazuh's rule engine flags
- Explore Wazuh's Vulnerability Detection and MITRE ATT&CK mapping modules
- Extend FIM coverage to Windows registry keys, not just filesystem paths

---

*Reference guide used as a starting framework: "WAZUH Home Lab – SIEM and File Integrity Monitoring" by Royden Rebello (The Social Dork). Adapted here to a Kali-manager / Windows-agent setup instead of the original Ubuntu/Windows pairing, with additional real-world troubleshooting documented.*
