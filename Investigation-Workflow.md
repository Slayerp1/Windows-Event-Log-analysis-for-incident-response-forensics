# Complete Investigation Workflow

## Phase 1: Identify Initial Compromise

### Find Entry Point
```
1. Check Security logs 4625 (failed logons)
   → Brute force attempt?
   
2. Check 4624 (successful logon)
   → Unusual RDP/network logon?
   
3. Check Sysmon Event 1
   → Suspicious process execution?
```

### Extract Key Data
- Logon ID (from 4624/4625)
- Source IP (from logon event)
- Process ID (from Sysmon 1)
- Username/account

---

## Phase 2: Trace Attack Chain

### Using Logon ID
```
1. Get Logon ID from initial compromise event
2. Search ALL logs for same Logon ID
3. Find all events (4720, 4732, 4688, Sysmon)
4. Build timeline of attacker activity
```

### Using Process ID
```
1. Get ProcessId from Sysmon Event 1
2. Find parent process (ParentProcessId)
3. Go up tree until root process
4. Check for suspicious parent-child relationships
```

---

## Phase 3: Check for Persistence

### User Management Events
```
4720: User created?
4732: User added to Administrators?
4722: Old account enabled?
```

### File & Registry Changes
```
Sysmon 11: Files in startup directories?
Sysmon 13: Registry Run keys modified?
PowerShell: ScheduledTask commands?
```

### Network Connections
```
Sysmon 3: Connections to C2 IP?
Sysmon 22: DNS to suspicious domain?
```

---

## Phase 4: Document Timeline

```
14:30:00 - Failed logon attempts (4625)
14:31:00 - Successful RDP logon (4624, type 10)
14:31:15 - User account created (4720)
14:31:30 - User added to Administrators (4732)
14:32:00 - Malware executed (Sysmon 1)
14:32:15 - Network connection to C2 (Sysmon 3)
14:35:00 - Registry modified for persistence (Sysmon 13)
```

