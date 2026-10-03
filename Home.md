# XIMOD Architect — XML Builder

*The XML installer, designed for your Mods.*

**A modern, cross-platform FOMOD installer creation tool for Bethesda game mods.**
Skyrim · Fallout · Starfield · Oblivion · Morrowind

XIMOD Architect is a desktop application that lets you build **FOMOD** installers — the
guided, step-by-step installers that mod managers use to let players choose options while
installing a mod. It gives you a visual editor for the whole installer (steps, option
groups, plugins, conditional files) and generates the standardized `info.xml` and
`ModuleConfig.xml` files for you, so you never have to write the XML by hand.

Written in **Rust** and running on **Windows, Linux and macOS**, XIMOD Architect is a
Rust port of Wenderer's original [FOMOD Creation Tool](https://www.nexusmods.com/fallout4/mods/6821), published with permission
(see [[Credits and Permissions]]).

> **New in 1.0.4** — a fresh **XML Builder** look and splash, and a productivity feature:
> assign one install **destination to a whole group — or a whole page — at once**, instead
> of editing each file. See [[User Interface]].

> **New in 1.0.2** — the conditional-rules editors are now built into the graphical
> interface: a **Plugin dependencies** panel (make an option's type depend on an `.esp`
> state or a flag) and a **Step visibility conditions** panel (show a step only when its
> conditions match). No more hand-written XML. See [[Conditional Rules]].

## Key features

- Visual FOMOD editor in four tabs: **Mod Info**, **Install Steps**, **Required Installs**, **Conditional Installs**.
- Full **ModuleConfig 5.0** support: five group selection types, five option types, condition flags, dependency patterns, conditional installs.
- **Visual conditional-rules editors** (1.0.2): a **Plugin dependencies** panel for dynamic option types and a **Step visibility conditions** panel — build branching installers without touching the XML. See [[Conditional Rules]].
- **Same destination for a whole group / page** (1.0.4): assign one install destination to every plugin in a group — or an entire page — at once, instead of editing each file's destination. See [[User Interface]].
- Generates `fomod/info.xml` and `fomod/ModuleConfig.xml` (UTF-8), with automatic encoding detection when reopening files made by other tools.
- One-click export of a ready-to-upload **distribution `.zip`**, and merging of two FOMODs.
- Built-in **XML editor** with live validation, a read-only **country/language explorer**, and an in-app **translation editor**.
- **32 interface languages**, including non-Latin scripts (Japanese, Simplified Chinese, Korean, Russian…), with bundled Noto fonts loaded on demand.
- **Command-line mode** (`validate` / `build` / `package`) for scripts and CI.
- **Update notifications**: an optional, once-a-day check that tells you when a newer release is out (see [[Configuration]]).
- **Not limited to Bethesda**: FOMOD is a mod-manager format, so the installers you build work in any game handled by a FOMOD-capable manager (Vortex, Mod Organizer 2) — Palworld and others included. The built-in game list only fills in the `info.xml` categories. See [[Supported Games]].

## Quick links

- [[Installation]] — download and install (Windows / Linux / macOS)
- [[Getting Started]] — create your first FOMOD
- [[User Interface]] — a tour of the four tabs
- [[FOMOD Format]] — what the generated files contain
- [[Selection and Plugin Types]] — reference
- [[Conditional Rules]] — plugin dependencies and step visibility (1.0.2)
- [[Built-in Tools]] — XML editor, translation editor, merge, export
- [[Command Line]] — headless usage
- [[Internationalization]] — languages and translating the UI
- [[Configuration]] — where settings are stored
- [[Supported Games]] — the built-in list and how to extend it
- [[FAQ]] — common questions and troubleshooting
- [[Building from Source]] — compile it yourself
- [[Contributing]] — how to help
- [[Credits and Permissions]] — Wenderer and the terms of use

## Download

Grab the latest build from the [Releases page](https://github.com/plplecuyer/ximod-architect/releases): a Windows `setup.exe`
installer, a portable `.zip`, Linux `.tar.gz`, and macOS `.app`/`.dmg`.

> Screenshots of the interface are available on the project's Nexus page.

---
*XIMOD Architect is a Rust port of Wenderer's FOMOD Creation Tool, published with his permission.*
