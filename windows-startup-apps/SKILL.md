---
name: windows-startup-apps
description: >-
  Use when a Windows PC boots slowly or the user asks what runs at startup or in
  the background: list it with impact, then disable only the items they pick,
  reversibly and logged.
---
# Startup and background apps on Windows

## List (read-only)
- Run keys: `HKCU:` and `HKLM:\Software\Microsoft\Windows\CurrentVersion\Run` (and `WOW6432Node`), plus RunOnce.
- Startup folders: `shell:startup` (`$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup`) and the common Startup folder.
- Enabled/disabled state: `...\Explorer\StartupApproved\Run` and `StartupFolder` (first byte 02 = enabled, 03 = disabled).
- `Get-CimInstance Win32_StartupCommand` as a cross-check.
- Scheduled tasks with logon or boot triggers that aren't Microsoft's (`Get-ScheduledTask | ? { $_.TaskPath -notlike '\Microsoft\*' }`).
- Third-party services set to Automatic (`Get-CimInstance Win32_Service | ? StartMode -eq 'Auto'`, excluding Microsoft and driver services).
- Background apps using memory right now: `Get-Process` grouped by name, top by WorkingSet64.

## Impact
Rate High/Medium/Low from what is measurable: memory and CPU of the running process, file size, and boot-time cost from Event Log `Microsoft-Windows-Diagnostics-Performance/Operational` event 101 if readable. Say when impact is estimated.

## Present
A table: name, what it is in plain words, where it starts from, impact, and a suggestion (keep / safe to disable / needed by hardware or security). Let the user pick with a multi-select option card. Never touch antivirus, drivers, input devices, backup or sync tools unless the user names them.

## Disable (only picked items; never uninstall)
- Run key or Startup folder item: set the StartupApproved value to disabled (`03` followed by zeros) the same way Task Manager does, so it's reversible; for a shortcut, moving it to a `Startup-disabled` folder also works (log the move).
- Scheduled task: `Disable-ScheduledTask`.
- Service: `Set-Service -StartupType Manual` (not Disabled) and only with admin after asking.
- Log each change to `Documents\cleanup-log-<date>.csv` with action `startup-disable`, the item as source, and the OLD setting in destination (for example `StartupApproved=02...` or `Service=Automatic`), so it can be undone.

## Undo
Restore the logged old value and log `startup-restore`.

## Report
What was disabled, what was left alone, and that a restart shows the effect.
