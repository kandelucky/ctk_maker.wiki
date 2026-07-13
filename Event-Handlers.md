# Event Handlers

> Bind widget events (click, change, key press…) to public methods on your own `CTkScript` classes. The binding lives in the `.ctkproj` — CTkMaker never writes or edits your Python files.

<!-- TODO screenshot: ![Event Handlers](images/event-handlers/01-main.png) -->

## The model

Behavior comes from **scripts** — plain Python classes in the top-level `<project>/scripts/` folder that subclass `CTkScript`. You attach a script to a widget or to the window (Properties panel → **Scripts** group), then point events at its public methods — Unity `OnClick` style. See [[How Programming Works|How-Programming-Works]] for the full model.

```python
# scripts/counter.py
from ctkmaker import CTkScript

class Counter(CTkScript):
    def on_start(self):          # runs once after the object is built
        self.n = 0

    def increment(self):         # bind a button's command to this
        self.n += 1
        self.widget.configure(text=str(self.n))
```

Handler methods take **no forced parameters** — no `window` arg, no positional Tk `event` arg. Read state through the script's context instead: `self.widget` (widget-attached) or `self.window` (window-attached). Even value-passing commands (Slider, ComboBox…) call your method with no argument — read the current value from the widget or a bound [[variable|Variables]].

## Two event styles

| Style | Wire-up | Used by |
|---|---|---|
| `command` | Constructor kwarg (`command=…`) | Button, Switch, CheckBox, RadioButton, Slider, ComboBox, OptionMenu, SegmentedButton |
| `bind:<sequence>` | `widget.bind(seq, fn, add="+")` after construction | Entry / Textbox `<Return>`, `<KeyRelease>`, `<FocusOut>`; Label mouse / key events |

## Bind a handler

Prerequisite: a script attached to the widget or its window — Properties panel → **Scripts** group. The `+` on the **Add Script** row picks an existing class from `scripts/` or **✚ New script…** generates a skeleton file and opens it in your editor. Attaching decides scope: a widget script knows `self.widget`, a window script knows `self.window`.

Two paths to the same binding:

**Canvas right-click → Add handler ▸**
Cascade lists the widget's events; each opens a **Scripts** submenu — pick an attached script, then a method. One shot: the binding commits immediately.

**Properties panel → Events group**
Each event header has an outer `[+]` that adds an **Add target…** placeholder row; pick the target there, then the function. Hover any event header for a one-line description of when it fires plus any caveat.

## Unity-style action rows

Each bound action renders as one row under its event — target on the left, function on the right, parameter rows as children when the function carries args:

```
▾ command                                        [+]
   ✕ [ Counter ] ▾        [ increment ] ▾
```

- **Target box** — the attached `CTkScript` class. Its `▾` re-picks from the scripts attached to this widget and its window (`(this widget)` / `(window)` labels); changing the target resets the function.
- **Function box** — the chosen method. Its `▾` lists the class's public methods (lifecycle hooks `on_start` / `on_close` excluded). Reads `Pick function…` until you choose.
- **Parameter rows** — inline-edited values; Tab / Enter commits.
- **✕** — two-stage delete: first click clears the binding back to an `Add target…` placeholder; a second ✕ removes the row.

| Action | How |
|---|---|
| Add action | Outer `[+]` on the event header, or right-click the header |
| Pick target | `▾` on the target box → scripts attached to this widget / window |
| Pick function | `▾` on the function box → public methods of the target class |
| Open in editor | Double-click the target or function box, or right-click → **Edit** |
| Reorder | Right-click the row → **Move up / Move down** |
| Delete | `✕` (two-stage), or right-click → **Delete action** |

All of this edits only the `.ctkproj`. Unbinding never mutates your `.py` — the method stays in your script.

### Unresolved bindings

Detach a script (or rename its class / method in the file) and any binding still pointing at it turns **red** in the Events group. Unresolved bindings are dropped silently at export — re-pick the target or function to fix them.

## Default vs Advanced

Widgets with many bind events (CTkLabel has 16) split their event list:

- **Default** — the small set you usually want: `<Button-1>`, `<Double-Button-1>`, `<Enter>`, `<Leave>`, `<MouseWheel>`.
- **Advanced** — collapsible sub-group for rare events, high-frequency events, or events with a precondition:
    - `<Motion>`, `<Configure>` — fire at 60+ Hz; keep the handler cheap.
    - `<FocusIn>`, `<FocusOut>`, `<KeyPress>`, `<KeyRelease>` — require `takefocus=True` on the widget; nothing fires otherwise.

The same partition shows up in the canvas right-click cascade as a nested **Advanced ▸** submenu.

## Multiple actions per event

One event can run several methods in order. The exporter chains them as `lambda: (m1(), m2(), m3())` for `command=` events, or as separate `bind(seq, fn, add="+")` calls for bind-style events. Right-click → Move up / Move down changes the call order.

## Editor

**Edit [file.py]** on a Scripts-group row (or double-click / right-click → **Edit** on an action row) opens the script in your editor.

Configure in **Settings → Editor**:

| Preset | Notes |
|---|---|
| Auto | VS Code → Notepad++ → IDLE fallback chain |
| VS Code | Recommended; opens project folder + jumps to line |
| Notepad++ | Lightweight |
| IDLE | Always available — runs `python -m idlelib` |
| Custom | Free-form command with `{file}`, `{line}`, `{folder}`, `{python}` placeholders |

## Object Tree marker

A widget with at least one bound handler shows a **▶** glyph after its name in the [[Object Tree]].

## Preview & export

`Ctrl+R` (or `F5`) previews the project; `print()` output from your handlers lands in **View → Console**.

On export, every attached script becomes an instance on the window class — instantiated before the UI builds, scope-injected after, then started:

```python
from scripts.counter import Counter

class MainWindow(ctk.CTk):
    def __init__(self):
        super().__init__()
        self._script_0 = Counter()
        self._build_ui()
        self._script_0.widget = self.counter_label   # scope injection
        self._script_0.on_start()

    def _build_ui(self):
        self.button_add = ctk.CTkButton(
            self, text="+1",
            command=self._script_0.increment,
        )
```

Bind-style events wire after construction as `widget.bind("<Return>", lambda e: self._script_0.method(), add="+")`. Window scripts get `self._script_N.window = self` instead, and their `on_close` runs when the window closes. The export is self-contained: the `CTkScript` base ships as a `ctkmaker.py` sidecar and your `scripts/` folder is copied next to the generated `.py` — no CTkMaker install needed.

---
**See also** — [[How Programming Works|How-Programming-Works]] · [[Properties Panel]] · [[Variables]] · [[Settings]] · [[Exporting Code]]
