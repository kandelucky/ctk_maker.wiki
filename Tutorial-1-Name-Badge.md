# CTkMaker Tutorial 1 — "Name Badge"

> Build a live "name badge" app with **no code at all** — using Variables and Bindings. A hands-on first tour of projects, widgets, components, and the Data window.

In this tutorial we'll build a small application: you type a name into a field, pick a font size with a slider, turn on Bold with a switch — and the preview updates live.

We'll build the app in two versions, so you learn both approaches:

- **No Code Version** — behavior driven entirely by Variables + Bindings, without any code
- **Code Version** — the same behavior built with CTkScript and Events

Along the way you'll cover: creating a project, the workspace, adding widgets and their properties, the Components library, Variables, and Binding.

---

## 1. Creating a new project

[![](images/tutorials/name-badge/01-create-new-project.png)](images/tutorials/name-badge/01-create-new-project.png)

Open CTkMaker. You're greeted by the start window: on the left is **Recent** — the list of recently opened projects, and on the right is the **New Project** form.

1. **Name** → `NameBadge Tutorial`. This also becomes the project folder's name.
2. **Save to** — where the project will be created. The full path where the project will land is shown in grey below the field.
3. **Device** and **Screen Size** — ready-made presets that fill in the **Width / Height** fields. You can also enter a custom size. Leave them as they are for now — we'll resize the window later in the builder.
4. Click **+ Create Project**.

The project is created with one page (**MainPage**) and one main window on it (**Main Window**).

## 2. The workspace

[![](images/tutorials/name-badge/02-workspace-overview.png)](images/tutorials/name-badge/02-workspace-overview.png)

Before we build anything, let's get familiar with the builder's main zones (numbers are on the image):

1. **Widget Palette** (left) — two tabs: **Widgets** and **Components**. On the Widgets tab, widgets are grouped: Display, Controls, Containers, Layouts, Indicators. At the top is a search field — type a name to quickly find what you need.
2. **Canvas** (center) — this shows all the windows of the page. Each window has its own title bar (chrome) with buttons and a bottom bar labeled `● Live — click to ghost (screenshot mode)` — we'll use this later.
3. **Object Tree** (top right) — the hierarchy of the selected window's widgets: name, type, order. At the top is a type filter and search. Next to it is the **History** tab — the action history.
4. **Properties panel** (bottom right) — the parameters of the selected object: **Name**, **Desc**, and a Property/Value table grouped by section. Next to it is the **Assets** tab (images, fonts, icons).
5. **Console** (bottom) — when you run the Preview, the program's output and errors appear here. Filters: Info / Warn / Error / Debug.

## 3. Changing the window size

[![](images/tutorials/name-badge/03-window-size.png)](images/tutorials/name-badge/03-window-size.png)

First let's get to know the canvas's three tools — the buttons in the top-left corner (framed in red on the image):

- **Edit (Q)** — the main working tool. Click to select a widget; resize handles appear and the Properties panel fills in completely. This tutorial's steps assume exactly this mode.
- **Select (W)** — the arrow, for quick selection. Click to select and drag to move widgets, but the properties don't clear — the panel only shows the name and an **Edit** button. If an object is selected but its properties aren't showing, this is the button that helps you.
- **Hand (E)** — the "hand," for panning the canvas. It only moves the view — you can't select anything.

To reach the window's properties, click an **empty spot** on the window, or click the ⚙ button in the window's top bar. Note: on the right panel the **Properties tab must be active** — if you're on Assets, you won't see the properties.

At the top of the panel you'll see `__window__` and `Main Window` in the Name field — meaning the window is selected, not some widget.

1. Open the **Geometry** group → **Size**.
2. **W** → `420`, **H** → `380`.

Here you'll also see the window's other properties: **Behaviour** (Resizable X/Y — whether the size can change in the running app; Frameless), **Builder Grid**, and **Snap & Alignment** — the latter two are builder helpers only and don't make it into the running app.

## 4. Adding widgets

[![](images/tutorials/name-badge/04-add-widgets.png)](images/tutorials/name-badge/04-add-widgets.png)

There are four ways to add a widget:

