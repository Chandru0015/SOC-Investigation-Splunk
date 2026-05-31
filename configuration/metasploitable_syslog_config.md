# Metasploitable 2 — Syslog Forwarding to Splunk

## Goal
Forward all syslog events from Metasploitable 2 to Splunk on the Windows host (192.168.56.1) via UDP port 514.

## Steps

### 1. Edit rsyslog configuration
```bash
sudo nano /etc/rsyslog.conf
```

### 2. Add the following line at the end
```
*.* @192.168.56.1:514
```
(Single `@` = UDP, `@@` = TCP)

### 3. Restart rsyslog
```bash
sudo service rsyslog restart
```

### 4. Verify syslog is sending
```bash
logger "Test message from Metasploitable"
```
Check Splunk for the test message:
```spl
index=* "Test message from Metasploitable"
```

## Notes
- Metasploitable 2 uses an older rsyslog — syntax may vary
- Auth logs are at `/var/log/auth.log`
- Syslog at `/var/log/syslog`
- Both will be forwarded once `*.*` is configured
