# Reporting Bugs

> Send a bug report or feature request straight from the app — submit via GitHub or save as Markdown for email.

## Why this matters

CTkMaker is a one-person project, and good reports are what move it forward. A clear bug report — what you did, what you expected, what actually happened — saves hours of guessing and gets fixes shipped faster. Feature requests with a real use case behind them shape the roadmap. Either way, **thank you for taking the time to write one.**

**Please check the [open issues](https://github.com/kandelucky/ctk_maker/issues) first** — your report may already be there. If it is, a 👍 or a comment with extra context is more useful than a duplicate.

## Open the reporter

Toolbar button (far right) or `Help → Report a Bug`.

<!-- TODO screenshot: ![Toolbar button](images/reporting/01-toolbar-button.png) -->

## Pick a track

Bug Report (orange) or Feature Request (cyan). The **Browse open issues first →** link checks for duplicates — Ctrl/Cmd+Click to open in a new tab.

<!-- TODO screenshot: ![Picker](images/reporting/02-picker.png) -->

## Fill the form

**Bug:** Title · Severity · Reproducibility · Area · Description · Steps · Expected vs actual.
**Feature:** Title · Problem it solves · Proposed solution · Alternatives.

Fields marked `*` need 10+ words. Environment (OS, Python, CTkMaker, customtkinter, Tk, screen) is auto-detected. Use **← Change mode** to switch tracks.

<!-- TODO screenshot: ![Bug form](images/reporting/03-bug-form.png) -->

<!-- TODO screenshot: ![Feature form](images/reporting/04-feature-form.png) -->

## Submit

Press **Report** to choose a route:

- **On GitHub** — *Open in Browser* (pre-filled issue) or *Copy URL*
- **By Email** — *Save as File...* writes a `.md`; **Copy** grabs the destination address

The same templates are also reachable from GitHub's **Issues → New issue**.

<!-- TODO screenshot: ![Submit dialog](images/reporting/05-submit-dialog.png) -->

<!-- TODO screenshot: ![GitHub templates](images/reporting/06-github-templates.png) -->

## Attachments

Drag a screenshot or video into a textarea — works on the GitHub page after submit and in most email clients.

## If the app crashes

A crash dialog opens automatically with the full traceback in a scrollable text area. Two buttons help you turn it into a useful bug report:

| Button | What it does |
|---|---|
| Copy traceback | Copies the traceback to the clipboard |
| Open log file | Opens `%TEMP%/ctkmaker_crash.log` in your default editor |

Paste the traceback into the **Description** field of the bug form (after the steps that caused the crash). The log file accumulates every crash since first launch — handy if a problem only happens on startup.

Both startup crashes and crashes inside the running app route through the same dialog, so nothing vanishes silently — even when CTkMaker is launched via a `pythonw.exe` shortcut without a console.

---
**See also** — [[User Guide]] · [[Keyboard Shortcuts]]
