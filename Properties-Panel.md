# Properties Panel

> Schema-driven editor for the selected widget. Each widget exposes its own grouped property list.

<!-- TODO screenshot: ![Properties panel](images/properties-panel/01-main.png) -->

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
| Unit | Number + unit-suffix dropdown (e.g. Circular Progress text suffix) |

Rows with a fixed set of text choices (cursor, anchor, justify, …) use the **boxed-value** look: the value sits in its own boxed field with a separate small `▾` button at the right edge — `[ value ] … [ ▾ ]`. The same rhythm repeats in the Scripts, Script-Variables and Events groups below.

## Groups & subgroups

Properties are grouped per widget. Group order follows a **Content → Layout → Visual → Behavior** rhythm — the things you tend to set first (text, icon) sit at the top; size/position next; then visual chrome (corners, colors); then behavior toggles (cursor, focus). Some subgroups have a master toggle (e.g. **Border** off → border properties hidden).

## Hover tooltips

Hovering a label cell pops a tooltip with the row's purpose and constraints (e.g. "Auto Fit derives `font_size` from the box; the Size row disables while it's on"). Event-header rows show a one-line description of when the event fires plus any caveat — `<Motion>` and `<Configure>` warn about high frequency; `<FocusIn>` / `<KeyPress>` warn that they need `takefocus=True`.

## Multi-select

When several widgets are selected, only common properties are editable. Mixed values show a placeholder.

## Widget wiki

The **?** icon in the panel header opens the selected widget's wiki page.

## Variable bindings

Two ways to bind a property to a [[Variables|variable]]:

- **Click the ◇** in a row's left gutter — opens the bind menu directly.
- **Right-click the row** — menu with **Bind to variable ▸** (globals + this window's locals, filtered to compatible types, plus **Create variable…**), or **Unbind from: \<name\>** if already bound.

Bound rows show the variable's name in the value cell and a filled **◆** whose color reflects scope — **blue = global**, **orange = local** to the current window. The **✕** on the right unbinds. Updates propagate live to every widget bound to the same variable.

## Scripts group

Every object — any widget or the Window itself — carries a **Scripts** group for attaching [[How Programming Works|CTkScript]] classes. Each attached script is one row: its file location under `scripts/`, an **Edit [file.py]** action that opens it in your configured editor, and **✕** to detach. The **Add Script** row's `+` opens a picker of attachable classes from the project's top-level `scripts/` folder, plus **New script…** to create one on the spot.

Where you attach decides scope: a widget script sees `self.widget`, a window script sees `self.window`.

## Script Variables — "(Script)" groups

An attached script that exposes variable fields adds its own **`ClassName (Script)`** group. Each field row takes an inline value (entry / checkbox / color swatch) or binds to a project variable via the **🔗** button — the picker is filtered to matching types (globals + this window's locals). A bound field shows the variable's name in the standard color; a missing variable reads in orange.

## Events group

When a widget supports events, an **Events** group lands at the end of the panel. Each event header shows how many actions are bound (`no action` / `(2 actions)`) with a `[+]` to add one. Actions are Unity-style one-line rows — **target first, then function**: the target (an attached CTkScript class) sits boxed on the left, the function (a method of that script) boxed on the right, each with its own `▾` picker. The function box only lights up once a target is picked; parameter rows appear underneath when the chosen function takes arguments.

| Action | How |
|---|---|
| Add | `[+]` on the event header, then pick a target from the row's picker |
| Change target / function | `▾` on the respective box |
| Open in editor | Double-click a box, or right-click it → **Edit** |
| Reorder | Right-click row → **Move up / Move down** |
| Remove | `✕` on the row (two-stage), or right-click → **Delete action…** |

Widgets with many bind events (e.g. CTkLabel) split the list into a flat default block and a collapsible **Advanced** sub-group for rare / high-frequency / focus-gated events.

See [[How Programming Works|How-Programming-Works]] for the full scripting model.

## Local Variables group (Window selected)

Selecting the Window itself surfaces a read-only **Local Variables** group listing every variable scoped to the window. Right-click → **Open Variables window…** jumps straight to that entry.

---
**See also** — [[Widgets]] · [[Selection]] · [[Variables]] · [[How Programming Works|How-Programming-Works]]
