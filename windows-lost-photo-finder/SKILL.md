---
name: windows-lost-photo-finder
description: >-
  Use when a user wants stray photos found on a Windows PC: scan for JPG, HEIC,
  PNG and RAW files outside Pictures, report counts and locations, and gather
  them into Pictures\Found only after a yes.
---
# Lost photo finder on Windows

## Scan (read-only)
- Extensions: .jpg .jpeg .heic .heif .png .cr2 .cr3 .nef .arw .dng .orf .rw2 .raf.
- Scan every attached fixed drive in the background with a log (big drives are slow). Skip Windows, Program Files, ProgramData, `AppData`, `$Recycle.Bin`, browser caches, game and app install folders, `node_modules`, and the user's Pictures folder itself.
- Ignore tiny files (under 50 KB, usually icons and thumbnails) and PNGs inside app or project folders unless the user wants them.
- Group results by folder: count, total size, oldest and newest date taken or modified. Flag likely duplicates (same size and hash).
- Note access-denied folders (for example another user's profile) and ask before taking ownership.

## Report
Total photos and GB, top folders with counts, how many are RAW, duplicates found, and a sample of folder names. Ask with an option card which folders to gather.

## Gather (only after a yes)
- Move, don't copy, into `Pictures\Found\<original-folder-name>\` so origins stay obvious. Keep 15 GB free if copying across drives.
- Follow the windows-logged-moves skill: one `move` line per file in `Documents\cleanup-log-<date>.csv`, no overwrites (add ` (2)`), verify count and bytes after cross-drive copies before removing originals.
- Never delete duplicates without an explicit yes.

## Report after
Files moved, GB, where they are now, and how to undo.
