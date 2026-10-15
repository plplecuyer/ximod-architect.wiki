# What's New in 2.2.0

Version 2.2.0 (October 2026) makes it easier to reuse installer pieces from one mod to
another and keeps file references right when files are renamed or moved. The ideas come
from Wenderer, author of the original FOMOD Creation Tool, and from one of its users.
Everything is described in the user manual (`Manuals/`, § 8.30 to § 8.32). The full change
list is in [`CHANGELOG.md`](https://github.com/plplecuyer/ximod-architect/blob/main/CHANGELOG.md).
For the previous versions, see [[What's New in 2.1.0]] and [[What's New in 2.0.0]].

## Cut, copy and paste between FOMODs

Steps, groups and options can be **cut, copied and pasted** — from the **Edit** menu, the
right-click menu of a tree node, or **Ctrl+X / Ctrl+C / Ctrl+V** while no text field has
the focus (in a text field the keys keep acting on the text).

- A copy takes the node with everything inside it: groups, options, files, images, flags,
  conditions and dependency patterns.
- The pasted node lands next to the selection: a step after the selected step, a group
  into the selected step, an option into the selected group. One undoable edit; a cut is
  undone the same way.
- The clipboard is shared by **every open FOMOD tab**, and a copy also goes to the
  **system clipboard**, so nodes travel between two XIMOD windows.
- After the paste, XIMOD warns about **files the node uses that are not in this mod's
  folder** and about **flags it tests that nothing in this project sets** — the two things
  that break when installer parts move between mods.

## Rename on disk

The files tables (an option's *Source* table, *Required files*, a conditional set) get a
**Rename on disk…** button. It renames the selected file or folder in the mod folder and
updates **every reference** to it in the project — for a folder, everything inside it as
well. Names Windows refuses are caught before anything is touched, a capitalisation-only
rename works on every system, and each reference keeps its `\` or `/` style. Undo
restores the references; the name on disk stays as renamed.

## Find missing files

**Project → Find missing files…** lists every file, folder and image the project uses that
no longer exists, with the number of references to each, and proposes where it went:

- **moved** — the same name somewhere else in the mod folder;
- **renamed** — a similar, not yet used name in the folder where it was (same extension
  for a file).

A single "moved" match is pre-selected; *Browse…* picks any other location. **Apply**
re-points all the chosen references at once (one undoable edit) and scans again. Because
it works from the disk as it is now, it also catches what changed while XIMOD was closed,
and it never changes the project without your confirmation.

## Also in 2.2.0

- **Manual**: new sections § 8.30 to § 8.32, updated menu tables and keyboard shortcuts —
  in English, French and the 30 other translated editions. § 1.1 now makes clear that
  FOMOD installers work with every Bethesda game and most other games Vortex or Mod
  Organizer 2 can manage (see [[Supported Games]]); F1 is documented as opening the manual;
  menu, tab and button names match the interface in every language (the Bulgarian, Korean
  and Maltese editions still used English names).
- **33 interface languages**, every new string translated (in Chinese, *Duplicate* becomes
  创建副本 so that it differs from the new *Copy*), and 128 interface labels corrected
  across the languages (typos, incomplete phrases, inconsistent forms); 342 automated tests.
- **Files tables**: an empty *Destination* cell now reads *(root of Data)* in grey, and its
  tooltip explains the path — click the cell to type a destination.
- **Preset wizard, run again**: on a project it already transformed, the wizard opens with the
  existing pages, names and presets loaded; add or change presets and *Apply* rebuilds the
  structure instead of stacking a second one, keeping the flag names.
- **Destinations after the preset wizard**: one destination for every conditional set at
  once (Conditional installs tab), and the group / page destinations now also reach the files
  the wizard moved to conditional installs.
- **Fixed**: exported ZIP archives dated every file 1980-01-01; files now keep their
  modification date.
- **Signature**: the "Created with…" comment at the top of the generated XML files now
  includes the Nexus page, as the original FOMOD Creation Tool did.

## Compatibility

Projects and FOMODs saved by 2.1.0 open unchanged, and files saved by 2.2.0 are plain
ModuleConfig 5.0 that every mod manager reads. Building from source still requires
**Rust 1.99.0** or later.