1. **Widget menu** — in the main menu, **Widget** → group → widget name. It's added at the default spot.
2. **Click a palette item** — same result; on consecutive clicks each new one appears slightly offset so they don't overlap.
3. **Drag from the palette** — the most precise way: the widget appears exactly where you drop it.
4. **Right-click on the window** → **Add Widget** → choose a type. The widget appears at the click location.

The first three ways add the widget to the **active** window. We only have one window for now, so you don't need to worry about that.

We'll need four widgets in total: **Label**, **Entry**, **Slider**, **Switch**. We'll add them one by one: add one, immediately set its properties per the next section, and only then move on to the next. The exact position doesn't matter — we'll specify positions with numbers.

## 5. Widget properties

Add a widget, select it, and in the Properties panel set the values given below — and so on for all four, in turn.

First, two words about the **Name** field: this is the widget's identifying name — it's shown by this name in the Object Tree, and the code in the Code Version refers to it by this same name. That's why we name it in Latin letters, without spaces, using underscores.

### 5.1 Label — preview

[![](images/tutorials/name-badge/05-label-properties.png)](images/tutorials/name-badge/05-label-properties.png)

| Group | Field | Value |
|---|---|---|
| — | Name | `preview_label` |
| Text | Label | `Your Name` |
| Geometry → Position | X / Y | `30` / `40` |
| Geometry → Size | W / H | `360` / `100` |

The Text group also holds the font parameters — **Font**, **Size**, **Style** (B/I/U/S), and text colors. We won't change anything yet: we'll control size and Bold with variables later.

### 5.2 Entry — the name input field

[![](images/tutorials/name-badge/06-entry-properties.png)](images/tutorials/name-badge/06-entry-properties.png)

| Group | Field | Value |
|---|---|---|
| — | Name | `name_entry` |
| Content | Placeholder | `Enter Your Name...` |
| Content | Initial Text | *(leave empty)* |
| Geometry → Position | X / Y | `30` / `180` |
| Geometry → Size | W / H | `360` / `30` |

**Placeholder** is the hint text that shows in light grey in an empty field; **Initial Text** is the actual starting text. It's Initial Text that we'll bind to a variable shortly.

### 5.3 Slider — the font size control

[![](images/tutorials/name-badge/07-slider-properties.png)](images/tutorials/name-badge/07-slider-properties.png)

| Group | Field | Value |
|---|---|---|
| — | Name | `size_slider` |
| Value Range | Min | `14` |
| Value Range | Max | `48` |
| Value Range | Steps | `34` |
| Value Range | Initial Value | `24` |
| Geometry → Position | X / Y | `30` / `240` |
| Geometry → Size | W | `360` |

**Steps = 34** because 48 − 14 = 34 — this way the slider stops exactly on whole numbers (14, 15, 16 … 48).

### 5.4 Switch — the Bold toggle

[![](images/tutorials/name-badge/08-switch-properties.png)](images/tutorials/name-badge/08-switch-properties.png)

| Group | Field | Value |
|---|---|---|
| — | Name | `bold_switch` |
| Text | Label | `Bold` |
| Geometry → Position | X / Y | `30` / `300` |

## 6. Renaming the window

[![](images/tutorials/name-badge/09-rename-window.png)](images/tutorials/name-badge/09-rename-window.png)

Since we're building this app in two versions, the windows need clear names.

1. Select the window (click an empty spot, or use ⚙).
2. **Name** → `No Code Version`.

The name changes immediately in the window's chrome too. The `*` next to the name is the sign of an unsaved change.

## 7. Saving

Save the project: **Ctrl+S** or File → Save. The `*` disappears from the chrome.

## 8. A second window via a Component

Now we need a second window with exactly the same design, for the Code Version. There's a quick duplicate too — right-click the window → **Duplicate Window** — but we'll use CTkMaker's **Components** system: we'll save the whole window as a component and place it again. The reason is simple: Duplicate leaves the copy only on this page, whereas a Component is a saved design that you can easily reuse across any project — the library is shared across all projects — and with **Export… / Import…** you can share it with others, even the whole world.

### 8.1 Opening the Components panel

