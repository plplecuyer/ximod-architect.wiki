# XIMOD Architect

**A modern, cross-platform FOMOD installer creation tool — for mod authors, whatever the game.**
Any game managed by Vortex or Mod Organizer 2 — Skyrim · Fallout · Starfield · Palworld · and many more

XIMOD Architect is a desktop application that lets you build **FOMOD** installers — the
guided, step-by-step installers that mod managers use to let players choose options while
installing a mod. It gives you a visual editor for the whole installer (steps, option
groups, options, conditional files) and generates the standardized `info.xml` and
`ModuleConfig.xml` files for you, so you never have to write the XML by hand.

Written in **Rust** and running on **Windows, Linux and macOS**, XIMOD Architect is a
Rust port of Wenderer's original [FOMOD Creation Tool](https://www.nexusmods.com/fallout4/mods/6821), published with permission
(see [[Credits and Permissions]]).

> **Version 2.3.0** completes the **preset wizard**: one *Customise* checkbox per page
> again, and the option to generate **one copy of each feature page per preset**, so that
> Vortex always opens a page with the chosen preset's defaults. Two new checks, and
> Fallout 76 and Palworld in the games list. See [[What's New in 2.3.0]].
>
> **Version 2.2.2** fixed the installers built by the **preset wizard** for good: every flag
> is written by a single group of options, so going back in the installer and
> re-clicking anything can no longer install something other than what is shown. Existing
> structures are rebuilt by running the wizard again. See [[What's New in 2.2.2]].
>
> **Version 2.2.1** fixed the **preset wizard** and the installers it builds (files of a page
> hidden by going back, a double *None* in Vortex), lets you **run the wizard again** to add or
> change presets, adds a *No preset* choice and one destination for all conditional sets, and
> keeps the real file dates in ZIP exports. See [[What's New in 2.2.1]].
>
> **Version 2.2.0** added **cut / copy / paste** of steps, groups and options between open
> FOMODs (and between two XIMOD windows), **Rename on disk…** that keeps every reference in
> step, and **Find missing files…** that tells you where moved or renamed files went. See
> [[What's New in 2.2.0]].
>
> **Version 2.1.0** added a **preset wizard** that builds "preset + customise" installers in
> one step, **tree colours** per kind of node, file dialogs that remember where you were,
> one-click destinations for required and conditional files, and a games / categories
> editor. See [[What's New in 2.1.0]].
>
> **Version 2.0.0** was a complete overhaul: a new interface built around a project tree
> and an inspector, full coverage of the FOMOD format, an installer preview that shows the
> installer as players will see it, lossless translation of existing FOMODs, and a set of
> checks that catch broken installers before they are published. See [[What's New in 2.0.0]].

## Key features

- **Visual editor**: a project tree (mod information, steps, groups, options, required
  files, conditional sets) with an inspector, undo / redo, drag-and-drop reordering and
  keyboard navigation everywhere, colours per kind of node, and cut / copy / paste of
  steps, groups and options between FOMODs. See [[User Interface]].
- **File references kept in step**: rename a source on disk from XIMOD and every reference
  follows; *Find missing files* proposes where moved or renamed files went. See
  [[Built-in Tools]].
- **Preset wizard**: presets that pre-select features, feature pages shown on demand with
  the preset's choices as defaults, files in conditional installs so nothing is installed
  twice — generated in one undoable step. See [[Conditional Rules]].
- **The whole ModuleConfig 5.0 format**: five group selection types, five option types,
  condition flags, dependency patterns, conditional installs, **nested AND / OR condition
  groups**, module dependencies, `alwaysInstall` / `installIfUsable`, explicit ordering,
  FOMM and game version conditions. Third-party installers open without loss. See
  [[FOMOD Format]] and [[Conditional Rules]].
- **Installer preview**: mod information page, every step with hidden pages reported, and
  a final file tree with sizes, overwrites and install size per option; saved scenarios.
  See [[Installer Preview]].
- **Checks**: a Problems panel with clickable findings, referenced-file verification,
  destination-conflict detection (including inside BSA / BA2 archives), plugin headers
  turned into conditions, ESL eligibility, image checks. See [[Checks and Validation]].
- **Condition editor**: every flag with what sets it and what tests it, renaming everywhere,
  orphan detection and a visual condition builder. See [[Conditional Rules]].
- **Translating existing FOMODs**: a lossless XML patcher, a translation table with memory,
  glossary and CSV exchange, and Nexus-ready packages. See [[Translating FOMODs]].
- **Publishing**: ZIP or 7z export, rotating backups with restore, FOMOD comparison,
  reusable templates, "New from folder" wizard, Nexus description generator. See
  [[Built-in Tools]].
- **33 interface languages**, including non-Latin scripts (Japanese, Chinese, Korean,
  Arabic, Greek, Cyrillic…), with bundled Noto fonts loaded on demand. See
  [[Internationalization]].
- **Command-line mode** (`validate`, `build`, `package`, `batch`, `translate`, `simulate`,
  `inspect`, `archive`, `ba2`…) for scripts and CI. See [[Command Line]].
- **Update notifications**: an optional, once-a-day check that tells you when a newer
  release is out (see [[Configuration]]).

## Quick links

- [[What's New in 2.3.0]] — preset wizard: checkboxes, separate pages per preset
- [[What's New in 2.2.2]] — preset wizard: one flag, one writer
- [[What's New in 2.2.1]] — preset wizard fixes, running the wizard again, ZIP dates
- [[What's New in 2.2.0]] — cut / copy / paste, rename on disk, find missing files
- [[What's New in 2.1.0]] — preset wizard, tree colours and the other additions
- [[What's New in 2.0.0]] — the highlights of version 2
- [[Installation]] — download and install (Windows / Linux / macOS)
- [[Getting Started]] — create your first FOMOD
- [[User Interface]] — tree, inspector, menus, keyboard
- [[Installer Preview]] — simulate the installer, scenarios, final file tree
- [[Checks and Validation]] — Problems panel, conflicts, plugins, images
- [[Conditional Rules]] — flags, dependencies, nested groups, condition editor
- [[Translating FOMODs]] — translate an existing installer without touching its XML
- [[Built-in Tools]] — preset wizard, clipboard, rename on disk, missing files, templates, comparison, backups, Nexus description, archives, games editor
- [[Command Line]] — headless usage
- [[FOMOD Format]] — what the generated files contain
- [[Selection and Plugin Types]] — reference
- [[Internationalization]] — languages and translating the UI
- [[Configuration]] — where settings are stored
- [[Supported Games]] — the built-in list and the games / categories editor
- [[FAQ]] — common questions and troubleshooting
- [[Building from Source]] — compile it yourself
- [[Contributing]] — how to help
- [[Credits and Permissions]] — Wenderer and the terms of use

## Download

Grab the latest build from the [Releases page](https://github.com/plplecuyer/ximod-architect/releases): a Windows `setup.exe`
installer, a portable `.zip`, Linux `.tar.gz`, and macOS `.app`/`.dmg`. All three platforms
are also on [Nexus Mods](https://www.nexusmods.com/site/mods/2141).

The **user manual** (English and French, PDF) ships with the application in the `Manuals`
folder and opens from **Help → User manual** (F1).

> Screenshots of the interface are available on the project's Nexus page.

---
*XIMOD Architect is a Rust port of Wenderer's FOMOD Creation Tool, published with his permission.*
