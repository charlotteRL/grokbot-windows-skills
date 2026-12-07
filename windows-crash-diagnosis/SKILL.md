---
name: windows-crash-diagnosis
description: >-
  Use when a Windows PC crashes, freezes, blue-screens or restarts on its own:
  read event logs and minidumps and explain the likely cause in plain words.
  Read-only.
---
# Windows crash diagnosis (read-only)

Change nothing. Ask before running anything as admin; many logs are readable without it.

## Gather (default: last 30 days)
- Unexpected shutdowns: `Get-WinEvent -FilterHashtable @{LogName='System'; Id=41,6008,1001; StartTime=$since}`. Event 41 is Kernel-Power (lost power or hard reset); 6008 is "previous shutdown was unexpected"; 1001 (BugCheck) carries the stop code.
- Critical and error events: `Get-WinEvent -FilterHashtable @{LogName='System','Application'; Level=1,2; StartTime=$since}`. Group by ProviderName and Id, count, and keep newest examples.
- App crashes: Application events 1000 (Application Error) and 1002 (Hang) with faulting module.
- GPU resets: Display event 4101 (TDR) and `nvlddmkm` errors.
- Disk and hardware: `disk`, `Ntfs`, `WHEA-Logger` (event 17/18/19), and `Get-PhysicalDisk | Select FriendlyName,HealthStatus`.
- Minidumps: list `C:\Windows\Minidump\*.dmp` and `C:\Windows\MEMORY.DMP` dates and sizes. If WinDbg/`cdb` is installed, run `!analyze -v` read-only; otherwise use the BugCheck event's stop code and parameters. Don't install debuggers without asking.
- Reliability history: `Get-CimInstance Win32_ReliabilityRecords` (newest 50) if available.
- Context: uptime, last boot, recent driver or Windows updates (`Get-HotFix`, Setup log), temperatures only if a tool already reports them.

## Explain
Line up crashes on a timeline. Name the most likely cause in plain words, how confident you are, and what points to it, for example: "Kernel-Power 41 with BugCheck 0 and no dump usually means the power cut out (PSU, power strip, or a hard hold of the power button), not a software crash." Common stop codes: 0x116/0x117 GPU driver, 0x124 WHEA hardware, 0x1A/0x50 memory, 0x7E/0x3B driver, 0xEF critical process.

## Report
Count of crashes and when, the likely cause, the evidence, and next steps as suggestions (the user decides). Never apply fixes from this skill.
