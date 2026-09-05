# Troubleshooting

## Windows warns about an unknown publisher

The beta is unsigned. Download only from the official Stage Visuals release,
verify the SHA-256 checksum, and inspect the filename/version. Do not disable
Windows security globally. If you are not comfortable proceeding, use a later
signed release.

## The app does not open

Confirm that you downloaded the Windows x64 EXE or ZIP—not GitHub's Source code
archive. For portable use, extract the complete ZIP first. Quit any existing Stage
Visuals process and try again. Re-download and compare its checksum if files may
be incomplete or quarantined.

## Import or preview takes a long time

Large files are copied locally in chunks. Some codecs also require a compatible
preview proxy. Keep the app open and allow the progress indicator to finish.
Enough free space is required for the source, proxy, temporary files, and render.

If a clip remains incompatible, create an MP4 with H.264 video and AAC audio in a
trusted video converter, then import that copy.

## The beep is missing or wrong

Open **Properties → Detect**. Increase **Beep search** if the signal occurs later,
and set the minimum/maximum frequency band around the timer beep. Re-run detection.
If necessary, retime the detected beep marker manually.

## There are too many or too few shots

- Too few: increase **Sensitivity** or reduce **Minimum gap**.
- Too many: decrease **Sensitivity**, increase **Minimum gap**, or mark false positives.
- Missing one event: right-click the waveform at the correct time to add a shot.

Always listen and inspect visually after re-analysis.

## Targets or score are wrong

Automatic assignment uses timing only. Move/resize target ranges and assign shots
manually. Verify target type, Power Factor, result codes, No Shoot penalties,
procedurals, and the stop-plate hit. Stage percentage and position must be entered
from the official result.

## The HUD is missing or misplaced

Select **Composition**, confirm the desired Display toggles are enabled, and use
**Fit** to rule out viewer magnification. Enable **Move HUD** to reposition a group.
Use its right-click menu to centre or reset scale. **Restore built-in** resets the
current HUD if a saved layout is unusable.

## Export fails or stops

Keep the application open. Check free disk space, use a simple filename, try a
short Draft custom range, and confirm the source still exists in project storage.
Open **Exports** for the job error. Saving and reopening the project may clear a
transient UI state, but active queue state does not survive a restart.

## Get help

Search [Issues](https://github.com/ariusalipour/stage-visuals/issues) first. For a
new report, include the Stage Visuals version, Windows version, source dimensions,
frame rate and codec if known, steps to reproduce, and expected versus actual
behavior. Attach only media you are comfortable sharing publicly.
