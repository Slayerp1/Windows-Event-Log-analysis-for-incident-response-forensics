# Windows Logging Quick Reference

## Critical Event IDs

### Authentication
| Event ID | Purpose | Red Flags |
|----------|---------|-----------|
| 4624 | Successful logon | Unusual time, RDP, repeated failures before |
| 4625 | Failed logon | Many users (spray), many failures (brute force) |

### User Management
| Event ID | Purpose | Red Flags |
|----------|---------|-----------|
| 4720 | User created | Unknown creator, odd naming, after-hours |
| 4722 | User enabled | Old account re-enabled |
| 4732 | Added to group | Backdoor user added to Administrators |
| 4738 | User changed | Unexpected modifications |

### Process Execution
| Event ID | Source | Purpose |
|----------|--------|---------|
| 4688 | Security Log | Process creation (basic) |
| 1 | Sysmon | Process creation (advanced) |

### Network & Files
| Event ID | Source | Purpose |
|----------|--------|---------|
| 3 | Sysmon | Network connection |
| 22 | Sysmon | DNS query |
| 11 | Sysmon | File created |
| 13 | Sysmon | Registry value set |

---

## Key Fields to Check

**For 4624/4625:**
- Logon Type (3=network, 10=RDP)
- Source IP & Workstation Name
- Target User Account

**For 4720/4732:**
- Subject (who did it) - check Logon ID
- Object (target account/group)
- Timestamp (working hours?)

**For Sysmon Event 1:**
- Image (process path)
- CommandLine (execution params)
- ParentImage (parent process)
- Hashes (verify on VirusTotal)

---

## Quick Commands

```powershell
# Open Event Viewer
eventvwr

# Filter Security logs for failed logons
Get-EventLog -LogName Security -InstanceId 4625 -Newest 100

# Find PowerShell history
dir C:\Users\*\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadline\

# Check Sysmon logs
Get-EventLog -LogName "Sysmon" -InstanceId 1
```

---

## Investigation Checklist

- [ ] Identify attack window (start/end time)
- [ ] Find initial compromise vector (logon, malware, etc)
- [ ] Extract Logon ID from key events
- [ ] Correlate events by Logon ID
- [ ] Build process execution chain
- [ ] Check for backdoor accounts/groups
- [ ] Investigate network connections
- [ ] Review PowerShell history
- [ ] Document timeline
- [ ] Check for persistence mechanisms

