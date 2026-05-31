# Splunk UDP 514 Input Setup

## Steps to Configure Syslog Ingestion via UDP 514

1. Open Splunk Web → **Settings** → **Data Inputs**
2. Click **UDP**
3. Click **New Local UDP**
4. Set **Port:** `514`
5. Set **Source type:** `syslog`
6. Set **Index:** `main` (or create a dedicated index)
7. Click **Save**

## Windows Firewall Rule
Allow inbound UDP 514 in Windows Defender Firewall:
```
Rule Name: Splunk UDP 514
Protocol: UDP
Local Port: 514
Profile: All
Action: Allow
```

## Verify Data is Arriving
In Splunk Search:
```spl
index=* source=udp:514 | head 20
```
