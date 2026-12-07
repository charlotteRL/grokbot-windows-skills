---
name: windows-backup-check
description: >-
  Use when checking whether a Windows PC's backups (File History, OneDrive,
  Windows Backup, a backup drive or backup app) actually ran recently. Report
  only; restart a failed backup only after a yes.
---
# Windows backup check

## Check each that exists
- File History: `Get-WinEvent -LogName 'Microsoft-Windows-FileHistory-Engine/BackupLog' -MaxEvents 20` for the last successful run and errors; config under `$env:LOCALAPPDATA\Microsoft\Windows\FileHistory\Configuration`. Note the target drive and whether it's attached.
- OneDrive: is `OneDrive.exe` running; which folders are backed up (`HKCU:\Software\Microsoft\OneDrive\Accounts\*` UserFolder, and Known Folder Move via Desktop/Documents/Pictures paths under `Shell Folders`); recent errors in `$env:LOCALAPPDATA\Microsoft\OneDrive\logs` file dates; files stuck with sync errors if visible.
- Windows Backup / system image: `wbadmin get versions` needs admin, so ask first; Windows Backup app state if present.
- Backup apps: Acronis, Macrium, WD Backup, Backblaze, iCloud, Google Drive for desktop. Check that the service/process runs and the newest log or event date.
- Backup drives: list removable/external volumes and the newest file date in their backup folders.
- System Restore: newest restore point date (`Get-ComputerRestorePoint`, may need admin).

## Judge
For each: Last successful run, age in days, and status: OK (within 7 days), Stale (over 7 days), Failing (recent errors), Not set up. Point out important folders (Desktop, Documents, Pictures, Videos) that no backup covers.

## Rules
Report only. Don't change backup settings. Restarting a failed backup or sync (for example starting OneDrive or kicking off File History with `FhManagew.exe -backupnow`) needs an explicit yes.

## Report
A short status table and the one thing to fix first.
