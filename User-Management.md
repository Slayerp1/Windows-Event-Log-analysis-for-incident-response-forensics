# User Management & Backdoor Detection

## Key Event IDs

| Event ID | Action |
|----------|--------|
| 4720 | User created |
| 4722 | User enabled |
| 4738 | User changed |
| 4726 | User deleted |
| 4732 | Added to group |
| 4733 | Removed from group |

---

## Backdoor User Indicators

### Event 4720 - User Created

**Red Flags:**
- Unknown creator (Subject account)
- Created after-hours/weekends
- Creator not in IT department
- Suspicious naming (backup, test, old_admin)
- Target account naming unusual

### Event 4732 - Added to Privileged Group

**Red Flags:**
- Backdoor user added to Administrators
- Added to Domain Admins
- Added by unknown subject
- Unknown target account

---

## Investigation Workflow

### Hunt for Backdoored Users
1. Filter for 4720 (user created) / 4732 (group added)
2. Verify with IT:
   - Is creator legitimate?
   - Was action authorized?
3. Check timestamp:
   - During working hours?
   - Weekend? After hours?
4. Extract Logon ID from event
5. Find corresponding 4624 event
6. Analyze login that created backdoor:
   - Where did it come from?
   - What happened after?

---

## Event Structure

```
Event 4720 - User Created
├─ Subject
│  ├─ Account Name (who did it)
│  └─ Logon ID (correlate with 4624)
├─ New Account
│  ├─ Account Name
│  └─ Display Name
└─ Attributes
   ├─ Password Last Set
   └─ Account Expires
```

---

## PowerShell Examples

```powershell
# Get all user creations
Get-EventLog -LogName Security -InstanceId 4720

# Get group membership changes
Get-EventLog -LogName Security -InstanceId 4732

# Find users added to Administrators
Get-EventLog -LogName Security -InstanceId 4732 | Where-Object {$_.Message -like "*Administrators*"}

# Find recent user creations
Get-EventLog -LogName Security -InstanceId 4720 | Where-Object {$_.TimeGenerated -gt (Get-Date).AddDays(-1)}
```

