# Editing the timeline

## Trim the source

Drag the edges of the `V1 VIDEO` clip to choose the stage range. Arrow keys move
a focused trim handle by one video frame; hold `Shift` for ten frames. A pending
range appears above the timeline. Select **Apply trim** to create the trimmed
segment and rebuild analysis.

Applying trim is intentionally consequential: event times reset relative to the
new start, and detailed event/target corrections are rebuilt. The original media
is retained.

## Work with the waveform

On `A1 EVENTS`:

- Click or drag empty waveform space to scrub.
- Select a marker to open its editor and seek to it.
- Drag a marker to retime it.
- Right-click empty space to add a shot there.
- Right-click a non-beep marker for its delete action.
- With a non-beep event selected, `Delete` or `Backspace` removes it.

The beep can be retimed but cannot be deleted. Duration events are shown as ranges.

## Event types

- **Beep** — starts the displayed stage timer.
- **Shot** — may be assigned to a target and scored A, C, D, Mike, or No Shoot.
- **Reload** — a duration range describing a magazine change.
- **Slide rack** — a duration range; at completion, it ejects the chamber and
  feeds one magazine round when available.
- **Malfunction** — a duration range for the interruption.
- **Procedural** — a standalone −10-point penalty, not linked to a shot or target.

Select an event in the list to edit its type, exact time, duration where
applicable, optional note, target assignment, score, and accepted/rejected state.
**Mark false positive** keeps a detection visible but excludes it from the result;
**Restore event** accepts it again.

## Add missing events

Move the playhead to the required time and select the `＋` beside **Audio events**.
The new event can then be changed to shot, reload, slide rack, malfunction, or
procedural. For a missing shot, right-clicking empty waveform space is faster.

## Re-run detection

Open **Properties → Detect**:

- **Sensitivity** — increase to find weaker impulses; decrease to reduce candidates.
- **Minimum gap** — minimum spacing between shot candidates.
- **Beep search** — how much of the opening is searched for the start signal.
- **Beep minimum/maximum** — expected beep frequency band.

Select **Re-run detection** after changing settings. Manual events are retained,
but always review the resulting timeline and target assignments again.
