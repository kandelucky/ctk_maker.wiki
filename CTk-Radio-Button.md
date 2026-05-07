# CTkRadioButton

> Mutually-exclusive choice button. Group members share a `variable` and have a unique `value`.

Wraps [`customtkinter.CTkRadioButton`](https://customtkinter.tomschimansky.com/documentation/widgets/radiobutton).

<!-- TODO screenshot: ![CTkRadioButton](images/widgets/ctkradiobutton/01-main.png) -->

## Properties

Groups appear in the panel in **Content → Layout → Visual → Behavior** order.

| Group | Properties |
|---|---|
| Text | `text`, `font`, `text_color` |
| Geometry | `x`, `y`, `width`, `height` |
| Dot | `radiobutton_width`, `radiobutton_height`, `corner_radius`, `border_width`, `border_color` |
| Main Colors | `fg_color`, `hover_color` |
| Button Interaction | `state`, hover effect, `variable`, `value` |

> Exact set comes from the descriptor in `app/widgets/ctk_radio_button.py`.

---
**See also** — [[Widgets]] · [[CTkCheckBox|CTk-Check-Box]] · [[CTkSegmentedButton|CTk-Segmented-Button]] · [CustomTkinter docs](https://customtkinter.tomschimansky.com/documentation/widgets/radiobutton)
