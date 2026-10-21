# Built-in Tools

The checking tools (validation, Problems panel, conflicts, plugin report, condition
editor) are described in [[Checks and Validation]]; the simulator in [[Installer Preview]];
the translation of existing installers in [[Translating FOMODs]]. This page covers the
other tools.

## Preset wizard
**Project → Preset wizard…** generates a "preset + customise" installer on the current
project. Tab **From existing pages**: tick the steps that are feature pages, check the
generated names (installation-mode step, preset group, *Customise* group, checkbox label —
`{name}` stands for the page name —, preset flag, *None* and *No preset* options) and define
the presets in a matrix — one option or *(none)* per exclusive group, any number in a
multiple-choice group. Tab **New skeleton**: describe features (page name, exclusive or
multiple choice, one variant per line) and *Create pages* adds them without files.
**Apply** inserts the installation-mode page (first, or where an earlier run left it): a
single-choice Preset group ending with *No preset (build my own)*, whose options write only
the preset flag, then a *Customise* group with one checkbox per feature page, which alone
writes that page's Customise flag. It makes every feature page visible only when its box is
ticked, flags the options and marks the preset's choices *Recommended* under that preset,
adds *None* to exclusive groups (a *SelectAtMostOne* group then becomes *SelectExactlyOne*,
so Vortex shows a single *None*) and moves the options' files to conditional installs — one
undoable edit. Each file is installed when its page is customised and its option ticked
there, or when the page is not customised and the chosen preset picked it. No flag is
written by two options that can be selected together, so going back in the installer and
changing anything always installs what the user finally sees.

With **Separate pages per preset**, each feature page is generated once per set of preset
choices, so that Vortex always opens it with the chosen preset's defaults; the first copy,
shown with *No preset*, is the template the others are regenerated from (see
[[What's New in 2.3.0]]). Check the result with the [[Installer Preview]]. Running the
wizard again on a project it already transformed loads the existing pages and presets;
*Apply* rebuilds the structure (same flag names) instead of stacking a second one —
including structures made by 2.1.0, 2.2.1 or 2.2.2, which are rebuilt the current way. The
technique is explained in [[Conditional Rules]] and in § 7.5 of the manual.

## Cut, copy and paste
**Edit → Cut / Copy / Paste**, the same commands in a tree node's context menu, or
Ctrl+X / Ctrl+C / Ctrl+V (while no text field has the focus) move steps, groups and options
with everything they contain. The clipboard is shared by all open FOMOD tabs and goes
through the system clipboard, so you can paste into another XIMOD window. A step is pasted
after the selected step, a group into the selected step, an option into the selected group,
as one undoable edit. After a paste XIMOD reports the files of the node that are not in this
mod's folder and the flags it tests that no option of the project sets.

## Rename on disk
**Rename on disk…** in the files tables (an option's *Source* table, *Required files*, a
conditional set) renames the selected file or folder in the mod folder and updates every
reference to it — for a folder, the references inside it too — keeping each reference's
separator style. Names Windows forbids, a name already taken and a source that no longer
exists are refused with a message; a capitalisation-only rename works everywhere. Undo
restores the references, not the name on disk.

## Find missing files
**Project → Find missing files…** lists the files, folders and images the project uses that
no longer exist, with candidates from the mod folder: the same name elsewhere (*moved*) or a
similar unused name where it was (*renamed*). A single *moved* match is pre-selected; pick
another one, leave the line as is, or *Browse…*. **Apply** updates all the chosen
references in one undoable edit and scans again; *Rescan* refreshes the list after you
moved files yourself.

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
(rotating; the number kept is a setting, and `0` turns backups off). That folder is
**never included** in the archives made by *Export distribution archive…*; if you zip the
mod yourself, leave it out (or use *Delete all backups* first). **File → Restore a backup…** lists them with the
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

## Games / categories editor
**Tools → Games / categories…** maintains the list of games offered in the Mod Info page
and their Nexus categories without editing `Categories.json` by hand: identifier, name,
Nexus slug, light-plugin limit, base master files and categories, checked as you type.
See [[Supported Games]].

## Tree colours
**Tools → Tree colours…** sets one colour per kind of row of the project tree, per theme,
with the **Select a colour** picker (AutoCAD colour index or true colours). See
[[User Interface]].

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
