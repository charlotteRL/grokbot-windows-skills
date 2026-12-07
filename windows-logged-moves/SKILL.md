---
name: windows-logged-moves
description: >-
  Use when moving, copying or deleting a user's files on a Windows PC: CSV move
  log, copy verification, free-space floor and undo.
---
# Logged moves on Windows

Every file change on the user's PC is logged and reversible. Prefer MOVE over delete.

## Before you start
- Only do steps the user approved. One PC job at a time.
- Check free space on the destination drive. Keep at least 15 GB free after any copy or encode; stop and report if it would drop below.
- Skip anything that looks like keys, passwords, wallets or API keys. Do not open or move it; list it as flagged.
- Ask before changing permissions, taking ownership or running as admin.

## Log
Append to `Documents\cleanup-log-<yyyy-MM-dd>.csv` with header `time,action,source,destination,bytes`. Build each line with `-f` formatting and quote paths:
```powershell
$log = "$env:USERPROFILE\Documents\cleanup-log-$(Get-Date -Format yyyy-MM-dd).csv"
if (-not (Test-Path -LiteralPath $log)) { 'time,action,source,destination,bytes' | Set-Content -LiteralPath $log }
$line = '{0},{1},"{2}","{3}",{4}' -f (Get-Date -Format s), 'move', $src, $dst, $bytes
Add-Content -LiteralPath $log -Value $line
```
Actions: `mkdir`, `move`, `copy`, `delete`, `restore`.

## Moving
- Use `-LiteralPath` everywhere (brackets in names break `-Path`).
- On a name clash, add ` (2)` rather than overwrite.
- Same-drive moves are instant; cross-drive moves are copy + verify + remove.

## Copy, verify, then remove
1. Copy with `robocopy src dst /E /COPY:DAT /R:1 /W:1 /NP /LOG+:<log>` (exit codes under 8 are success).
2. Verify: file count and total bytes of source and copy must match exactly (`Get-ChildItem -Recurse -File -Force | Measure-Object Length -Sum`). For single files, compare length, and hash if small enough.
3. Only after a match, remove the original. Permanent deletes of personal files need the user's explicit yes first; caches and temp files the user approved clearing are not personal files.
4. Log both the copy and the delete.

## Undo
To undo, read the day's CSV in reverse and move each `destination` back to `source`, logging `restore`. Deletes can't be undone, which is why they need a yes.

## Report
After each step: what changed, bytes moved or freed, verification result, and what's next.
