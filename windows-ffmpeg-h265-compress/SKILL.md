---
name: windows-ffmpeg-h265-compress
description: >-
  Use when shrinking a user's videos on a Windows PC with ffmpeg H.265: a test
  encode, then a logged background batch that keeps originals until review.
---
# H.265 video compression on Windows

## Setup
- Find ffmpeg: `Get-Command ffmpeg`, else search `%LOCALAPPDATA%\Microsoft\WinGet\Packages\Gyan.FFmpeg*\*\bin\ffmpeg.exe`. If missing, install it with `winget install Gyan.FFmpeg`.
- GPU: `Get-CimInstance Win32_VideoController`. NVIDIA present: `-c:v hevc_nvenc -preset p5 -cq 28 -tag:v hvc1 -c:a copy`. Otherwise: `-c:v libx265 -crf 26 -preset medium -tag:v hvc1 -c:a copy`.
- Skip files already HEVC (`ffprobe -v error -select_streams v:0 -show_entries stream=codec_name -of csv=p=0`).
- Free-space floor: keep at least 15 GB free. Estimate output at ~30% of input and stop the batch if free space would fall below the floor.

## Test first
Encode one representative file, report sizes before and after, and ask the user to watch it before the batch.

## Batch (background, resumable)
Write a script that writes into a parallel `Compressed` folder as `<name>_h265.mp4`, skips outputs that already exist, and appends one CSV row per file (`time,source,src_bytes,output,out_bytes,exit`) built with `-f` formatting, then writes a `*-done.txt` flag at the end. Use `-nostdin -y -hide_banner -loglevel error`. Launch hidden:
```powershell
Start-Process powershell -WindowStyle Hidden -ArgumentList "-NoProfile -ExecutionPolicy Bypass -File `"$script`""
```
Pass ONE quoted argument string, not an array, when paths have spaces. Record the PID. Optionally open the progress window (see the windows-progress-window skill).

## Afterward
- Check every row: exit 0, output size above 0, and duration matches the source within a second (ffprobe `format=duration`). List failures.
- Keep originals until the user reviews. Removing them later is a permanent delete of personal files and needs an explicit yes; log each delete.

## Report
Files done and failed, GB before and after, % saved, and what the user should spot-check.
