# Attack Simulation Steps

## Environment
- **Attacker:** Kali Linux — 192.168.56.100
- **Target:** Metasploitable 2 — 192.168.56.101
- **Network:** VirtualBox Host-Only Adapter

## Step 1: Network Discovery
Verify target is reachable:
```bash
ping 192.168.56.101
```

## Step 2: Port and Service Enumeration (Nmap)
```bash
nmap -sV 192.168.56.101
```
**Key findings:** FTP (vsftpd 2.3.4), SSH, Telnet, HTTP, MySQL, VNC all open.

## Step 3: FTP Brute Force (Hydra)
```bash
hydra -l msfadmin -p msfadmin ftp://192.168.56.101
```
**Result:** Login successful with `msfadmin:msfadmin`

## Step 4: Verify FTP Access
```bash
ftp 192.168.56.101
# Username: msfadmin
# Password: msfadmin
```

## Step 5: Observe in Splunk
- Auth logs captured via syslog UDP 514
- Search: `index=* (failed OR failure OR invalid)`
- Alert fires when results >= 5
