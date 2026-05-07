# Tools Menu

> Power-user utilities for inspecting widgets and the underlying CTk library.

<!-- TODO screenshot: ![Tools menu](images/tools-menu/01-main.png) -->

## Inspect CTk Widget

Side-by-side comparison of the builder's property schema vs the raw CustomTkinter signature.

| Marker | Meaning |
|---|---|
| ✓ Exposed | Surfaced in the Properties panel |
| ⚠ CTk-only | Accepted by CTk but not editable here (typically runtime-only: `command`, `textvariable`) |
| ★ Builder helper | Builder-side extra (x/y, font_*, border_enabled toggle) |

Pick a widget from the palette-aligned dropdown to inspect.

---
**See also** — [[Properties Panel]]
