# Sysmon Event ID 1 - Process Execution

## Installation

```
Download from: https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon
sysmon -i -accepteula
```

Logs appear in Event Viewer → Applications & Services → Microsoft → Windows → Sysmon

---

## Key Fields

### Process Info
- Image: Full path to executable
- CommandLine: Arguments passed
- ProcessId: Unique process identifier

### Parent Info
- ParentImage: Parent process path
- ParentProcessId: Parent PID
- ParentCommandLine: Parent's command

### Binary Info
- Hashes (MD5, SHA256)
- Signed: Is it signed? Yes/No
- SignatureStatus: Valid/Invalid

### User Context
- User: Account running process
- LogonId: Session ID (matches 4624!)

---

## Red Flags

### Process Level
- Executable in temp/public directory
- Suspicious name (aa.exe, xyz.exe)
- Hash matches malware on VirusTotal
- Parent-child mismatch (Notepad launching CMD)

### Parent Level
- Parent in unusual location
- Parent is suspicious
- Parent is not expected (Explorer, svchost OK)

---

## Analysis Workflow

### Analyze Process Launch
1. Filter Sysmon for Event ID 1
2. Check process fields:
   - Image path (temp? public?)
   - Command line (suspicious args?)
   - Hash (check VirusTotal)
3. Check parent fields:
   - Parent path
   - Parent name
   - Parent hash
4. Build process tree:
   - Find parent by matching ProcessId
   - Analyze grandparent
   - Go up chain until confident

---

## PowerShell Examples

```powershell
# Get all process creations
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -FilterXPath "*[System[EventID=1]]"

# Find processes in temp directory
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -FilterXPath "*[System[EventID=1]][EventData[Data[@Name='Image'] and contains(., 'Temp')]]"

# Find suspicious process names
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -FilterXPath "*[System[EventID=1]][EventData[Data[@Name='Image'] and contains(., '.exe')]]"
```

