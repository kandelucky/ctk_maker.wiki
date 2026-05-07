# Image

> Non-interactive image widget. Renders via `CTkImage` (Pillow-based) for HiDPI-correct rendering.

Wraps [`customtkinter.CTkImage`](https://customtkinter.tomschimansky.com/documentation/utility-classes/image).

<!-- TODO screenshot: ![Image](images/widgets/image/01-main.png) -->

## Properties

Groups appear in the panel in **Content → Layout → Visual** order.

| Group | Properties |
|---|---|
| Image | file path, preserve aspect |
| Tint | optional normal-state colour overlay (icon-style tint) |
| Geometry | `x`, `y`, `width`, `height` (= image pixel size) |
| Main Colors | background colour (transparent by default) |

> Exact set comes from the descriptor in `app/widgets/image.py`.

---
**See also** — [[Widgets]] · [[CTkLabel|CTk-Label]] · [[Image and Icon Library]]
