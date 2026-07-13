# CTkRadioButton

> Mutually-exclusive choice button. Buttons that share the same `group` name form one exclusive set.

Wraps [`customtkinter.CTkRadioButton`](https://customtkinter.tomschimansky.com/documentation/widgets/radiobutton).

<!-- TODO screenshot: ![CTkRadioButton](images/widgets/ctkradiobutton/01-main.png) -->

## Properties

Groups appear in the panel in **Content → Layout → Visual → Behavior** order.

| Group | Properties |
|---|---|
| Text | `text`, `font`, `text_color` |
| Geometry | `x`, `y`, `width`, `height` |
| Dot | `radiobutton_width`, `radiobutton_height`, `corner_radius`, `border_width_unchecked`, `border_width_checked` |
| Main Colors | `fg_color`, `hover_color` |
| Button Interaction | `button_enabled`, hover effect, `initially_checked`, `group` |

> Exact set comes from the descriptor in `app/widgets/ctk_radio_button.py`.

---
**See also** — [[Widgets]] · [[CTkCheckBox|CTk-Check-Box]] · [[CTkSegmentedButton|CTk-Segmented-Button]] · [CustomTkinter docs](https://customtkinter.tomschimansky.com/documentation/widgets/radiobutton)
