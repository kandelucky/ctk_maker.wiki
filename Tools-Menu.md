# Tools Menu

> Power-user utilities for inspecting widgets and the underlying CTk library, plus animation and color helpers.

<!-- TODO screenshot: ![Tools menu](images/tools-menu/01-main.png) -->

## Inspect CTk Widget

Side-by-side comparison of the builder's property schema vs the raw CustomTkinter signature.

| Marker | Meaning |
|---|---|
| ✓ Exposed | Surfaced in the Properties panel |
| ⚠ CTk-only | Accepted by CTk but not editable here (typically runtime-only: `command`, `textvariable`) |
| ★ Builder helper | Builder-side extra (x/y, font_*, border_enabled toggle) |

Pick a widget from the palette-aligned dropdown to inspect.

## Transitions Demo

Animation playground — six tabs (Button / Card / Text / Loaders / Popups / Toasts) with 25+ ready-made demos sharing a single easing + duration control. **Generate code** exports any demo as a self-contained runnable `.py` — imports, easing functions, tween engine and a `__main__` runner included.

## Color Palette

Designer reference: 15 named palettes (muted variants, black/white mono, and popular schemes like Material, Tailwind, Nord, Dracula, Catppuccin) with 9 colors each. Click any swatch to copy its hex value.

---
**See also** — [[Properties Panel]]
