# What's New in 2.1.0

Version 2.1.0 (October 2026) builds on the 2.0 interface with four additions, most of
them suggested by mod authors using it. Everything is described in the user manual
(`Manuals/`, chapter 7 for the techniques and § 8.26 to § 8.29 for the new tools). The
full change list is in [`CHANGELOG.md`](https://github.com/plplecuyer/ximod-architect/blob/main/CHANGELOG.md).
For the previous version, see [[What's New in 2.0.0]].

## Preset wizard

**Project → Preset wizard…** builds the "preset + customise" installer that players
love — pick a preset and be done, or pick a preset and still adjust a few features, or
build everything by hand — without any file ever being installed twice.

- **From existing pages**: tick the steps that are feature pages, name the generated
  elements, and define any number of presets in a choice matrix (one option per
  exclusive group, any number in a multiple-choice group).
- **New skeleton**: describe each feature (page name, kind of choice, one variant per
  line) and the wizard creates the pages, then hands over to the first tab.
- **Apply** inserts an *installation mode* page (presets + one *Customise* option per
  page), makes each feature page appear only when asked for, pre-ticks the preset's
  choices with dynamic *Recommended* types, adds a *None* option to exclusive groups,
  and moves the options' files to conditional installs. One undoable edit.

The pattern itself is explained step by step in the manual (§ 7.5) and on
[[Conditional Rules]].

## Tree colours

**Tools → Tree colours…** gives each kind of row of the project tree its own colour —
mod information, steps, groups, options, required files, conditional installs — with one
set per theme. Colours are picked in the **Select a colour** window shared with
XIMOD Translator (AutoCAD colour index and true colours). Combined with the interface
font size, it makes large installers much easier to read. See [[User Interface]].

## File dialogs remember where you were

*Add file*, *Add folder* and the image *Browse* button now open in the parent of the last
file or folder you picked, so sibling folders (feature A, B, C…) are one click away.
Dragging folders from the file explorer onto an option remains the fastest route.

## Destination for a whole set

The **Required files** and **Conditional installs** pages get the one-click destination
the step and group pages already had: one field and one button set the install destination
of every file at once — handy after the preset wizard has moved files into conditional
sets.

## Also in 2.1.0

- **Games / categories editor** (Tools → Games / categories…): add, correct or remove a
  game and its Nexus categories without editing `Categories.json`. See [[Supported Games]].
- **Manual**: new sections on presets (§ 7.5) and on welcome / closing pages (§ 7.6),
  plus § 8.26 to § 8.29 for the new tools — in English, French and the 30 other
  translated editions.
- **33 interface languages**, every new string translated; 323 automated tests.
- Dependencies refreshed (toml, zerocopy).

## Compatibility

Projects and FOMODs saved by 2.0.0 open unchanged, and files saved by 2.1.0 are plain
ModuleConfig 5.0 that every mod manager reads. Building from source still requires
**Rust 1.98.1** or later.
