# CTkComboBox

> Drop-down list combined with an editable text field.

Wraps [`customtkinter.CTkComboBox`](https://customtkinter.tomschimansky.com/documentation/widgets/combobox).

<!-- TODO screenshot: ![CTkComboBox](images/widgets/ctkcombobox/01-main.png) -->

## Properties

Groups appear in the panel in **Content → Layout → Visual → Behavior** order.

| Group | Properties |
|---|---|
| Values | `values`, default value |
| Text | `font`, alignment, `text_color` |
| Geometry | `x`, `y`, `width`, `height` |
| Rectangle | `corner_radius`, `border_width` |
| Main Colors | `fg_color`, `button_color`, `button_hover_color` |
| Dropdown Colors | `dropdown_fg_color`, `dropdown_hover_color`, `dropdown_text_color` |
| Dropdown Layout | `dropdown_offset`, `dropdown_button_align`, `dropdown_max_visible`, `dropdown_corner_radius`, dropdown border |
| Button Interaction | `button_enabled`, hover effect |

> Exact set comes from the descriptor in `app/widgets/ctk_combo_box.py`.

---
**See also** — [[Widgets]] · [[CTkOptionMenu|CTk-Option-Menu]] · [CustomTkinter docs](https://customtkinter.tomschimansky.com/documentation/widgets/combobox)
