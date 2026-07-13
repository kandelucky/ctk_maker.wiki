# Object References (removed)

> **This feature was removed.** Object References existed in older CTkMaker versions; the CTkScript model replaced them.

What to use instead:

- **Reach a widget by name** — attach a script to the **window**; every widget on it is available as `self.window.<widget_name>`. See [[How Programming Works|How-Programming-Works]].
- **Logic for a single widget** — attach the script to that widget and use `self.widget`.

Old projects that declared Object References still open fine — the legacy data is simply ignored on load. Rebind your events to methods of an attached script.

---
**See also** — [[How Programming Works|How-Programming-Works]] · [[Event Handlers|Event-Handlers]] · [[Variables]]
