# Windows Logging Overview

## Log Storage Location

```
C:\Windows\System32\winevt\Logs\
```

All logs stored as .evtx binary files

---

## Main Log Categories

### Security Log
- Authentication (logons/logoffs)
- User & group management
- File/registry access
- Privilege use

### Application Log
- IIS web server events
- SQL Server events
- Custom application events

### System Log
- Startup/shutdown events
- Driver loads
- System service events

### Sysmon (Additional)
- Process execution
- Network connections
- File/registry changes
- DNS queries

---

## Event Log Structure

```
Event ID 4624 - Successful Logon
├─ Keywords: Audit Success
├─ Date/Time: 2024-07-23 14:30:10 (local time, not UTC)
└─ Details (XML):
    ├─ Subject (who did it)
    ├─ Logon Information
    └─ Network Information
```

---

## Opening Logs

### Method 1: Event Viewer GUI
```
Win + R → eventvwr → OK
```

### Method 2: PowerShell
```powershell
Get-EventLog -LogName Security | Out-GridView
```

### Method 3: Load EVTX File
```
Event Viewer → File → Open Saved Log
```

---

## Filtering & Searching

**In Event Viewer:**
- Right-click log → Filter Current Log
- Search by Event ID, time range, keywords
- Use "Find" button for text search

**In PowerShell:**
```powershell
Get-EventLog -LogName Security -InstanceId 4625 | Where-Object {$_.TimeGenerated -gt (Get-Date).AddHours(-1)}
```

