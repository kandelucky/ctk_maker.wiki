# Shape

> Decorative shape — Rectangle, Rounded, or Circle/Pill. Non-container display element.

🏗️ Work in progress.

**Descriptor:** `app/widgets/shape.py` · Renders as `CTkFrame` on export

## Geometry

## Shape

### Type (Rectangle / Rounded / Circle/Pill)

### Corner Radius

> - **Rectangle** — locked at `0`
> - **Rounded** — freely editable
> - **Circle/Pill** — auto-locks to `min(W, H) / 2` (square = circle, non-square = pill)

## Border

> Off by default. Toggle to enable thickness + color.

## Main Colors

### Fill

> Default: `#3f5c8a` (slate indigo)

## Container Behavior

> Shape is **not a container** — widgets cannot be dropped inside. Layout manager rows (layout_type, spacing) are hidden in the Properties panel.

---
**See also**
- [[Widgets]]
- [[CTkFrame]]
- [[Image]]
