# CTkSegmentedButton

> A row of mutually-exclusive buttons — one active at a time.

Wraps [`customtkinter.CTkSegmentedButton`](https://customtkinter.tomschimansky.com/documentation/widgets/segmented_button).

<!-- TODO screenshot: ![CTkSegmentedButton](images/widgets/ctksegmentedbutton/01-main.png) -->

## Properties

Groups appear in the panel in **Content → Layout → Visual → Behavior** order.

| Group | Properties |
|---|---|
| Values | `values` (segments, one per line), initial selection |
| Text | `font`, `text_color` |
| Geometry | `x`, `y`, `width`, `height` |
| Rectangle | `corner_radius`, `border_enabled`, `border_width` |
| Main Colors | `fg_color`, `selected_color`, `selected_hover_color`, `unselected_color`, `unselected_hover_color` |
| Button Interaction | `button_enabled` |

> Exact set comes from the descriptor in `app/widgets/ctk_segmented_button.py`.

---
**See also** — [[Widgets]] · [[CTkButton|CTk-Button]] · [CustomTkinter docs](https://customtkinter.tomschimansky.com/documentation/widgets/segmented_button)