[![](images/tutorials/name-badge/10-components-panel.png)](images/tutorials/name-badge/10-components-panel.png)

At the top of the palette, switch to the **Components** tab. At the top is **Library actions** — the menu for managing the library, and below it is the list of saved components (empty for now).

### 8.2 A new folder in the library

[![](images/tutorials/name-badge/11-library-new-folder.png)](images/tutorials/name-badge/11-library-new-folder.png)

To keep the library tidy, let's give this tutorial's components their own folder:

1. **Library actions** → **New Folder…**
2. Name → `NameBadge`.

### 8.3 Saving the window as a component

[![](images/tutorials/name-badge/12-save-window-as-component.png)](images/tutorials/name-badge/12-save-window-as-component.png)

Right-click an empty spot on the window → **Save Window as Component**.

### 8.4 Name and folder

[![](images/tutorials/name-badge/13-component-name-and-folder.png)](images/tutorials/name-badge/13-component-name-and-folder.png)

The **Save as component** dialog opens:

1. **Name** → `Code Version` — on insertion this will also become the new window's name.
2. **Folder** → choose `NameBadge`.
3. **Save**.

### 8.5 Inserting the component

[![](images/tutorials/name-badge/14-insert-component.png)](images/tutorials/name-badge/14-insert-component.png)

In the Components panel, inside the `NameBadge` folder, **(Window) Code Version** has appeared — the `(Window)` prefix means this is a whole-window component and not a single widget. Drag it onto an empty spot on the canvas.

A second window, `Code Version`, appears on the canvas — with the same four widgets. This is an **independent copy**: a change in one window is not reflected in the other.

[![](images/tutorials/name-badge/15-two-windows.png)](images/tutorials/name-badge/15-two-windows.png)

Save the project again (**Ctrl+S**).

## 9. Setting the second window aside

[![](images/tutorials/name-badge/16-minimized-window.png)](images/tutorials/name-badge/16-minimized-window.png)

We'll come back to the Code Version later — for now we'll work on the No Code Version, and it shouldn't be in the way. Collapse it: the ∨ button in the chrome (or right-click → **Minimize Window**) — the window collapses into a small tab on the canvas's bottom bar. Clicking the tab expands it again.

## 10. The first Variable and Binding

We've reached the main concept that the No Code Version rests on.

A **Variable** is a named, typed value that lives independently of widgets. A widget's property can **bind** to a variable — and when the variable changes, every widget bound to it updates immediately. There are two scopes: **Local** — visible only within one window, and **Global** — visible across all windows of the page.

Let's make the first binding: store the Entry's text in a variable.

### 10.1 The Binding menu

[![](images/tutorials/name-badge/17-bind-initial-text.png)](images/tutorials/name-badge/17-bind-initial-text.png)

Select `name_entry` on the No Code Version. In Properties, to the left of **Content → Initial Text** there's a small **◇ diamond** — this is the binding button. The same diamond sits next to almost every property — meaning they too can bind a variable.

Click the ◇ next to Initial Text.

### 10.2 A new local Variable

[![](images/tutorials/name-badge/18-create-local-variable.png)](images/tutorials/name-badge/18-create-local-variable.png)

A menu opens: **Bind to variable** → the list is empty for now (*no variables yet*), and below are two actions — **+ Create new global variable…** and **+ Create new local variable…**

Choose **+ Create new local variable…** — Local because only this window needs this value.

### 10.3 Name, type, default value

[![](images/tutorials/name-badge/19-variable-dialog.png)](images/tutorials/name-badge/19-variable-dialog.png)

In the **Create local variable + bind** dialog:

1. **Name** → `var_name`
2. **Type** → `String` (a text value)
3. **Default** → *(leave empty)* — so that on launch the field is empty and the Placeholder shows.
4. **OK**.

### 10.4 The result

[![](images/tutorials/name-badge/20-variable-bound.png)](images/tutorials/name-badge/20-variable-bound.png)

In place of the Initial Text value it now says `var_name`, and the diamond has filled in — **◆**. Note the color: the diamond is **carrot orange**, because the variable is **local**; for a global variable it would be **blue**. These colors work the same way throughout the builder — at a glance you can tell what scope of variable is bound.

