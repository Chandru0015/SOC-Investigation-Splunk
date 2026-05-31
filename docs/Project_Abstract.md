# Project Abstract

## SOC Investigation with Splunk

### Overview
This project implements a Security Operations Center (SOC) monitoring lab using Splunk Enterprise as the SIEM platform. A controlled attack scenario involving network reconnaissance (Nmap) and credential brute-forcing (Hydra) was simulated against an intentionally vulnerable Metasploitable 2 machine. All attack-generated logs were forwarded to Splunk via syslog (UDP 514) and analyzed using custom SPL queries and dashboards.

### Objectives
- Set up a virtual lab environment with attacker, victim, and SIEM machines
- Simulate real-world attack techniques (port scanning, brute-force)
- Ingest and analyze security logs in Splunk Enterprise
- Build detection queries and automated alerts for SOC workflows
- Create a monitoring dashboard for visualizing security events

### Technologies
Kali Linux · Metasploitable 2 · Splunk Enterprise 10.2.2 · Nmap 7.98 · Hydra 9.6 · VirtualBox · Windows Defender Firewall

### Results
- 4,673 total events successfully ingested
- 34 failed/error security events detected
- Automated alert configured for failed login detection
- SOC dashboard built for real-time monitoring

### Conclusion
The lab successfully demonstrated a complete attack-detect-alert workflow representative of real SOC operations. Splunk proved effective at ingesting, correlating, and alerting on security events in near real-time.
