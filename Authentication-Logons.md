# Authentication & Logon Analysis

## Event ID 4624 - Successful Logon

**Purpose:** Detect suspicious RDP logins and identify attack starting points

### Key Fields
```
Logon Type:
  - 2: Interactive (local)
  - 3: Network (SMB share, file share)
  - 10: RDP (Remote Desktop)

Source Network Address: IP address of client
Workstation Name: Computer name of client
```

### Red Flags
- RDP logon (type 10) from suspicious IP
- Logon at unusual time (3 AM)
- Logon follows failed attempts (4625)
- Workstation name doesn't match pattern (kali instead of THM-PC-06)
- Service account with interactive logon

---

## Event ID 4625 - Failed Logon

**Purpose:** Detect brute force, password spraying, vulnerability scanning

### Red Flags

**Brute Force:**
- Many failures on single account (admin)
- Same IP, repeated attempts

**Password Spray:**
- Many different user accounts attempted
- Admin, helpdesk, cctv, backup accounts
- Single attempt per user

**Network Scanning:**
- Logon type 3 (network)
- Many different accounts
- System accounts (SYSTEM$, KRBTGT)

---

## Analysis Workflow

### Detect RDP Brute Force
1. Filter for Event 4625 (failed logons)
2. Look for Logon Type 3 or 10 (Network/RDP)
3. Check for:
   - Multiple users (spray)
   - Multiple failures single user (brute force)
   - Unexpected source IPs

### Analyze RDP Logons
1. Filter for Event 4624 (successful logons)
2. Look for Logon Type 10 (RDP)
3. Check preceding event:
   - If NLA enabled, type 3 event before type 10
   - Verify source IP
4. Extract Logon ID for further investigation

---

## PowerShell Examples

```powershell
# Get all failed logons
Get-EventLog -LogName Security -InstanceId 4625 -Newest 1000

# Get RDP logons (type 10)
Get-EventLog -LogName Security -InstanceId 4624 | Where-Object {$_.Message -like "*Logon Type*10*"}

# Failed logons from specific IP
Get-EventLog -LogName Security -InstanceId 4625 | Where-Object {$_.Message -like "*10.10.10.100*"}
```

