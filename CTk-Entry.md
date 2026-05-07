# CTkEntry

> Single-line text input field.

Wraps [`customtkinter.CTkEntry`](https://customtkinter.tomschimansky.com/documentation/widgets/entry).

<!-- TODO screenshot: ![CTkEntry](images/widgets/ctkentry/01-main.png) -->

## Properties

Groups appear in the panel in **Content → Layout → Visual → Behavior** order.

| Group | Properties |
|---|---|
| Content | initial text, `placeholder_text` |
| Text | `font`, `justify`, `text_color`, `placeholder_text_color` |
| Geometry | `x`, `y`, `width`, `height` |
| Rectangle | `corner_radius`, `border_width`, `border_color` |
| Main Colors | `fg_color` |
| Button Interaction | `state` (normal / readonly / disabled) |

> Exact set comes from the descriptor in `app/widgets/ctk_entry.py`.

---
**See also** — [[Widgets]] · [[CTkTextbox|CTk-Textbox]] · [CustomTkinter docs](https://customtkinter.tomschimansky.com/documentation/widgets/entry)
