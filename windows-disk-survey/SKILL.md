---
name: windows-disk-survey
description: >-
  Use when starting cleanup on a Windows PC: a read-only survey of free space,
  biggest folders, caches, duplicates, old installers, leftovers and media,
  ending in a safest-first plan.
---
# Windows disk survey (read-only)

Runs on the user's Windows PC through a machine-targeted Shell (PowerShell runs directly; never wrap in `powershell -Command`). Change nothing. The only thing you may create is a scratch folder like `$env:TEMP\pc-survey\` for scan output.

## Rules
- Add `-ErrorAction SilentlyContinue -Force` to scans and note access-denied paths instead of fixing them. Never take ownership or elevate without asking.
- Never open, hash or list the contents of anything that looks like keys, passwords, wallets, seed phrases, `.env` or API-key files. Record the path as "flagged, not touched".
- Long recursive scans: run them hidden in the background with a time cap and write to a log, then read the log:
  `Start-Process powershell -WindowStyle Hidden -ArgumentList "-NoProfile -ExecutionPolicy Bypass -File `"$script`""` (pass ONE quoted argument string, not an array, when paths have spaces).
- If a heavy job such as an encode is already running, keep the survey light or wait.

## Collect
1. Fixed drives: size, free GB, % free (`Get-CimInstance Win32_LogicalDisk -Filter DriveType=3`). Flag any drive under a 15 GB free floor. Note drives that apps reference but are not attached.
2. Biggest top-level folders on each drive, and inside the profile: Downloads, Videos, Documents, Desktop, Pictures, AppData\Local, AppData\Roaming, AppData\LocalLow. Top ~15 by size.
3. Caches and temp: `%TEMP%`, `C:\Windows\Temp`, browser caches (Chrome, Edge, Firefox, Opera), Windows Update download cache (size only), Recycle Bin (Shell.Application namespace 0x0a), crash dumps, Delivery Optimization, GPU driver installer caches, app caches (video editors, Discord, Steam shader cache).
4. Old installers: .exe/.msi/.iso/.zip over ~50 MB in Downloads and Desktop, with age.
5. Duplicates: group files over 100 MB by size, then confirm with `Get-FileHash` only for same-size candidates. Report reclaimable bytes.
6. App leftovers: Program Files, ProgramData and AppData folders whose app is not in the uninstall keys (best effort, mark "likely leftover").
7. Media: count and size of video files by folder, biggest 15 with codec via `ffprobe` if present. Note whether ffmpeg exists and whether an NVIDIA GPU exists (`Get-CimInstance Win32_VideoController`).
8. `hiberfil.sys`, `pagefile.sys`, and shadow storage size if readable without admin.

## Report
- Drive table, top folders, and each category with GB found and a rating: safe, review, or personal files.
- Flagged sensitive paths, failed or access-denied scans.
- A cleanup plan ordered safest first with estimated GB per step, offered as option cards so the user picks steps. Save the full survey to a dated markdown file on the agent's own computer (not the user's PC).
