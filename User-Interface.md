# User Interface

The main window is organized as a menu bar plus four tabs.

## Menus

- **File** — New, Open folder, Open file, Save, Recent files, Merge FOMOD, Export
  distribution archive, Exit.
- **Options** — Settings, Pre-save script, Post-save script, Translation editor.
- **Help** — Check for updates, About.

## Tabs

### Mod Info
The mod's metadata: name, author, version, website URL, game, category, header image and
description. This becomes `info.xml`.

### Install Steps
The heart of the editor. A step contains **groups**, and a group contains **plugins**:

- The **step tabs** run along the top; click one to edit it.
- The left column lists the **groups** of the selected step and, below, the **plugins** of
  the selected group.
- The right column shows the **details** of the selected plugin: name, description, default
  type, image, condition flags, and the files/folders it installs.

**Selecting vs. reordering.** Click an item to *select* it (its details appear on the
right). The **arrow buttons** (◀ ▶ for steps, ▲ ▼ for groups and plugins) *reorder* the
selected item — they change its position in the list, which determines the order the player
sees and the install order. The selected item stays selected and follows its new position.

**Conditional rules (1.0.2).** Two panels in this tab let you make the installer dynamic:

- a **Plugin dependencies** panel in the selected plugin's details, to make its *type*
  depend on the state of an `.esp` or a flag (e.g. *NotUsable* until a required plugin is
  active);
- a **Step visibility conditions** panel for the selected step, to show that step only when
  its conditions match.

See [[Conditional Rules]] for the full reference.

**Same destination for a whole group / page (1.0.4).** To send several options to the same
place without editing each file, use the bulk-destination controls. The group editor has a
**Destination for the whole group** field with an **Apply to all plugins in this group**
button, and the step has a collapsible **Install destination (whole page)** panel with an
**Apply to all plugins on this page** button. Each writes that destination onto every file
of every plugin concerned and reports how many files were updated. The button stays disabled
until the plugins actually contain files, and you can still fine-tune any individual
destination afterwards in a plugin's file table.

### Required Installs
Files and folders that are always installed, regardless of the player's choices.

### Conditional Installs
Files installed only when a set of conditions (condition flags and/or dependencies) is
met — the `conditionalFileInstalls` section of a FOMOD.

## Themes and windows

XIMOD supports **dark**, **light** and **system** themes (Settings). The built-in tool
windows (translation editor, properties, XML editor) are independent, movable and
resizable, and remember their position and size between sessions.

## Update notifications

XIMOD can tell you when a newer release is available (added in **1.0.3**). On startup — at
most once per day — it checks the GitHub Releases page and, if a newer version exists, shows
a discreet banner below the menu bar with **Download** links (Nexus and GitHub), **Skip this
version** (don't remind me for that version) and **Later** (hide until next launch). You can
also check on demand with **Help → Check for updates**. The check is a single small HTTPS
request and can be turned off in **Settings → Check for updates on startup**. See
[[Configuration]] for what is stored and the privacy note.
