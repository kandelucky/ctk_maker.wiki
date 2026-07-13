# Projects

> Create, save, load. Recent files, autosave, recover from backup.

<!-- TODO screenshot: ![Projects](images/projects/01-startup.png) -->

## Create / Open

The startup dialog offers **New Project** or **Open Recent**. From the menu: **File → New** (`Ctrl+N`) or **File → Open** (`Ctrl+O`).

## Save

`Ctrl+S` saves; `Ctrl+Shift+S` saves as. The title bar shows a `●` while there are unsaved changes.

## Autosave & recover

Autosave writes a `.autosave` file at the configured interval (see [[Settings]] → Autosave). On next launch you're offered to recover if a newer autosave is found.

## File format

A CTkMaker project is a **folder**, not a single file. The folder is self-contained — pages, assets, scripts, components, backups and autosaves all live inside, so moving or copying it preserves the whole project.

```
MyProject/
├── project.json            ← marker + manifest (active page, font defaults)
├── assets/
│   ├── pages/*.ctkproj     ← one .ctkproj per page
│   ├── images/             ← image assets
│   ├── fonts/              ← bundled fonts
│   ├── icons/              ← icon assets
│   └── components/<slug>/  ← assets bundled by inserted components
├── scripts/                ← your CTkScript files (.py)
├── components/             ← saved components (.ctkcomp)
├── .backups/               ← rolling page backups
└── .autosave/              ← page autosaves
```

**Open** asks for a folder; the loader reads `project.json` and opens the active page.

**Legacy single-file projects** — pre-multi-page `.ctkproj` files still load. CTkMaker offers a one-shot conversion to the folder layout on first open.

---
**See also** — [[Windows and Dialogs|Windows-and-Dialogs]] · [[How Programming Works|How-Programming-Works]] · [[Exporting Code]]
