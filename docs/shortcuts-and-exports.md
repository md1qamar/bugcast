# Keyboard shortcuts and clean exports

Every shortcut below is the one the app actually binds in
`src/components/ScreenshotAnnotatorModal.tsx`; the export formats are the ones the exporters
write. Nothing here is aspirational.

## Annotator shortcuts

These work while the screenshot annotator is open. They are skipped when the focus is in a text
input or a textarea, so typing a caption never triggers them.

| Shortcut | Action | Notes |
| --- | --- | --- |
| `Ctrl`/`Cmd` + `Z` | Undo | Walks back one change to the layer list. |
| `Ctrl`/`Cmd` + `Shift` + `Z` | Redo | Same as the dedicated redo key below. |
| `Ctrl`/`Cmd` + `Y` | Redo | For users who expect Windows-style redo. |
| `Ctrl`/`Cmd` + `D` | Duplicate the selected layer | The copy is offset slightly so it does not hide the original. Requires a selection. |
| `Delete` or `Backspace` | Delete the selected layer | Requires a selection. |
| `Ctrl`/`Cmd` + `V` | Paste an image from the clipboard | Pasted images become a new overlay layer at their natural size. |

`Cmd` is accepted wherever `Ctrl` is listed, so the same table works on macOS.

## Exporting clean bug reports

### Screenshots (`.png`)

The annotator's **Download .png** button writes `bugcast-screenshot-<timestamp>.png`. The gallery's
per-shot download writes `bugcast-screenshot-<index>.png`. Both render the flattened scene at full
resolution — the shapes you drew are baked in, the selection handles and the editor chrome are not.

To keep a screenshot clean:

- Draw annotations on the exported copy, not by moving the app window: the export renders the scene,
  not the screen, so nothing outside the captured frame can leak in.
- Duplicate a shape with `Ctrl`/`Cmd` + `D` rather than re-drawing it, so a repeated callout stays
  pixel-identical.
- Delete a layer you are unsure about with `Delete` and undo with `Ctrl`/`Cmd` + `Z` — the layer list
  is the only source of truth, and undo restores it exactly.

### Recordings (`.webm`) and animations (`.gif`)

The recording export writes `bugcast-recording-<timestamp>.webm`; the GIF exporter produces an
animated `.gif` from the same recording. For a report a maintainer can read quickly:

- Trim to the moment of failure. A ten-second clip that starts three seconds before the bug reads
  better than a two-minute session.
- Prefer `.gif` when the bug is motion (a flicker, a stuck spinner, a jank) and `.webm` when you need
  the original timing or audio.
- Prefer a screenshot when a single frame carries the whole story — it is smaller, and it survives
  being pasted into an issue thread.

### Secrets are redacted before export

The redaction engine masks JWTs, API keys and database URIs before any export is written, including
the standalone `.html` bundle. Still read the exported file once before you attach it: redaction
matches known shapes, and a secret in an unusual format is not a shape it knows.

## A short checklist for a clean report

1. Record or capture only the flow that fails.
2. Annotate the frame that shows the failure, using `Ctrl`/`Cmd` + `D` for repeated callouts.
3. Export, then open the exported file and confirm nothing private is visible.
4. Attach the `.gif` or `.png` to the issue, plus the synced error timeline the export carries.
