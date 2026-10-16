# The ZoomArc Editor

**The ZoomArc editor is a non-destructive timeline editor that opens automatically after each recording, with zooms already placed around your clicks.** You can adjust zooms, trim and split clips, style the frame and cursor, add text, shapes, images and a webcam bubble, then export — the original recording is never modified.

![ZoomArc editor: preview zoomed in on a click, settings panel and timeline with a zoom segment](https://raw.githubusercontent.com/wiki/prashantGit24/ZoomArc/images/editor-dark.png)

## Layout

- **Tools** (left) — Select, Zoom, Background, Cursor, Text, Shapes, Elements, Transitions.
- **Preview** (centre) — exactly what will be exported, including zoom, cursor and overlays.
- **Settings** (right) — background, frame, cursor and webcam options for the project or the selected item.
- **Header** — aspect ratio, export resolution, format and quality, undo/redo, keyboard shortcuts (?), theme and **Export**.
- **Timeline** (bottom) — tracks for Zoom, Video, Background, Camera, Text, Shapes, Elements and Audio.

## Timeline and tracks

- Drag an item to move it; drag its edges to trim.
- **Split** at the playhead (<kbd>S</kbd>), **Delete** (<kbd>Delete</kbd>), duplicate (<kbd>Ctrl</kbd>+<kbd>D</kbd>), copy/paste (<kbd>Ctrl</kbd>+<kbd>C</kbd>/<kbd>V</kbd>).
- Trim the video track to cut dead time; split it to remove a section from the middle.
- Each layer can be hidden or locked from its track label.
- Zoom the timeline with <kbd>=</kbd> / <kbd>-</kbd> (or <kbd>Alt</kbd>+scroll); reset with <kbd>\</kbd>.

## Zoom segments

- Created automatically from your clicks; **Re-detect clicks** rebuilds them.
- Add one at the playhead with <kbd>Z</kbd> or the Zoom tool.
- Each segment has a **zoom level**, **ramp-in** and **ramp-out** duration, and can **follow the cursor** or stay fixed on a point.
- **Frame** mode lets the recording grow to fill the whole canvas while zoomed; **Video** mode keeps it inside the padded frame.

See [Auto-Zoom and Cursor Engine](Auto-Zoom-and-Cursor-Engine) for how zoom and follow motion work.

## Background and frame

- **Background**: gradient presets, solid colour, your own image, or transparent (for alpha exports).
- **Frame**: padding, corner radius and shadow around the recording.
- **Aspect ratio**: Source, 21:9, 16:9, 16:10, 3:2, 4:3, 5:4, 1:1, 4:5, 3:4, 2:3, 10:16, 9:16 — the recording is fitted, never stretched.

## Cursor

![ZoomArc cursor settings: draw smoothed cursor, smoothing, size and custom cursor image](https://raw.githubusercontent.com/wiki/prashantGit24/ZoomArc/images/editor-cursor-panel.png)

- **Draw cursor** — ZoomArc redraws your cursor from the recorded data (the real cursor isn't in the video).
- **Smoothing** — 0% (default) replays your real movement exactly; higher values blend toward a smoothed glide.
- **Size** — cursor size stays constant on screen regardless of zoom.
- **Custom cursor image** — upload any image, click to set its hotspot, and optionally save it as your default.
- **Click highlights** — a ripple at every click.

## Text, shapes, images and webcam

- **Text** (<kbd>T</kbd>) and **Shapes** (<kbd>R</kbd>) — click on the preview to place; style and time them on the timeline.
- **Elements** (<kbd>E</kbd>) — add images such as logos or callouts.
- **Webcam** — shown as a bubble you can drag anywhere and resize; corner presets, mirror, and rounded or square shape.
- **Transitions** — fade background changes in and out.

## Light and dark theme

![ZoomArc editor in light theme](https://raw.githubusercontent.com/wiki/prashantGit24/ZoomArc/images/editor-light.png)

Toggle the theme with the sun/moon button in the header.

## Undo and history

Every edit is undoable: <kbd>Ctrl</kbd>+<kbd>Z</kbd> to undo, <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd> or <kbd>Ctrl</kbd>+<kbd>Y</kbd> to redo. See all shortcuts on [Keyboard Shortcuts](Keyboard-Shortcuts).
