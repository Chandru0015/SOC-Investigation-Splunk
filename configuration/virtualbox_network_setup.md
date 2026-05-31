# VirtualBox Network Setup — Host-Only Adapter

## Network Layout
| Machine | IP Address | Role |
|---|---|---|
| Windows Host (Splunk) | 192.168.56.1 | SIEM / Log Receiver |
| Kali Linux | 192.168.56.100 | Attacker |
| Metasploitable 2 | 192.168.56.101 | Victim / Log Source |

## Steps

### 1. Create Host-Only Network in VirtualBox
- Open VirtualBox → **File** → **Host Network Manager**
- Click **Create**
- Set IPv4 Address: `192.168.56.1`
- Set Subnet Mask: `255.255.255.0`
- Disable DHCP (assign IPs manually)

### 2. Assign Network Adapter to VMs
For each VM (Kali, Metasploitable):
- VM Settings → **Network** → **Adapter 1**
- Attached to: **Host-Only Adapter**
- Name: `VirtualBox Host-Only Ethernet Adapter`

### 3. Set Static IPs on VMs
**Kali Linux:**
```bash
ip addr add 192.168.56.100/24 dev eth0
```
**Metasploitable 2:**
```bash
ifconfig eth0 192.168.56.101 netmask 255.255.255.0
```

### 4. Verify Connectivity
```bash
ping 192.168.56.101   # from Kali
ping 192.168.56.1     # from Metasploitable (reach Splunk host)
```
