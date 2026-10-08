# What's New in 2.0.0

Version 2.0.0 (October 2026) is a complete overhaul of XIMOD Architect. Everything below
is described in detail in the user manual shipped with the application (`Manuals/`,
English and French; chapter 8 lists the additions of this version). The full change list
is in [`CHANGELOG.md`](https://github.com/plplecuyer/ximod-architect/blob/main/CHANGELOG.md).

## A new interface

A **project tree** on the left and an **inspector** on the right replace the stacked tabs
of version 1. Undo / redo, drag-and-drop reordering, a toolbar, plain-language labels with
tooltips on every FOMOD concept, dark / light / system themes, interface font size, and
keyboard navigation everywhere (↑ ↓ ← → Enter in trees, Page Up / Page Down in tables).
Several projects open in tabs. Japanese, Chinese, Korean, Arabic, Greek and Cyrillic text
now display correctly throughout. See [[User Interface]].

## The whole FOMOD format

Nested AND / OR condition groups, module dependencies, `alwaysInstall` /
`installIfUsable`, explicit ordering, FOMM and game version conditions. Third-party
installers open without loss — very large ones included — and anything XIMOD cannot
model is reported instead of being dropped. See [[FOMOD Format]] and [[Conditional Rules]].

## Fewer broken installers

A **Problems panel** with clickable findings; destination-conflict detection that looks
inside BSA / BA2 archives and follows flag-gated pages; referenced-file checks; masters
read from plugin headers and turned into conditions; ESL eligibility and a plugin report;
image checks. The **condition editor** shows, for every flag, what sets it and what tests
it, renames it everywhere and builds conditions visually. See [[Checks and Validation]].

## See the installer as players will

The **preview** starts on the mod information page, walks every step (hidden pages
reported) and ends with the final file tree: sizes, overwrites by priority, archive
contents, install size per option. Scenarios can be saved and replayed from the command
line. See [[Installer Preview]].

## Translate existing FOMODs

Open any installer (folder or `.zip` / `.7z`), translate its strings in a table with
memory, glossary, "Unique texts" mode and CSV exchange, and export a Nexus-ready package.
The original XML is patched in place, never rewritten; an update dialog carries
translations over when the mod changes. See [[Translating FOMODs]].

## Publish

ZIP or 7z export, rotating backups with restore and diff, FOMOD comparison, reusable
templates, a "New from folder" wizard, a Nexus description generator (BBCode / Markdown),
and a command line for automation. See [[Built-in Tools]] and [[Command Line]].

## Fixes worth knowing about

Version 1 double-escaped XML attributes (`&`, `<`, `"`…) on every save and wrote invisible
characters into default names; both are fixed, and files are now written atomically with
a crash guard that keeps unsaved work. CDATA descriptions, backslash image paths on
Linux / macOS, and `Fomod` / `Info.xml` spelled in any case are handled.

## Compatibility

- Projects saved by version 1 open unchanged; files saved by 2.0.0 use the same layout.
- Interface in **33 languages**; English and French are the reference translations.
- Building from source requires **Rust 1.98.1** or later.
