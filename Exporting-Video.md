# Exporting video

## Sample versus full export

**Sample** makes a short render for quickly checking HUD placement and the
optional social UI guide. **Export video** opens the delivery settings for a full
or custom-range render. Full exports never include the sample guide.

## Export settings

- **File name** — the `.mp4` extension is added when omitted.
- **Resolution** — 4K UHD 9:16, 1080p 9:16, or source-height 9:16.
- **Quality** — Draft, Standard, or High.
- **Include source audio** — retain or remove the clip audio.
- **Trimmed sequence** — export the complete applied trim.
- **Custom range** — enter start and end seconds within the trimmed sequence.

The dialog shows output dimensions, frame rate, duration, and format before you
queue the job. Higher resolution and quality require more processing time and disk
space. Start with a short Draft sample when checking a new layout.

## Background render queue

Select **Add to queue**. Exports run one at a time, and you may switch projects
without changing a job already queued or rendering.

Open **Exports** to see:

- **Now rendering** — current phase, progress, frame count, and cancellation.
- **Up next** — waiting jobs and removal controls.
- **Recent exports** — completed, failed, and cancelled results.

Use **Download** on a completed job to save the MP4. Keep Stage Visuals open while
rendering; closing the application stops active processing. Completed renders
remain on local disk, but an active job's status does not survive an app restart.

## Before sharing

Watch the exported file from start to finish and confirm:

- beep and final timer timing;
- shot, reload, rack, malfunction, and penalty cards;
- target results, Power Factor, points, hit factor, percentage, and placing;
- source audio and expected frame crop;
- HUD readability under platform UI elements.

If a render fails, preserve the project and see [[Troubleshooting]].
