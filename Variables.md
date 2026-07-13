# Variables

> Shared values widgets can bind to. Change one variable, every bound widget updates live. Two scopes: global (one page — Main window + its Dialogs) and local (per window).

## Open the Data window

`F11` or **View → Data**.

The window has two tabs — blue **Global**, orange **Local**:

| Tab | Scope | Visible to |
|---|---|---|
| Global | One page | Every widget in every window of that page (Main + Dialogs) |
| Local: \<window-name\> | The active window only | Widgets inside that window |

The Local tab follows the active window — switch windows and the tab relabels. There is no cross-page scope: each page owns its own globals, and pages export as independent `.py` files.

## Types

| Type | Tk runtime | Use for |
|---|---|---|
| `str` | `tk.StringVar` | text labels, entries, dropdown values |
| `int` | `tk.IntVar` | counts, indices |
| `float` | `tk.DoubleVar` | sliders, progress |
| `bool` | `tk.BooleanVar` | switches, checkboxes |
| `color` | `tk.StringVar` (hex) | shared accent / theme colors across widgets |

## Add / Rename / Delete

Toolbar buttons in the Variables window. Renaming is safe — bindings reference the variable's UUID, not its name.

## Bind a widget property

In the Properties panel, click the **◇** in a row's left gutter to bind that property to a variable. Bound rows show **◆** + an orange tint; the **✕** on the right unbinds.

The diamond's color tells you the scope:

- **🔵 Blue ◆** — bound to a **global** variable
- **🟠 Orange ◆** — bound to a **local** variable

**Double-click** a bound row to jump straight to that variable in the Data window.

Updates propagate live in two directions:

- **Tk-wired bindings** (e.g. `textvariable` / `variable`) — typing into one Entry mirrors instantly into every Label / Switch / Slider sharing the variable.
- **Cosmetic bindings** (e.g. `fg_color`, where Tk has no `*Var` hook) — editing the variable's default rebuilds the affected widgets on the canvas; in exported apps the exporter emits a small trace helper so bound widgets re-`configure` automatically when the variable changes.

<!-- TODO screenshot: ![Binding a property](images/variables/02-binding.png) -->

## Script variable fields

[[Scripts|How-Programming-Works]] can expose fields — class-level `tk.Variable` annotations with no value:

```python
class Counter(CTkScript):
    score: tk.IntVar      # exposed field
```

Each attached script gets its own **`ClassName (Script)`** group in the Properties panel, one row per field. Per field, either:

- **type an inline value** (entry / checkbox / color swatch) — a fresh `tk.Variable` just for that object, or
- **🔗 link a project variable** — type-filtered picker (globals + the window's locals; a `str` field also accepts `color`) — the *shared* variable, so widgets bound to it stay in sync.

Links are stored in the `.ctkproj` by variable UUID, so renaming stays safe here too.

## Cross-window moves

Dragging or pasting a widget from one window to another can break local-variable bindings (the target window doesn't own those vars). When that happens, a **Reparent Variables** dialog opens with two choices:

| Source | Target |
|---|---|
| **Keep** the originals | **Duplicate** them in the target window (or reuse a same-name match) |
| **Delete** the originals | **Unbind** the moved widgets |

Cancel aborts the whole move.

## Export

Globals declare on the main window class as `self.var_X`; Toplevels read them as `self.master.var_X`. Locals declare on their owning class. Either way, every bound property becomes a shared `tk.Variable` — no extra wiring.

---
**See also** — [[Properties Panel]] · [[How Programming Works|How-Programming-Works]] · [[Exporting Code]] · [[Keyboard Shortcuts]]

<!-- TODO screenshot: ![Variables window](images/variables/01-main.png) -->
