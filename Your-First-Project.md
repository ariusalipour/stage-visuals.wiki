# Your first project

This order avoids redoing work after trimming or re-analysis.

## 1. Import footage

Open Stage Visuals and select **Import video**. Choose an MP4, MOV, or WebM clip.
Large files upload to the local editor in resumable chunks. If the source codec
cannot play directly in the preview, the app prepares a lightweight compatible
proxy; export still uses the original footage.

Wait for media inspection, waveform extraction, beep detection, and shot
candidates to finish. The new project opens automatically with suggested target
assignments.

## 2. Trim first

On the `V1 VIDEO` track, drag the left and right clip handles to set the stage
in and out points. Select **Apply trim** when the range is correct.

Applying a trim creates a new media segment, resets its timeline to `00:00`, and
rebuilds detection and target assignments. The original imported video remains
cached. Complete this step before detailed corrections whenever possible.

## 3. Correct the beep and events

Review the `A1 EVENTS` waveform and the event list from start to finish.

- Drag a marker to correct its time.
- Select a marker for exact time, type, duration, note, and acceptance controls.
- Mark unwanted detections as **false positive** instead of deleting them when
  you may want to restore them later.
- Add missing shots or other events at the playhead.

See [[Editing the Timeline]] for the complete event workflow.

## 4. Verify targets and scoring

Choose **Minor** or **Major** Power Factor, then open the **Targets** tab.
Use **Auto assign from splits** as a starting point, not as final truth. Set each
target to paper, steel, or stop plate; move or resize its range; assign shots; and
choose each shot result. Enter the official stage percentage and position if you
want them displayed in the final summary.

See [[Targets and Scoring]] for target rules and timer-stop behavior.

## 5. Set up the Stage HUD

Switch the monitor to **Composition**. In **Properties → Overlay**, select visible
elements, starting ammunition, hit-factor scale, and colours. Select **Move HUD**
to drag and scale individual groups. Use **Sample** to check a short result with
the optional social guide.

## 6. Save and export

Rename the project in the top bar and select **Save**. Select **Export video**,
choose the filename, resolution, quality, audio, and timeline range, then
**Add to queue**. Continue editing while the render runs and download it from
**Exports** when complete.
