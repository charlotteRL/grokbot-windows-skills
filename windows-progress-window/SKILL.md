---
name: windows-progress-window
description: >-
  Use when a long background job runs on a user's Windows PC and they'd like a
  desktop window to watch its progress.
---
# Desktop progress window on Windows

Optional. The real work runs hidden in the background with its own log; this window only reads that log, so closing it never stops the job.

## Script
Write `progress-window.ps1` next to the job's logs. Loop every 5 seconds:
- Count finished rows in the job's CSV (skip the header) against the known total.
- Compute a headline number (for example GB saved = sum of src_bytes minus out_bytes).
- Check the job's done flag file and whether its PID is still alive.
- `Clear-Host`, then `Write-Progress -Id 1 -Activity '<job>' -Status "<done> of <total>, <x> GB saved" -PercentComplete <pct>`, plus a line with free space on C: and "Closing this window does not stop the work."
- When the done flag appears, show "ALL DONE" and stop looping.

Parse CSV with `Import-Csv` rather than splitting on commas, because paths can contain commas.

## Launch (visible, not hidden)
```powershell
$Host.UI.RawUI.WindowTitle = 'PC Cleanup Progress'  # inside the script
Start-Process powershell -ArgumentList "-NoProfile -ExecutionPolicy Bypass -File `"$script`""
```
Pass ONE quoted argument string. Record the PID so the window can be closed later with `Stop-Process -Id`.

## Tell the user
One line: the window is open, what it shows, and that closing it is safe.
