# CTkMaker

> Drag-and-drop visual designer for [CustomTkinter](https://customtkinter.tomschimansky.com/) that exports clean Python code.

## What is CTkMaker?

**CTkMaker** is a professional visual designer for the **CustomTkinter** library. It allows you to build interfaces using a visual "Drag-and-Drop" principle instead of writing UI code by hand, which ultimately exports into a clean and functional Python file.

### 📂 Project Structure

Projects are organized into four distinct levels:
*   **Project:** A folder containing pages and shared assets (fonts, images).
*   **Page:** A single design file (e.g., a Login or Settings page).
*   **Window:** A window within a page—either the Main window or a Dialog (Toplevel).
*   **Widget:** The actual elements like buttons, entries, frames, etc.

### The Two-Layer Model

This is the core philosophy of the software. The app is divided into two parts:
*   **Visual Layer (Builder):** Where you define the look, the widget tree, variables, and event bindings.
*   **Behavior Layer (scripts):** Plain Python classes subclassing `CTkScript`, stored in the project's top-level `scripts/` folder — click handlers, validation, navigation between windows.

### Logic and Programming

*   **Scripts:** Attach a script to any widget or window from the Properties panel. A widget-attached script controls its widget (`self.widget`); a window-attached script coordinates the whole window (`self.window`).
*   **Events:** Bind widget events directly in the builder to any public method of an attached script. The wiring is saved in the project file — CTkMaker **never writes into your scripts**.
*   **Widget Access:** A window-attached script reaches every widget by its builder name (e.g., `self.window.btn_save`), eliminating the need for manual lookups.
*   **Clean Python:** Logic is written in a standard `.py` file, giving you full freedom to use `if` statements, `def`, loops, and any external libraries.
*   **Flexible Editing:** Switch to your favorite editor (VS Code, Notepad++, IDLE) with a single click to find your ready-to-use code.

### Core Functionality

*   **Widget Variety:** A palette of 22 widget entries is available (Button, Card, Progress Bar, Tab View, and more).
*   **Variables and Bindings:** Create global or local variables and bind them to widget properties with one click.
*   **Component Library:** Save any custom-built element as a `.ctkcomp` component to reuse in other projects or share on the **Community Hub**.
*   **Comment System:** Every widget has a description field that can be used for:
    *   **Notes:** Keeping track of ideas and future plans.
    *   **Teaching:** Providing guided instructions for students learning to program.
    *   **AI Bridge:** Exporting descriptions as Python comments so an AI (like ChatGPT) can generate the logic for you.

**Why CTkMaker?**

Hand-coding a UI is slow and tedious. The builder handles the boilerplate, while leaving the logic exactly where it belongs: in a normal Python file that you have full control over.

<!-- TODO screenshot: ![Builder UI](images/home/01-main.png) -->

## Navigate

- **[[Getting-Started]]** — install and first run
- **[[User-Guide]]** — interface, workspace, properties, export
- **[[Widgets]]** — per-widget property reference, layouts, and custom widgets
- **[[How Programming Works|How-Programming-Works]]** — the single map of how the visual layer wires into Python
- **[[Variables]]** · **[[Event Handlers|Event-Handlers]]** — visual scripting, each piece in depth
- **[[Components]]** — save and reuse widget bundles across projects
- **[[Keyboard-Shortcuts]]** — full cheat sheet
- **[[Reporting Bugs|Reporting-Bugs]]** — submit a bug or feature request
