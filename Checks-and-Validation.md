# Checks and Validation

XIMOD Architect checks an installer at three levels: while you edit, when you validate,
and when you export.

## Validate FOMOD

**Project → Validate FOMOD** (toolbar: Validate) checks the project model and the
conformity of `ModuleConfig.xml` to the ModConfig 5.0 schema, then — in the background —
verifies the referenced files, the destination conflicts and the images. The findings
appear in the **Problems panel** at the bottom of the window, one per line with its
severity; **clicking a finding selects the faulty node** in the tree and the inspector.
Each open project has its own panel.

What is checked:

- **Referenced files** — sources and images that do not exist under the root, absolute
  paths, paths escaping the root (`..`), and files present under the root that no option
  installs (informative). When files were moved or renamed, **Project → Find missing
  files…** proposes where they went and re-points every reference at once (see
  [[Built-in Tools]]).
- **Destination conflicts** — two entries landing on the same final path. A conflict is
  *certain* when both entries can be installed together (required files, options of a
  SelectAll / SelectAny group…) and *potential* otherwise; pages gated by flags are
  followed, so options that can never be chosen together are not reported as certain.
  Assets packed in BSA / BA2 archives installed by different options are compared as well
  ("the game's archive load order decides"), and an asset both packed and installed loose
  is reported ("the loose file wins").
- **Images** — missing files, unsupported formats, oversized dimensions; an **Optimize
  image** button in the inspector resizes and re-encodes them.
- **Import fidelity** — when a third-party FOMOD contains constructions XIMOD cannot model
  (unknown elements), a warning says so on load, instead of the elements being dropped
  silently at the next save.
- **Unreachable steps and options** — steps whose visibility can never match, options
  whose flags are never set.
- **Files on a conditional page** — a page shown only under a flag condition whose options
  carry files: Vortex installs the files of a selected option even when the page ends up
  hidden, so they belong in conditional installs.
- **Per-preset copies edited by hand** — with the preset wizard's *Separate pages per
  preset*, a copy that no longer matches its template (the next Apply would discard the
  change).

## Plugins: masters, ESL, report

When a `.esp` / `.esm` / `.esl` file is added to an option (table or drag-and-drop), XIMOD
reads its header: the **masters** it requires — those that neither the game nor the mod
itself provides — become **file conditions** of the option automatically (*Active*), and
the plugin's author fills in the mod author when it is still empty. This can be turned off
in Settings.

**Tools → Plugin report…** lists every plugin installed by the project: kind, light flag,
masters (missing ones highlighted), number of new records against the light-plugin limit,
and ESL eligibility. The validation reports inconsistencies between the extension and the
light flag.

## Condition editor

**Project → Condition editor…** opens an independent window listing every **condition
flag**: where it is *set by* (options) and *used by* (step visibility, dependency patterns,
conditional sets), the values set and tested — with values tested but never set (the empty
value, which tests an unset flag, excepted), and flags
set but never used, highlighted as orphans. Every line is a link that selects the node in
the main window. A flag can be **renamed everywhere** or its uses deleted, and the
**condition builder** at the bottom edits the condition of the selected node as a sentence
("IF flag res = 4K AND file Skyrim.esm is Active THEN…"), nested groups included. See
[[Conditional Rules]].

## Other tools

- **Project strings** (Tools → Project strings…) — every name and description in one table,
  with search, find / replace and duplicate detection.
- **Compare with…** — structural diff between two FOMODs (steps, groups, options, files,
  metadata), useful before publishing an update.
- **Backups** — every save keeps the previous XML files under `fomod/backups`;
  **File → Restore a backup…** compares and restores them.

See also [[Installer Preview]] to test the installer's logic as a player, and
[[Command Line]] (`validate`, `simulate`, `inspect`) to run these checks in CI.
