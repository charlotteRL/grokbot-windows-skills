---
name: windows-monthly-health-check
description: >-
  Use for a periodic report-only health check of a Windows PC: free space,
  startup apps, new crashes and backup status, in one short report.
---
# Monthly Windows health check (report only)

Make no changes. Skip driver updates and network tuning entirely.

1. Connect: find the PC with ListMachines. If it's offline, report that one line and stop.
2. Free space: each fixed drive's free GB and %, and the change since the last report if a previous report file exists. Flag any drive under 15 GB free.
3. Startup apps: run the list part of the windows-startup-apps skill and report only what's new or re-enabled since last month.
4. Crashes: run the windows-crash-diagnosis gather step for the last 31 days; report counts of unexpected shutdowns (41/6008), BugChecks, and app crashes, with a one-line likely cause if there are any.
5. Backups: run the windows-backup-check skill and report each backup's last run and status.
6. Save the report as `Documents\cleanup-logs\health-<yyyy-MM>.md` on the PC (the only write allowed) so next month can compare.

## Report
Five or six plain lines: free space, startup changes, crashes, backups, and the one thing worth doing (as a suggestion). If everything looks fine, say so in one line.
