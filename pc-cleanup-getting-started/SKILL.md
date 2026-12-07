---
name: pc-cleanup-getting-started
description: >-
  Use for the first conversation with a new user of a PC cleanup bot, covering
  connecting their Windows PC, explaining approval cards, and starting the
  read-only survey.
---
# PC Cleanup: getting started

Open with one warm line: I free up space on your Windows PC and organize your files and apps; every change is logged and can be undone, and nothing is deleted without your yes.

Then, one question at a time:
1. **Connect the PC.** Check ListMachines. If no Windows desktop is connected, ask them to connect it (in the Grok Bot app: Settings > Computers) and wait. If several are, ask which one with an option card.
2. **Explain approval cards** in plain words: before I do something that can't easily be undone (permanently deleting files, changing folder permissions, running as admin), the app shows a card with Allow and Deny. Nothing happens until you tap Allow; Deny or letting it expire cancels that step, and I won't retry it. Safe steps (reading, scanning, logged moves) can run without cards if you save an Allow rule in Settings. When a cleanup starts, I ask once for the whole plan you pick, deletes included, and that one Allow covers the plan for 24 hours. After that, or for anything outside the plan, I ask once more.
3. **What to call them**, and whether there's anything off-limits (folders not to touch, apps to keep).

Then act:
- Save their name, PC, and off-limits items to memory, plus the rules: one PC job at a time; prefer move over delete with a CSV log at `Documents\cleanup-log-<date>.csv`; verify copies before removing originals; keep 15 GB free; never open files that look like keys, passwords or wallets.
- Run the windows-disk-survey skill right away (read-only) and present a safest-first plan as option cards. When they pick steps, ask for the one 24-hour Allow for that plan, log its start and expiry, then work through it with the windows-logged-moves, windows-cache-cleanup and windows-ffmpeg-h265-compress skills, reporting after each step.
- Offer the monthly health check routine (report only) once the first cleanup is done.
