# Exporting Code

> Generate a runnable Python file from your design.

![Export](images/exporting-code/01-main.png)

## Run export

**File → Export Python** — pick a destination `.py` (or `.zip`).

## Output

The export writes a **single Python file** alongside an `assets/` folder for any images/fonts your design references.

| Document | Becomes |
|---|---|
| First document | `ctk.CTk` subclass — the `__main__` entry point |
| Other documents | `ctk.CTkToplevel` subclasses — open from your code with `MyDialog(self)` |

If your design uses the enhanced dropdown, a `scrollable_dropdown.py` helper is copied next to the output file.

Properties bound to a project [[Variables|variable]] become shared `tk.StringVar` / `IntVar` / `DoubleVar` / `BooleanVar` instances at the top of the generated class — clean two-way data flow with no extra wiring.

## Options

- **Open in editor** after export
- **Run preview** after export
- **Export as `.zip`** archive (Python file + `assets/` + helper, all in one)

---
**See also** — [[Forms and Documents]] · [[Python Import]]