The Entry's initial text now comes from `var_name`. Since the variable is empty, the Placeholder text — `Enter Your Name...` — still shows in the field. To remove a binding there's an ✕ button next to the value.

## 11. Binding the Label's text to the same variable

[![](images/tutorials/name-badge/21-bind-label-text.png)](images/tutorials/name-badge/21-bind-label-text.png)

Now the main trick of the No Code version: we bind `preview_label` to the same variable the Entry sits on.

1. Select `preview_label`.
2. The ◇ diamond of **Text → Label** → **Bind to variable** → choose `var_name`.

The Label's text disappears from the canvas — this is normal: the text now comes from `var_name`, which is still empty. The key thing here is that the Entry and the Label look at one and the same variable: the Entry writes into it, the Label reads from it — we need no intermediary code at all.

> **Tip:** A binding can be removed at any time — click the ◆ diamond → **Unbind from: var_name**. The text returns, but with the standard `CTkLabel` text and not your old caption.

## 12. Binding the Slider to the font size

[![](images/tutorials/name-badge/22-bind-slider-size.png)](images/tutorials/name-badge/22-bind-slider-size.png)

Now the size. Again there are two steps: first store the slider's value in a variable, then bind the label's font size to the same one.

1. Select `size_slider` → the ◇ diamond of **Value Range → Initial Value** → **+ Create new local variable…** → Name → `var_size`, Type → `Integer`, Default → `24` → **OK**.
2. Select `preview_label` → the ◇ diamond of **Text → Size** → **Bind to variable** → choose `var_size`.

Dragging the slider changes `var_size`, and the label's font follows immediately.

## 13. The Switch's state in a variable

[![](images/tutorials/name-badge/23-bind-switch-toggle.png)](images/tutorials/name-badge/23-bind-switch-toggle.png)

Next is the toggle. The switch's on/off state is a separate property:

1. Select `bold_switch` → open the **Button Interaction** group → find **Initially On**.
2. The ◇ diamond → **+ Create new local variable…** → Name → `var_bold`, Type → `Boolean`, Default → leave off (**False**) → **OK**.

False because the app should start with Bold off — just as the switch appears on the canvas.

## 14. Binding the Label's Bold

1. Select `preview_label` → expand the **Style** group under **Text**.
2. The ◇ diamond of **Bold** → **Bind to variable** → choose `var_bold`.

Now the switch and the label's weight are tied to one variable: turn the switch on → `var_bold` becomes True → the text goes bold. All three of the label's bound properties (Label, Size, Bold) are shown together in the next section's image — all three have a carrot-orange ◆.

## 15. The Data window — managing variables

[![](images/tutorials/name-badge/24-data-window.png)](images/tutorials/name-badge/24-data-window.png)

Up to now we've been creating variables from the binding menu. To view and manage them all at once, there's the **Data window**. Two ways to open it:

- The **`{}`** icon in the window's top bar (carrot-orange arrow on the image), or
- The **(x) Data** button on the canvas's top bar (blue arrow).

A window opens with two tabs: the current page's **Global** variables (blue) and the current window's **Local** variables (carrot orange). Go to the **Local** tab — here all three of our variables appear: name and type, Default value, and a **Used by** column — how many places it's bound in. With the **+ Add / Edit / Duplicate / Delete** buttons you can create a new one, edit an existing one, duplicate, and delete, right here.

> **Tip:** Local variables declared in a window also appear in the window's own Properties — in the **Local Variables** group.

## 16. Let's run the Preview

[![](images/tutorials/name-badge/25-preview-save-copy-png.png)](images/tutorials/name-badge/25-preview-save-copy-png.png)

Press the green **Play** button on the canvas's top bar (or the shortcut: **F5** / **Ctrl+R**).

Type a name → the label changes live; drag the slider → the size changes; turn on the switch → Bold turns on. Everything works — and we haven't written a single line of code.

If you like, give `preview_label` a background color too — it makes for a prettier badge. The Preview window also has two buttons at the top: **Save PNG (F12)** — saves an image of the running app to a file, **Copy PNG (F11)** — copies it to the clipboard.

