# Windows and Dialogs

> Pages are built from windows. A window can be the main entry point or a dialog.

## Structure

Each page contains windows of two types:

|Type|Role|
|---|---|
|Main Window|Entry point of the page (one per page)|
|Dialog Window|Secondary or modal windows (zero or more per page)|

All windows share the same page-level assets (fonts, images, icons).

---

## Add a Dialog

`Ctrl+M` or **Window → Add Dialog**

Creates a new Dialog Window inside the current page.

---

## Switch between windows

**Window → All Windows**

Lists all windows in the current page. Click to switch the active window.

---

## Window properties

Right-click empty canvas → **Window/Dialog Properties**

Opens settings for the current window (geometry, behaviour, grid, snapping, colors).

See also: [[Window Properties|Window-Properties]]

---

## Rename a window

Renaming a window updates its name (and the class name in exported code). No script files are touched.

---

## Delete a window

Deletion shows a summary of the window's widgets and local variables, then asks for confirmation. Files in the project's `scripts/` folder are never touched.

---

## Export

Each window is exported as a separate Python class.

- Main Window → entry point of the page
- Dialog Windows → imported when needed

Attached CTkScript classes are imported from the project's top-level `scripts/` folder:

```
from scripts.<module> import <ScriptClass>
```

See [[Exporting Code|Exporting-Code]] for the full pipeline.

---

## See also

[[Pages]] · [[Window Properties|Window-Properties]] · [[How Programming Works|How-Programming-Works]] · [[Exporting Code]]