# Built-in Tools

The checking tools (validation, Problems panel, conflicts, plugin report, condition
editor) are described in [[Checks and Validation]]; the simulator in [[Installer Preview]];
the translation of existing installers in [[Translating FOMODs]]. This page covers the
other tools.

## New from folder
**File → New from folder…** scans a mod folder and proposes a skeleton installer where
each sub-folder becomes an option (grouped as you choose), with an obvious header image
picked up at the root. Adjust the result in the editor.

## Reusable templates
**Project → Templates…** (or *Save as template…* in a step's context menu) saves the
selected step as a template — with its groups and options — and inserts a saved template
into the current project. Templates are JSON files stored in the configuration directory.

## Compare two FOMODs
**Project → Compare with…** lists what changed between the current project and another
FOMOD: steps, groups and options added or removed, files, metadata. Useful before
publishing an update, and reused by the Nexus description generator for its changelog.

## Merge two FOMODs
**File → Merge FOMOD…** adds the steps, required files and conditional installs of
another FOMOD to the current project — useful when consolidating variants or add-ons.

## Backups and recovery
Every save keeps the previous `info.xml` and `ModuleConfig.xml` under `fomod/backups`
(rotating; the number kept is a setting). **File → Restore a backup…** lists them with the
number of differences from the current project, and lets you compare or restore one. An
autosave interval can be set, and if the application ever closes unexpectedly, every
project with unsaved changes is written to `crash_recovery/<date>/` under the
configuration directory; the status bar says where at the next start.

## Export distribution archive
**File → Export distribution archive…** writes the FOMOD XML and packs the whole root
folder into a `.zip` or a `.7z` (LZMA2) archive, arranged exactly as mod managers and
Nexus expect, in the background with a progress window.

## Nexus description generator
**Tools → Nexus description…** writes the text of the mod's Nexus page from the project —
requirements (masters and file dependencies), installation options, installation note,
and a changelog against a previous version — in **BBCode** or **Markdown**, to copy or
save. A translation of the project can be used to produce the description in another
language.

## Project strings
**Tools → Project strings…** shows every name and description of the project in one
table (location, field, text), with search, find / replace and duplicate detection; texts
are edited in place.

## Archive contents
**Tools → Archive contents…** lists the files packed in a Bethesda `.bsa` or `.ba2`
archive (format, number of entries, total unpacked size, path, size, compression) with a
search field. The eye button next to an archive in a files table opens the same view.
Supported: BSA 103 (Oblivion), 104 (Skyrim, Fallout 3 / New Vegas), 105 (Skyrim SE) and
BA2 GNRL / DX10 (Fallout 4, Starfield).

## Open archive
**File → Open archive…** (or dropping an archive on the window) extracts a `.zip` / `.7z`
mod archive as downloaded from Nexus into a working folder and opens its FOMOD. `.rar`
archives must be extracted with 7-Zip first.

## XML editor
**Project → XML Editor** opens the generated `info.xml` or `ModuleConfig.xml` with syntax
highlighting and **live validation** — errors are reported with their line and column,
checked against the project model and the ModuleConfig 5.0 schema.

## Translation editor (interface)
**Tools → Translate the interface…** translates XIMOD's own interface, directly in the
app. Macros and `{ $variables }` are protected automatically so you cannot break a string.
See [[Internationalization]].

## Properties explorer
**Tools → Properties…** browses the bundled **country / language database** (ISO codes,
languages, official languages by country, flags, fonts). The *Languages* tab names the
countries where a language is spoken in the language you chose in Settings.

## Flag picker
When editing condition flags, a picker helps you choose existing flag names and values so
they stay consistent across your installer.

## Pre/post-save scripts
Under **Tools**, you can define scripts that run **before** or **after** saving, with
macros such as `$MODNAME$`, `$MODAUTHOR$`, `$MODVERSION$`, `$MODROOT$`, `$DATE$`, `$TIME$`
and `$RANDOM$` — convenient for automating packaging steps.
