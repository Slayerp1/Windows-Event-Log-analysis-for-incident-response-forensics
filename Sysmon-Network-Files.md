# Sysmon Network & File Monitoring

## Event ID 3 - Network Connection

**Detects:** Outbound connections, C2 communication, data exfiltration

### Key Fields
```
SourceIp: Local IP
DestinationIp: Remote IP
DestinationPort: Target port
Protocol: TCP, UDP
Initiated: True/False
```

### Red Flags
- Connection to external IP on port 80 (HTTP)
- Non-standard ports (4444, 8888)
- Known malicious IPs (check VirusTotal)
- Command-line tools making network connections

---

## Event ID 22 - DNS Query

**Detects:** DNS lookups to malicious domains

### Red Flags
- Suspicious TLDs (.top, .click, .stream)
- Random domain names
- Known C2 domains

---

## Event ID 11 - File Created

**Detects:** Malware dropped files, persistence mechanisms

### Red Flags
- Files in temp/public directories
- Scripts (.bat, .ps1)
- Executables (.exe, .com)
- Hidden files

---

## Event ID 13 - Registry Value Set

**Detects:** Persistence mechanisms, configuration changes

### Red Flags
- Registry paths for startup:
  - HKLM\Software\Microsoft\Windows\Run
  - HKCU\Software\Microsoft\Windows\Run
- Scheduled tasks registry
- WinLogon notify keys

---

## Analysis Workflow

### Trace Process Activity
1. Get ProcessId from Event ID 1
2. Search all events with same ProcessId
3. For network connections:
   - Check destination IP (VirusTotal)
   - Check domain (DNS query)
   - Verify port (80, 443, 4444?)
4. For file creation:
   - Check file path (temp? startup?)
   - Check file type (script? executable?)
5. Build complete attack chain

