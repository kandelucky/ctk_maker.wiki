# Properties Panel

> Schema-driven editor for the selected widget. Each widget exposes its own grouped property list.

![Properties panel](images/properties-panel/01-main.png)

## Editors

| Type | Editor |
|---|---|
| Number | Inline field with drag-scrub |
| Boolean | Toggle |
| Enum | Dropdown |
| Color | Tint picker + eyedropper + saved colors |
| Multiline | Long text (textarea) |
| Font | Font picker (project cascade + system fonts) |
| Image | Project library + Lucide icons |
| Segment values | Editable list for segmented-button items |

## Groups & subgroups

Properties are grouped (Geometry, Rectangle, Colors…). Some subgroups have a master toggle (e.g. **Border** off → border properties hidden).

## Multi-select

When several widgets are selected, only common properties are editable. Mixed values show a placeholder.

## Reset & wiki

Right-click any row for **Reset to default**, cut/copy/paste, min/max. The **?** icon opens this widget's wiki page.

---
**See also** — [[Widgets]] · [[Selection]]