## 17. Export

The final step — exporting the application as a standalone file.

First **save the project** (Ctrl+S) — saving is required: CTkMaker won't export an unsaved project.

[![](images/tutorials/name-badge/26-export-dialog.png)](images/tutorials/name-badge/26-export-dialog.png)

1. Press the **Export** button on the toolbar (yellow arrow on the image).
2. **Name** and **Save to** — choose as you wish or leave the default: a folder is created inside the project itself, in a special `exports` folder. Below the field, here too, the full path where the `.py` file will land is shown.
3. **Scope** — an important spot. Here you choose what gets exported: the **whole page** (the default state) or **just one window**. In the dropdown list choose **Document: No Code Version** — the one we've already built.
4. Also look at the **After** block — **Show in Explorer** is on, so the folder will open by itself when the export finishes.
5. Press **Export**.

[![](images/tutorials/name-badge/27-export-result.png)](images/tutorials/name-badge/27-export-result.png)

If everything was set as it is in the tutorial — the export folder opens. Inside there are only **2 files**: a clean, minimal Python script and its launcher file (a Windows Batch File). Both carry the name of the exported window. Double-click the batch file and enjoy your application — in the image it's already running, with exactly the same live behavior you saw in the Preview.

> **Tip:** For now this file only runs on the computer where CTkMaker is installed. Soon the ability to run it on any Windows machine will be added.

## 18. Bonus — comments on objects

[![](images/tutorials/name-badge/28-window-description.png)](images/tutorials/name-badge/28-window-description.png)

Every object — widget or window — has a **Desc** field: a free-form comment. It lives only in the project and never appears in the running app. With one exception: in the Export dialog, turn on **Include descriptions as comments** — and the descriptions carry over into the exported `.py` file, as a `#` comment above each widget. There are two ways to open it: the ✎ icon in the window's top bar (red arrow) or the **Desc** field in Properties (yellow arrow).

The description editor has ready-made templates at the top — **if/else**, **inc/dec**, **set/get**, **show/hide**, **goto**, **calc**: a click inserts a pseudo-code line with `<placeholder>`s that you fill in (the empty forms are shown at the bottom of the text in the image). Under **Custom ▼** you can also save your own templates.

The image shows our No Code Version window's comment — the whole behavior in a few lines:

```
Live name badge — no code, bindings only.

set var_name = name_entry text
set var_size = size_slider value
set var_bold = bold_switch state

preview_label follows all three:
if var_bold: preview_label → Bold
else: preview_label → normal
```

This format is also handy for teaching: a teacher gives an assignment exactly like this — leaving an empty window with a pseudo-code comment, and the student builds the app so that its behavior matches the description.

## 19. Ghost mode

[![](images/tutorials/name-badge/29-ghost-vs-normal.png)](images/tutorials/name-badge/29-ghost-vs-normal.png)

One last trick to finish. The No Code Version is ready — on the canvas it now just takes up space and consumes resources. Let's make it a **ghost**:

Click its bottom `● Live — click to ghost (screenshot mode)` bar. The window "freezes": instead of the live widgets you see an image of them, and the bar turns carrot orange — `● GHOST — click to restore live widgets`. The window stays in place and remains visible, it just no longer burdens the builder — in a many-window project this lightens the workload noticeably. To restore it, click that bar again.

The image shows both states: the ghosted No Code Version on the left (distinguished by its pale look and orange bottom bar) and the live Code Version on the right.

That's the end of the first tutorial. In [[the second tutorial|Tutorial-2-Name-Badge-Code]] we'll bring the Code Version window to life — building the same behavior with CTkScript and Events, and as a bonus we'll add effects that only code can do.

**Next:** [[Tutorial 2 — Name Badge (Code) →|Tutorial-2-Name-Badge-Code]]

---
**See also** — [[CTkLabel|CTk-Label]] · [[CTkEntry|CTk-Entry]] · [[CTkSlider|CTk-Slider]] · [[CTkSwitch|CTk-Switch]] · [[Variables]] · [[Components]] · [[Window Properties|Window-Properties]] · [[Exporting Code|Exporting-Code]] · [[Preview]]
