---
name: windows-cache-cleanup
description: >-
  Use when clearing temp files and app caches on a Windows PC after the user
  approves which ones.
---
# Windows cache cleanup

Clear only the caches the user approved by name. Caches are not personal files, but still measure, log and report.

## Safe candidates (ask which)
- User temp `%TEMP%` (skip files modified in the last 24 hours and anything locked).
- Browser caches: Chrome/Edge `User Data\<Profile>\Cache`, `Code Cache`, `GPUCache`; Firefox `cache2`; Opera `Cache`. Never touch Cookies, Login Data, History, Bookmarks or extension storage. Close the browser first or skip locked files.
- App caches the app can rebuild: video-editor temp and proxy folders (for example Filmora `Download\Temp` and `MediaProxy`), Discord `Cache`/`Code Cache`, Steam `shadercache`, GPU installer caches (`NVIDIA\Downloader`, `AMD` installer folders).
- Windows items that need admin (Windows Temp, SoftwareDistribution\Download, Delivery Optimization, Recycle Bins of other users): ask before running as admin, or suggest the built-in Disk Cleanup / Storage Sense instead.
- Current user's Recycle Bin: emptying it is a permanent delete of personal files, so it needs an explicit yes.

## Steps
1. Measure each approved folder (bytes, files) and the drive's free space.
2. Delete contents, not the folder itself: `Get-ChildItem -LiteralPath $p -Force | Remove-Item -Recurse -Force -ErrorAction SilentlyContinue`. Count what failed because it was locked.
3. Log one line per folder to `Documents\cleanup-log-<date>.csv` with action `clear-cache`, the folder as source, empty destination, and bytes freed.
4. Re-measure free space.

## Report
Per folder: GB freed and anything skipped as locked. Total free space before and after.
