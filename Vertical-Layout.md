# Vertical Layout

> A `CTkFrame` palette preset with `layout_type = vbox`. Children are stacked vertically and the frame manages their geometry.

![Vertical layout](images/vertical-layout/01-main.png)

Wraps [`customtkinter.CTkFrame`](https://customtkinter.tomschimansky.com/documentation/widgets/frame).

## Properties

| Group | Properties |
|---|---|
| Geometry | `x`, `y`, `width`, `height` |
| Rectangle | `corner_radius`, `border_enabled`, `border_width`, `border_color` |
| Main Colors | `fg_color` |
| Layout | `layout_type`, `layout_spacing` |

Per-child hints (set on each member): `stretch` (`fixed` / `fill` / `grow`).

> Exact set comes from the descriptor in `app/widgets/ctk_frame.py`.

---
**See also** — [[CTkFrame]] · [[Horizontal Layout]] · [[Grid Layout]]
