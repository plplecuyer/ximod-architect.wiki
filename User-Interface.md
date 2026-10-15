# User Interface

The main window is made up of five areas: the **menu bar** and, just below it, the
**toolbar** (New, Open, Save, Validate, Preview, Export); the **project tree** on the
left; the **inspector** in the centre; the **Problems panel** at the bottom (after a
validation); and the **status bar** (last message on the left; number of steps and options
and the "Modified" marker on the right). Several projects can be open at once, each in its
own **tab**; the window title and the tab show the mod name, with a ● dot while there are
unsaved changes.

## The project tree

The tree lists **Mod information**, then the **installation steps** with their **groups**
and **options**, then **Required files** and the **Conditional sets**. A click selects a
node and shows it in the inspector; a double-click on a step or a group does the same and
expands it. Right-click a step, a group or an option for its context menu: add a group or an option,
duplicate, cut, copy, paste, delete, save as template (steps), and the **Expand / Collapse** submenus (All, Selected,
from Selected).

Each kind of row has its own colour — mod information, steps, groups, options, required
files, conditional installs — set with **Tools → Tree colours…** (one set per theme; the
selected row keeps the normal text colour).

Steps, groups and options are reordered by **drag-and-drop** (an option can be dragged
into another group); the order matters, since it is the order the player sees.

**Cut, copy and paste** (Edit menu, context menu, or Ctrl+X / Ctrl+C / Ctrl+V while no text
field has the focus) move a node — with everything inside it — elsewhere in the project or
into another open FOMOD, even in another XIMOD window. A step is pasted after the selected
step, a group into the selected step, an option into the selected group; XIMOD then warns
about files missing from this mod's folder and flags that nothing in the project sets.

The tree can be driven from the keyboard while no text field has the focus: ↑ and ↓ move
a cursor ring from row to row, → unfolds a node (or enters it), ← folds it (or climbs to
its parent), and Enter shows the row under the cursor in the inspector. The same rules
apply to every tree in XIMOD (the condition editor, the preview's file tree), and ↑ ↓ Page
Up / Page Down / Home / End work in every table.

## The inspector

The inspector shows the editor of the selected node:

- **Mod information** — name, author, version, website, game, category, header image,
  description, plus the **Workspace** (root folder) and, under *Advanced*, the module
  dependencies and explicit ordering. This becomes `info.xml`.
- **Step** — name, *visibility conditions* (shown only when they match), the destination
  for all its options.
- **Group** — name, selection type (see [[Selection and Plugin Types]]), destination for
  all its options.
- **Option** — name, description, image, default type, **condition flags** it sets,
  **dependency patterns** that make its type dynamic, and the **Source** table of files
  and folders it installs (type, source, destination, priority, always install, install
  if usable), with drop zones for files from the system. *Add file* / *Add folder* open
  in the parent of the last folder you picked; *Rename on disk…* renames the selected
  source in the mod folder and updates every reference to it.
- **Required files** — files and folders always installed, with a destination for all of
  them in one click.
- **Conditional set** — files installed only when a condition (flags and/or dependencies,
  nested groups allowed) is met, with a destination for the whole set in one click.

Every FOMOD concept has an ⓘ marker whose tooltip explains it in plain language.

## Menus

- **File** — New, New from folder…, Open folder…, Open file…, Open archive…, Save, Save
  as…, Restore a backup…, Merge FOMOD…, Export distribution archive…, Close FOMOD, Close
  all FOMODs, Recent, Quit.
- **Edit** — Undo, Redo, Cut, Copy, Paste.
- **Project** — Validate FOMOD, Preview installer…, Find missing files…, Condition editor…, Translate a
  FOMOD…, Compare with…, Templates…, Preset wizard…, XML Editor.
- **Tools** — Settings…, Tree colours…, Pre-Save Script…, Post-Save Script…, Plugin
  report…, Archive contents…, Nexus description…, Project strings…, Translate the
  interface…, Properties…, Games / categories….
- **Help** — User manual (F1), Check for updates…, About.

Shortcuts: Ctrl+N new, Ctrl+O open folder, Ctrl+Shift+O open file, Ctrl+S save,
Ctrl+Shift+S save as, Ctrl+Z / Ctrl+Y undo / redo, Ctrl+X / Ctrl+C / Ctrl+V cut / copy /
paste in the tree, Ctrl+, settings, Ctrl+Q quit (Ctrl is
Cmd on macOS).

## Undo, notifications, saving

Every edit can be undone (Ctrl+Z) and redone (Ctrl+Y); keystrokes in the same field are
merged. Successes, warnings and errors appear as **notifications** in the top-right corner
(errors stay until closed). Saving a project that has no folder yet asks where to save it;
files are written atomically, previous versions are kept as rotating backups, and an
autosave interval can be set in Settings.

## Themes and windows

XIMOD supports **dark**, **light** and **system** themes and an interface font size
(Settings). The tool windows — installer preview, condition editor, translation windows,
properties, XML editor — are independent, movable and resizable, and remember their
position and size between sessions. At first launch the Settings window and the country
picker stay on top of the main window.

## Update notifications

On startup — at most once per day — XIMOD checks the GitHub Releases page and, if a newer
version exists, shows a discreet banner below the menu bar with **Download** links (Nexus
and GitHub), **Skip this version** and **Later**. You can also check on demand with
**Help → Check for updates**. The check is a single small HTTPS request and can be turned
off in **Settings**. See [[Configuration]].
