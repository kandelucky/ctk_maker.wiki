# How Programming Works in CTkMaker

> CTkMaker splits a CustomTkinter app into two layers — a **visual layer** you design on the canvas, and a **behavior layer** you write as your own Python scripts. This page is the single map of how the two connect.

## The two-layer model

| Layer | What it is | Where it lives | Who writes it |
|---|---|---|---|
| **Visual layer** | Widgets, properties, layout, bindings | `.ctkproj` files inside `assets/pages/` | You — by dragging on the canvas + editing Properties |
| **Behavior layer** | Scripts that run when events fire | `.py` files in the top-level `scripts/` folder | You — plain Python classes, in your editor of choice |

A **script** is a Python class that subclasses `CTkScript`. You **attach** it to an object — a single widget or the whole window — and bind events to its methods. The wiring ("this event → this script method") is stored in the `.ctkproj` file; it is **never written into your script**. CTkMaker never edits your scripts.

## The building blocks

| Block | Purpose | Scope | Detailed page |
|---|---|---|---|
| **Variables** | Shared values that several widgets read or write together (entry text, switch state, accent color). | Global = whole page · Local = one window | [[Variables]] |
| **Scripts (CTkScript)** | The behavior. A class you attach to a widget or the window; its public methods become the things events can call. | Widget-attach = one widget · Window-attach = the whole window | this page |
| **Events** | The bridge: bind a widget event (click, keypress, value change) to a public method of an attached script. | One method per bound event; multiple events allowed | [[Event Handlers\|Event-Handlers]] |

## Scope decides what a script sees (strict)

You choose what to attach a script to, and that alone decides what it can reach:

- Attach to a **widget** → the script knows **only that widget**, as `self.widget`. It has no `self.window` at all. Self-contained and reusable on any widget of that kind.
- Attach to the **window** → the script knows the **window**, as `self.window`, and reaches every widget on it by builder name (`self.window.submit_btn`). Use this for logic that coordinates several widgets (form logic).

There is no "knows-window" toggle — the attach point is the only switch.

## Lifecycle

Override only what you need; the defaults do nothing:

- `on_start(self)` — runs once after the object is built and its widgets exist. Initial state, focus, populating fields.
- `on_close(self)` — runs when the window closes, for any attached script. A cleanup notification (stop timers, save state); the window closes regardless.

## Script Variables — exposed fields

A script can expose settings to the builder. Declare a class-level `tk.Variable` annotation with **no value**:

```python
from __future__ import annotations

import tkinter as tk

from ctkmaker import CTkScript


class Counter(CTkScript):
    score: tk.IntVar       # exposed field
    title: tk.StringVar    # another one
```

Every object the script is attached to gets its own **`Counter (Script)`** group in the Properties panel listing those fields. Per field you either:

- **type an inline value** (text box, checkbox, or color swatch by type) — a fresh `tk.Variable` just for this object, or
- **🔗 link a project variable** — the picker is type-filtered (globals + this window's locals); linking means the *shared* variable, so widgets bound to it and the script stay in sync. A `str` field also accepts `color` variables.

The choice is saved in the `.ctkproj` — never written into your script. At runtime every field is already a live `tk.Variable` before `on_start` runs, so your code can `get()`, `set()`, or `trace_add` it right away; a field you leave unset simply gets its type's default (`tk.IntVar()` → `0`).

## A worked Login example

The visual layer holds two Entries (`username`, `password`), a Button (`submit_btn`), a Label (`status`), and a Switch bound to a local bool variable `var_remember`.

One script, attached to the **window** (so it can reach every widget):

```python
# scripts/login_form.py
from ctkmaker import CTkScript


class LoginForm(CTkScript):
    def on_start(self):
        self.window.status.configure(text="")     # clear the status line

    def submit(self):                              # bound to submit_btn's click
        email = self.window.username.get()
        if "@" not in email:
            self.window.status.configure(text="Invalid email")
            return
        if self.window.var_remember.get():         # variable read
            self.window.var_signed_in.set(True)     # variable write — fans out
```

In the builder: select the window → **Properties → Scripts → Add Script** → attach `LoginForm`. Then select `submit_btn` → **Events → On click → +** → pick `LoginForm` (window) → `submit`. Done — no stub written, no parameters, no glue.

A second script, attached to a **widget**, shows the strict scope — it never touches the window:

```python
# scripts/click_counter.py
from ctkmaker import CTkScript


class ClickCounter(CTkScript):
    def on_start(self):
        self.count = 0

    def bump(self):                                # bound to this button's click
        self.count += 1
        self.widget.configure(text=f"Clicked {self.count}")
```

| Line | What's at work |
|---|---|
| `self.window.username.get()` | Window-scope access to a widget by name |
| `self.window.var_remember.get()` | Variable read |
| `self.window.var_signed_in.set(True)` | Variable write (fans out to every bound widget) |
| `self.widget.configure(...)` | Widget-scope access (the counter knows only its button) |
| `submit` / `bump` | Methods bound to events |

You wrote only the classes. The `command=` kwarg, the imports, the instantiation, the scope injection — the exporter does all of that.

## How export ties it together

What CTkMaker emits when you export the page:

```python
from scripts.login_form import LoginForm     # one import per attached class


class MainWindow(ctk.CTk):
    def __init__(self):
        super().__init__()
        self.var_remember = tk.BooleanVar(value=False)
        self.var_signed_in = tk.BooleanVar(value=False)

        self._script_0 = LoginForm()           # one instance per attached script
        self._build_ui()
        self._script_0.window = self            # window-attach → self.window
        self._script_0.on_start()
        self.protocol(
            "WM_DELETE_WINDOW",
            lambda: (self._script_0.on_close(), self.destroy()),
        )

    def _build_ui(self):
        self.submit_btn = ctk.CTkButton(
            self, text="Sign In",
            command=self._script_0.submit,      # the event binding
        )
        ...
```

A **widget-attached** script gets `self._script_N.widget = self.<widget>` injected instead, and is called as `command=self._script_N.bump`.

**The export is self-contained.** The `CTkScript` base is inlined as a `ctkmaker.py` file next to the window, and your `scripts/` folder is copied alongside it — so `from ctkmaker import CTkScript` and `from scripts... import ...` resolve with no `pip install` of CTkMaker. The exported app is a plain CustomTkinter app you can run, read, and debug like any hand-written one.

## Editing with autocomplete

Press **Edit** next to an attached script (Properties → Scripts) and CTkMaker opens it in your editor with the **project folder as the workspace** — no manual "Open Folder…" needed. The project root is pre-scaffolded so everything resolves out of the box:

- `ctkmaker.py` — the same `CTkScript` base the exporter ships, so `from ctkmaker import CTkScript` resolves while you edit, not only after export.
- `pyrightconfig.json` — points Pylance / Pyright at the project, so imports and types check cleanly.

Inside a script, `self.widget` and `self.window` are typed as CustomTkinter classes — your editor autocompletes `self.window.title(...)`, `self.widget.configure(...)`, and every other CTk method as you type. (The strict scope still applies at runtime: a widget-attached script has no `self.window`, whatever the editor suggests.)

## Where to go next

| If you want to… | Read |
|---|---|
| Share values across widgets | [[Variables]] |
| See every event a widget exposes | [[Event Handlers\|Event-Handlers]] |
| See the full property schema for your widgets | [[Widgets]] |
| Understand what the exporter writes | [[Exporting Code\|Exporting-Code]] |
| Run the project as you build | [[Preview]] |

---
**See also** — [[Home]] · [[Getting Started\|Getting-Started]] · [[Window Properties\|Window-Properties]]
