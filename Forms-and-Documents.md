# Forms and Documents

> Main form vs Dialog forms, the All Forms dropdown, multi-document workflow.

![Forms](images/forms-and-documents/01-main.png)

## Main vs Dialog

A project has one **Main form** (the entry window) and any number of **Dialog forms** (modal/secondary windows).

## Add a Dialog

`Ctrl+M` or **Forms → Add Dialog**.

## All Forms dropdown

Toolbar dropdown listing every form in the project. Click to switch the active document.

## Form properties

Right-click the empty canvas → **Window/Dialog Properties**. Full reference: [[Window Properties|Window-Properties]].

## Rename a form

The form's [[Event Handlers|behavior file]] (`assets/scripts/<page>/<window>.py`) and its class header rename in lockstep — comments and method bodies stay intact.

## Delete a form

A confirmation dialog surfaces widget / variable / handler-line counts and offers two paths for the `.py`:

- **Delete** — routes the file to the OS recycle bin
- **Save copy** — moves it to `<project>/assets/scripts_archive/<page>/`

## Export

Each form exports as its own Python class. The Main form is the entry point. Forms with bound handlers also import their behavior file: `from assets.scripts.<page>.<window> import <Class>Page`.

---
**See also** — [[Projects]] · [[Window Properties|Window-Properties]] · [[Event Handlers|Event-Handlers]] · [[Exporting Code]]
