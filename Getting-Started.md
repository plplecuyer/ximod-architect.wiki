# Getting Started

## First launch

The very first time you start XIMOD Architect, the Settings window opens on top of the
main window so you can pick your **country** (flag) and **interface language**; the
country narrows the list of languages. Once you save, subsequent launches start directly
in your chosen language. The interface is available in 33 languages.

## Create a new project

1. **File → New**, then choose a **root directory** — the folder that contains (or will
   contain) your mod's files and the `fomod` sub-folder. If the mod is already organised
   in sub-folders, **File → New from folder…** proposes a skeleton installer from them.
2. Select **Mod information** in the project tree and fill in the inspector: name,
   author, version, website, game, category, description, and an optional header image.

## Build the installer

3. Add one or more **installation steps** (the + button of the tree, or the step's
   context menu); each step is one page of the installer.
4. Within each step, add **groups** and choose a selection type (for example
   *SelectExactlyOne*). See [[Selection and Plugin Types]].
5. Add **options** to each group, with a description, an image, a default type, the
   condition flags it sets, and the files / folders it installs — type them in the Source
   table or **drop them from your file manager** onto the option. A plugin's masters
   become file conditions automatically.
6. Use **Required files** for files always installed, and **Conditional installs** for
   files installed only when certain conditions match.

## Check and preview

7. **Project → Validate FOMOD** lists the problems (missing files, conflicts, orphan
   flags…) in the Problems panel; click a line to jump to the node. See
   [[Checks and Validation]].
8. **Project → Preview installer…** walks through the installer as a player will see it,
   down to the final file tree. See [[Installer Preview]].

## Save and export

9. **File → Save** (Ctrl+S) writes `fomod/info.xml` and `fomod/ModuleConfig.xml` into
   your root directory; the previous versions are kept as backups.
10. **File → Export distribution archive…** produces a ready-to-upload `.zip` or `.7z`,
    laid out exactly as mod managers and Nexus expect. **Tools → Nexus description…**
    writes the page text to go with it. See [[Built-in Tools]].

## Going further

- Make the installer react to what the player has or chose: dependency patterns, step
  visibility, nested conditions, the condition editor. See [[Conditional Rules]].
- Translate an installer — yours or a downloaded one — without touching its XML. See
  [[Translating FOMODs]].
- Automate validation and packaging in scripts or CI. See [[Command Line]].

## Tips

- Everything can be undone (Ctrl+Z). Deleting a node needs no confirmation for that
  reason.
- Reorder steps, groups and options by **drag-and-drop**; the order matters in a FOMOD.
- The tree and every table can be driven from the keyboard (↑ ↓ ← → Enter). See
  [[User Interface]].
- Use one **flag per page** when several options of a menu page must each open their own
  later page; a flag holds a single value. See [[Conditional Rules]].
- **Help → User manual** (F1) opens the full PDF manual in your language (English or
  French).
