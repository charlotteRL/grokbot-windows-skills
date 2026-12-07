# Grok Bot Windows PC Skills

A small pack of Grok Bot skills that help an AI agent safely tidy up and check a Windows PC. The agent can free up space, sort files, check backups, look into crashes and trim startup apps. Every change is logged to a CSV file so it can be undone, and nothing is permanently deleted without your yes.

## The skills

- **pc-cleanup-getting-started**: first chat with a new user: connect the PC, explain approvals, run the first survey.
- **windows-disk-survey**: read-only scan of free space, big folders, caches, duplicates and old installers, ending in a safest-first plan.
- **windows-logged-moves**: move, copy or delete files with a CSV log, copy verification, a free-space floor and undo.
- **windows-cache-cleanup**: clear temp files and app caches the user picked.
- **windows-ffmpeg-h265-compress**: shrink videos with ffmpeg H.265 (test encode first, originals kept until review).
- **windows-lost-photo-finder**: find stray photos outside Pictures and gather them only after a yes.
- **windows-app-inventory**: read-only list of installed apps, sorted into daily use, dev tools, bloat, games and drivers.
- **windows-startup-apps**: list startup and background apps with impact, and disable picked ones reversibly.
- **windows-browser-memory-check**: find which browser processes and extensions use the most memory.
- **windows-crash-diagnosis**: read event logs and minidumps and explain crashes in plain words (read-only).
- **windows-backup-check**: check whether File History, OneDrive, Windows Backup or a backup app actually ran recently.
- **windows-monthly-health-check**: a short monthly report on space, startup changes, crashes and backups.
- **windows-progress-window**: an optional desktop window that shows a long background job's progress.

## Install in Grok Bot

1. Connect your Windows PC to Grok Bot (in the app: Settings > Computers).
2. For each skill you want, open its `SKILL.md`, paste the whole file into a chat with your bot, and ask it to save it as a skill with the same name as the folder.
3. Start with: "Survey my PC's disk space." The bot will use `windows-disk-survey` and offer a plan before changing anything.

Each folder is one skill: `<skill-name>/SKILL.md`. The skills refer to each other by name, so installing the whole pack works best.

## Safety

- **Nothing is permanently deleted without your yes.** Emptying the Recycle Bin or removing original files after a copy always needs your explicit approval.
- **Move, don't delete.** File changes are moves where possible, logged to `Documents\cleanup-log-<date>.csv` on the PC, and can be undone from that log.
- **Copies are verified** (file count and bytes) before any original is removed.
- **A 15 GB free-space floor** is kept during copies and video encodes.
- **Sensitive files are left alone.** Anything that looks like keys, passwords, wallets or `.env` files is flagged, never opened or moved.
- **Read-only by default.** The survey, inventory, crash, browser and backup skills change nothing. Admin rights, taking ownership and permission changes are only used after asking.
- Startup changes are made the same reversible way Task Manager does them, and the old setting is logged.

These skills are instructions for an agent, not a guarantee. Keep a backup of anything important before any cleanup.

## License

MIT. See [LICENSE](LICENSE).
