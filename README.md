# SOC Investigation with Splunk — Security Lab Project

A hands-on Security Operations Center (SOC) lab simulating a real-world attack and detection workflow using Kali Linux, Metasploitable 2, and Splunk Enterprise.

---

## Project Overview

This project demonstrates a full attack-and-detect cycle in a controlled virtual lab environment:

1. **Reconnaissance** — Nmap port scanning against a Metasploitable 2 target
2. **Attack Simulation** — Hydra brute-force FTP login
3. **Log Collection** — Syslog and auth.log forwarded to Splunk via UDP 514
4. **Detection & Analysis** — Splunk search queries to identify failed logins and suspicious events
5. **Alerting** — Scheduled Splunk alert for failed login detection
6. **Dashboard** — SOC Monitoring Dashboard showing event counts

---

## Lab Architecture

| Component | Role | IP |
| Kali Linux (attacker) | Runs Nmap, Hydra | 192.168.56.100 |
| Metasploitable 2 (victim) | Vulnerable target, sends syslogs | 192.168.56.101 |
| Windows Host (Splunk) | Splunk Enterprise SIEM | 192.168.56.1 |

Network: VirtualBox Host-Only Adapter

---

## Attack Simulation Steps

### 1. Reconnaissance (Nmap)
```bash
nmap -sV 192.168.56.101
```
Discovered open ports: FTP (21), SSH (22), Telnet (23), HTTP (80), MySQL (3306), and many others.

### 2. Brute Force (Hydra)
```bash
hydra -l msfadmin -p msfadmin ftp://192.168.56.101
```
Result: Successful login — credentials `msfadmin:msfadmin` found on port 21.

---

## Splunk Detection Queries

### All events
```spl
index=*
```

### Failed login / error detection
```spl
index=* (failed OR failure OR invalid)
```

### Top source hosts
```spl
index=* | top host
```

### Event count by source
```spl
index=* | stats count by source
```

---

## Splunk Alert — Failed Login Detection

- **Title:** Failed Login Detection
- **Trigger:** Number of results >= 5
- **Schedule:** Hourly, at 30 minutes past the hour
- **Action:** Add to Triggered Alerts
- **Status:** Enabled

---

## Firewall Configuration (Windows Host)

| Rule | Port | Protocol |
|---|---|---|
| Splunk UDP 514 | 514 | UDP |
| Splunk TCP 9997 | 9997 | TCP |
| Splunk Port 9997 | 9997 | TCP |

---

## Key Findings

- **4,673 total events** ingested from Metasploitable 2 syslog
- **34 failed/error events** detected matching `failed OR failure OR invalid`
- Failed login events from `login[4556]` visible in auth logs
- SSH bind error (`sshd[3990]`) also detected
- SOC Dashboard confirmed: **4,689 events** logged

---

## Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Attack machine |
| Metasploitable 2 | Vulnerable target |
| Nmap 7.98 | Network and service enumeration |
| Hydra 9.6 | FTP brute-force |
| Splunk Enterprise 10.2.2 | SIEM, log ingestion, alerting |
| VirtualBox | Virtualization (Host-Only network) |
| Windows Defender Firewall | Inbound port rules for Splunk |

---

## Project Structure

SOC-Investigation-Splunk/
├── README.md
├── docs/
│   ├── Project_Report.pdf
│   ├── Project_Abstract.pdf
├── screenshots/
│   ├── 01_VirtualBox_Lab_Setup.
│   ├── 02_splunk_homepage.png
│   ├── 03_firewall_rules.png
│   ├── 04_Nmap_Scan.png
│   ├── 05_hydra_ftp_success.png
│   ├── 06_Auth_Log_Upload.png
│   ├── 07_Splunk_Search_Results.png
│   ├── 08_SOC_Dashboard.png
│   ├── 09_SOC_Dashboard_Filtered.png
│   └── 10_Failed_Login_Alert.png
├── logs/
│   ├── auth.log
│   ├── syslog.log
│   └── sample_events.log
├── splunk_queries/
│   ├── nmap_detection.spl
│   ├── failed_login_detection.spl
│   ├── top_hosts.spl
│   ├── event_sources.spl
│   └── dashboard_queries.spl
├── attack_simulation/
│   ├── nmap_commands.txt
│   ├── hydra_commands.txt
│   └── attack_steps.md
├── configuration/
│   ├── splunk_udp514_setup.md
│   ├── virtualbox_network_setup.md
│   └── metasploitable_syslog_config.md
└── presentation/
    └── SOC_Investigation_Presentation.pptx

---

## Disclaimer

This project was conducted in a **controlled, isolated lab environment** for educational purposes only. All attack simulations were performed against intentionally vulnerable machines (Metasploitable 2). Do not replicate these techniques on any system without explicit authorization.

---

## Author

**Name:** Chandru T
**Project Title:** End-to-End SOC Investigation Using Splunk
**Completion Date:** May 2026

---

