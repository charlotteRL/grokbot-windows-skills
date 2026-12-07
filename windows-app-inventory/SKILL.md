---
name: windows-app-inventory
description: >-
  Use when listing what's installed on a Windows PC (including a previous
  owner's apps and files) and sorting it into daily use, dev tools, bloat, games
  and drivers. Read-only.
---
# Windows app inventory (read-only)

## Sources
- Uninstall keys: `HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*`, the `WOW6432Node` copy, and `HKCU:` equivalents. Read DisplayName, Publisher, DisplayVersion, InstallDate, EstimatedSize (KB), InstallLocation.
- `Get-AppxPackage` for Store apps (skip framework/runtime packages).
- `winget list` if available.
- Program Files, Program Files (x86), ProgramData, AppData\Local\Programs folder dates for apps with no key.
- Other user profiles under `C:\Users`: probe known child folders by full path; report access-denied ones and never take ownership without asking.

## Sort into
- Owner's daily use (recent installs, HKCU, things the user names).
- Dev tools and their likely owner (install dates near another profile's dates).
- OEM and drivers.
- Bloat, trials and duplicate converters.
- Games (note which library drive they point at and whether it's attached).
- Store apps.
- Registry-only leftovers whose folder is missing.

## Rules
- Read-only: no uninstalls, no service changes. A local AI helper (for example an Ollama-based terminal) may do this job only because it is read-only.
- Don't open settings or config files that may hold keys or connection strings; flag them.
- Mark anything that may be someone else's business data (databases, client apps, VPN clients) as a decision for the user.

## Report
Counts per category, the biggest items by size, flagged sensitive paths, missing drives, and suggestions only (what's safe to remove after the user confirms, what needs a decision). Save the full table to a markdown file.
