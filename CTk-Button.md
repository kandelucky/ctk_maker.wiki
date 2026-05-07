# CTkButton

> Clickable button with rounded corners, hover/pressed states, optional border, and text + icon composition.

Wraps [`customtkinter.CTkButton`](https://customtkinter.tomschimansky.com/documentation/widgets/button).

<!-- TODO screenshot: ![CTkButton](images/widgets/ctkbutton/01-main.png) -->

## Properties

| Group | Properties |
|---|---|
| Geometry | `x`, `y`, `width`, `height` |
| Rectangle | `corner_radius`, `border_width`, `border_color` |
| Interaction | `state`, `command` |
| Colors | `fg_color`, `hover_color`, `text_color`, `text_color_disabled` |
| Text | `text`, `font` |
| Icon | `image`, `compound`, `image_padding` |
| Alignment | `anchor` |

> Exact set comes from the descriptor in `app/widgets/ctk_button.py`.

## Corner Radius

Slides from `0` (rectangle) to `min(width, height) // 2` (circle when
square, pill when not).

<!-- TODO screenshot: ![Corner radius examples|207](images/widgets/ctkbutton/02-corner-radius.png) -->

- `60×60` + `corner_radius=30` → circle (calculator key)
- `200×40` + `corner_radius=20` → pill (action button)
- Circles side-by-side: keep `gap` ≥ 6 px (DPI scaling otherwise eats
  the space between them)

CTkMaker exports a patched `CTkButton` so rounded buttons keep the
exact `width × height` you set. The patched class is inlined into the
generated `.py` — no extra dependencies.

> **Watch out:** long text on a small round button overflows visually
> into the corner area. Reduce `font_size` or widen the button.

---
**See also** — [[Widgets]] · [[CTkSegmentedButton|CTk-Segmented-Button]] · [CustomTkinter docs](https://customtkinter.tomschimansky.com/documentation/widgets/button)
