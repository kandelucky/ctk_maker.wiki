# Preview

> Preview = Reality. The canvas already renders with the live CTk runtime — the preview window just runs it without editor chrome.

![Preview](images/preview/01-main.png)

## Buttons

| Button | Shortcut | What runs |
|---|---|---|
| Preview Active form | `Ctrl+P` | Just the active form |
| Preview (all forms) | `Ctrl+R` | Main form + all dialogs reachable from it |

## Console output

Preview launches in a separate console window, so any `print()` from your [[Event Handlers|behavior file]] stays visible alongside the UI.

## Closing

Close the preview window to return to the editor. Builder state is unchanged.

---
**See also** — [[Canvas Workspace]] · [[Event Handlers|Event-Handlers]] · [[Exporting Code]]
