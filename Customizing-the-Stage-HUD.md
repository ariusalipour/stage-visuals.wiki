# Customizing the Stage HUD

The public app includes the transparent **Stage HUD**. Preview and export use the
same settings and positions.

## Preview the composition

Switch the monitor from **Source** to **Composition**. Use `Ctrl` + mouse wheel
over the video to zoom at the pointer and select **Fit** to return to the complete
frame. Viewer zoom does not affect export framing.

## Choose visible elements

In **Properties → Overlay → Display**, independently show or hide:

- source video, timer, first shot, best/last split, and progress bar;
- ammo counter, event cards, target scoring, final summary, and hit-factor bar;
- `Powered by @MockaShoots` credit;
- social guide for sample renders.

The credit is shown by default and becomes a small centred footer inside the final
result panel. Full exports never include the sample social-media guide.

## Position and scale HUD groups

1. Use **Composition** mode and select **Move HUD**.
2. Drag a labelled handle to move that visible group.
3. Use arrow keys for 5-pixel steps or `Shift` + arrow for 20-pixel steps.
4. Right-click a handle to centre it horizontally/vertically, change its scale
   from 25% to 300%, or reset it to 100%.
5. Select **Move HUD** again when finished.

The event card is right-anchored, so longer messages expand to the left.

## Ammunition and timer presentation

- **Layout** — choose the broad centred or top-left starting arrangement.
- **Vertical offset** — move the overall HUD baseline.
- **Ammo label** — change the name shown with the ammo count.
- **Magazine capacity** and **Starting rounds** — set the initial magazine state.
- **Start chambered** — control the initial chamber state separately.
- **Maximum hit factor** — value represented by a completely full hit-factor bar.

## Colours

Choose colours for progress, timer, beep, shot, reload, and malfunction elements.
The transparent panels and final score sheet remain readable over changing video.

## Save reusable defaults

- **Save as default** stores every available display option, colour, ammunition
  setting, position, and scale for future projects.
- **Apply saved** applies your stored defaults to the current project.
- **Restore built-in** returns the current project to the shipped public preset.

Save the project separately after changing its HUD. Saved defaults affect future
projects and do not automatically rewrite existing saved projects.
