# CTkFrame

> Generic rectangular container. Accepts child widgets.

Wraps [`customtkinter.CTkFrame`](https://customtkinter.tomschimansky.com/documentation/widgets/frame).

<!-- TODO screenshot: ![CTkFrame](images/widgets/ctkframe/01-main.png) -->

## Properties

Groups appear in the panel in **Layout → Visual → Behavior** order (Frame has no Content fields).

| Group | Properties |
|---|---|
| Geometry | `x`, `y`, `width`, `height` |
| Rectangle | `corner_radius`, `border_width`, `border_color` |
| Main Colors | `fg_color` |
| Layout | children geometry manager (`vbox` / `hbox` / `grid` / `place`) |

For pre-configured layout managers, see [[Vertical Layout]], [[Horizontal Layout]], [[Grid Layout]].

> Exact set comes from the descriptor in `app/widgets/ctk_frame.py`.

---
**See also** — [[Widgets]] · [[CTkScrollableFrame|CTk-Scrollable-Frame]] · [CustomTkinter docs](https://customtkinter.tomschimansky.com/documentation/widgets/frame)
