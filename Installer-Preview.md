# Installer Preview

**Project → Preview installer…** (or the toolbar button) simulates the installer exactly
as a mod manager will show it, in an independent window.

## Walking through the installer

The preview starts on the **mod information page** — header image, title, author,
version, website and description, laid out as a manager presents them — then walks every
**step** with Back / Next. On each page you tick options as a player would; group rules
(exactly one, at most one, at least one, any, all) are enforced, condition flags are set,
dependency patterns switch option types, and steps whose visibility conditions do not match
are skipped. A note tells you how many pages are hidden by the current choices, so an
installer that "only shows the first screen" is explained rather than puzzling.

The **file assumptions** panel lets you state which game plugins are Active, Inactive or
Missing on the player's machine, so file conditions can be tested too.

## The summary page

The last page lists everything that would be installed (source, destination, priority)
and, when the project has a root folder, the **final file tree**: every file as it lands
in the game's Data folder, folders expanded from disk with their sizes, the total install
size and the part packed in BSA / BA2 archives (whose contents are listed under them).
When two entries land on the same path, the higher priority wins and the loser is shown
struck through, with the winning option on hover. Missing sources are highlighted.

The tree works like every tree in XIMOD: right-click a folder for the **Expand /
Collapse** submenus, ↑ ↓ ← → move and fold, and **Enter** selects in the main window the
component that installs the row (the option, the required files or the conditional set).

Install sizes are also shown per option in the editor, so heavy variants ("4K: 2.1 GB")
are visible before publishing.

## Scenarios

A set of choices and file assumptions can be **saved as a scenario** (under
`fomod/scenarios/`), reloaded later, and replayed headlessly:

```bash
ximod-architect simulate "C:\Mods\MyMod" --scenario Ultra --json
```

`batch` manifests can list scenarios too, and fail when a scenario names an option that
no longer exists — handy as a regression test for complex installers. See [[Command Line]].

## Translated preview

The [[Translating FOMODs|translation window]] has a **Preview translated** button that
opens the same preview on the translated copy of the installer.
