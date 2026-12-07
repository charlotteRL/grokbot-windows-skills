---
name: windows-browser-memory-check
description: >-
  Use when a Windows PC feels slow from the browser: find which browser
  processes, tabs and extensions use the most memory and suggest fixes, without
  closing anything unasked.
---
# Browser memory check on Windows

## Measure (read-only)
- Per browser: sum WorkingSet64 and PrivateMemorySize64 of `chrome`, `msedge`, `firefox`, `opera`, `brave` processes, plus process counts.
- Per process role: read each process's command line (`Get-CimInstance Win32_Process -Filter "Name='chrome.exe'" | Select ProcessId,CommandLine`) and classify by `--type=renderer`, `gpu-process`, `utility`, and `--extension-process`. Show the top 10 by memory.
- Extensions: list installed extensions from each profile's `Extensions` folder and read only each extension's `manifest.json` name and version (never storage, cookies or login data). Match `--extension-process` renderers to extensions where the command line allows.
- For per-tab detail, point the user to the browser's own Task Manager (Shift+Esc in Chrome/Edge/Opera, `about:processes` in Firefox); you can't read tab titles safely from outside.
- Overall: total RAM, used %, and commit charge.

## Suggest
Plain-words fixes ranked by payoff: turn on Memory Saver / Sleeping Tabs, remove or disable heavy or duplicate extensions, close a specific heavy tab, turn off hardware acceleration only if the GPU process misbehaves, run fewer browser profiles at once.

## Rules
Don't close tabs, kill browser processes, or remove extensions without the user's yes. Don't read browsing history, cookies, passwords or extension data.

## Report
Top memory users with MB, which browser and extensions are heaviest, and two or three suggested fixes as an option card.
