# Scripts Panel (removed)

> **This panel was removed.** The per-page Scripts panel and "library scripts" belonged to older CTkMaker versions; the CTkScript model replaced them.

How scripts work now:

- Your scripts are plain Python classes subclassing `CTkScript`, stored in the **top-level `scripts/` folder** of the project (shared by the whole project, sub-packages welcome).
- Attach a script to a widget or a window from **Properties panel → Scripts group** (`+ Add Script`), and edit it via the **Edit** button next to the attached entry.

See [[How Programming Works|How-Programming-Works]] for the full model.

---
**See also** — [[How Programming Works|How-Programming-Works]] · [[Event Handlers|Event-Handlers]] · [[Properties Panel|Properties-Panel]]
