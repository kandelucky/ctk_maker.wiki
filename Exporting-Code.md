# Exporting Code

> Generate a runnable Python file from your design.

<!-- TODO screenshot: ![Export](images/exporting-code/01-main.png) -->

## Run export

**File → Export Python** — pick a destination `.py` (or `.zip`).

## Output

The export writes a **single Python file** alongside an `assets/` folder for any images/fonts your design references.

| Document | Becomes |
|---|---|
| First document | `ctk.CTk` subclass — the `__main__` entry point |
| Other documents | `ctk.CTkToplevel` subclasses — open from your code with `MyDialog(self)` |

A commented-out constructor line for each Toplevel is emitted in the `__main__` block, ready to copy into a handler. If your design uses the enhanced dropdown, a `scrollable_dropdown.py` helper is copied next to the output file. Design-time state — grid and snap settings, hidden/locked flags, groups, saved `.ctkcomp` components — never reaches the exported file.

## Variables

Properties bound to a [[Variables|variable]] become `tk.StringVar` / `IntVar` / `DoubleVar` / `BooleanVar` instances (the `color` type maps to `StringVar`) — clean two-way data flow with no extra wiring.

Page **globals** are emitted only on the main window class; Toplevels in the same file reach them via `self.master.var_X`. **Locals** live on their owning class. When a single Toplevel is exported on its own, its globals are flattened into locals so the file runs standalone.

## Scripts

Windows and widgets with attached script components (see [[How Programming Works|How-Programming-Works]]) import your `CTkScript` classes straight from the copied `scripts/` folder — one instance per attached component:

```python
from scripts.counter import Counter
…
self._script_0 = Counter()
self._build_ui()
self._script_0.window = self    # window-attach (a widget-attach gets .widget = self.<name> instead)
self._script_0.on_start()
self.protocol("WM_DELETE_WINDOW", lambda: (self._script_0.on_close(), self.destroy()))
```

Exposed fields are filled in the same spot — a field bound to a variable becomes `self._script_0.score = self.var_hp`, an inline value becomes `tk.StringVar(value="Hi")`, and anything else gets its tk default.

Events wire to script methods directly:

- `command=self._script_0.increment` — single action; multiple actions on one event chain in a single `lambda`
- `self.btn.bind("<Button-1>", lambda e: self._script_0.increment(), add="+")` — bind-style events (`<Return>`, `<FocusOut>`, …); multiple actions stack as repeated `bind(..., add="+")` calls

Bindings that no longer resolve (script detached after wiring) are dropped at export.

When at least one script is attached, the export also copies your top-level `scripts/` folder and writes a `ctkmaker.py` sidecar containing the `CTkScript` base (plus package markers so the imports resolve) — the result runs anywhere, with no CTkMaker install. Projects without scripts export exactly as before.

## Options

- **Open in editor** after export
- **Run preview** after export
- **Export as `.zip`** archive (Python file + `assets/` + helper, all in one)

---
**See also** — [[Windows and Dialogs|Windows-and-Dialogs]] · [[Event Handlers|Event-Handlers]] · [[How Programming Works|How-Programming-Works]] · [[Python Import]]
