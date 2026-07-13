# CTkTabview

> Container with tabs. Each tab holds its own set of child widgets.

Wraps [`customtkinter.CTkTabview`](https://customtkinter.tomschimansky.com/documentation/widgets/tabview).

<!-- TODO screenshot: ![CTkTabview](images/widgets/ctktabview/01-main.png) -->

## Properties

Groups appear in the panel in **Content → Layout → Visual → Behavior** order.

| Group | Properties |
|---|---|
| Tabs | tab names (one per line), initial tab, `tab_position` (Tab Bar Position), `tab_anchor` (Tab Bar Align) |
| Text | tab button `font`, `text_color` |
| Geometry | `x`, `y`, `width`, `height` |
| Rectangle | `corner_radius`, `border_width`, `border_color` |
| Main Colors | `fg_color` (frame), `segmented_button_fg_color`, `segmented_button_selected_color` |
| Button Interaction | `button_enabled` |

> Builder note: Tab View is a container — drop widgets straight into a tab on the canvas. Each tab keeps its own children, and the export wires them into the right tab automatically.

> Exact set comes from the descriptor in `app/widgets/ctk_tabview.py`.

---
**See also** — [[Widgets]] · [[CTkFrame|CTk-Frame]] · [CustomTkinter docs](https://customtkinter.tomschimansky.com/documentation/widgets/tabview)
