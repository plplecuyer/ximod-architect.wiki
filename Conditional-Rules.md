# Conditional Rules

FOMOD installers become "smart" through **conditions**: an option's type can depend on
the state of a plugin or on a flag set by an earlier choice, a step can be shown only when
its conditions match, and files can be installed only under certain conditions. XIMOD
Architect edits all of this visually, reads and writes the standard FOMOD XML, and lets
you test the result in the [[Installer Preview]].

## The building blocks

- **Condition flags** — an option *sets* flags (name = value) when selected; later steps
  and conditional sets *test* them. A flag is a variable: it holds **one value at a
  time**, so if two options of the same page must each open a later page, give each its
  **own flag** rather than two values of the same flag.
- **Dependencies** — the atoms of a condition:
  - **Flag** — a flag must hold a value;
  - **File** — a plugin file (`.esp` / `.esm` / `.esl`) must be **Active**, **Inactive**
    or **Missing**;
  - **Game version** and **FOMM version** — the game, or the installer engine, must be at
    least a given version.
- **Groups** — dependencies are combined with an operator, **And** (all must match) or
  **Or** (any), and groups can be **nested** at any depth: *(A or B) and C*. Every
  condition in XIMOD is such a group, and the manual-written XML of large installers
  (hundreds of conditional sets) round-trips without loss.

## Where conditions live

- **Dependency patterns** of an option (inspector, option page) — a *default type* plus
  patterns, each with a condition and the type to apply when it matches (*Optional*,
  *Required*, *Recommended*, *NotUsable*, *CouldBeUsable*). The manager evaluates the
  patterns in order and gives the option the type of the first one that matches. Typical
  use: *NotUsable* by default, *Optional* when `SkyUI.esp` is Active. See
  [[Selection and Plugin Types]].
- **Step visibility** (inspector, step page) — the step's `<visible>` block; a step whose
  condition does not match is skipped. Typical use: show a compatibility-patch step only
  when `SomeMod.esp` is Active, or a page of settings only when the flag of its preset is
  set.
- **Conditional sets** (tree, *Conditional installs*) — files installed only when the
  condition matches, whatever the player ticked.
- **Module dependencies** (Mod information, *Advanced*) — conditions the whole installer
  requires (e.g. a game version); some managers refuse the install when they fail.

All these editors share the same **condition editor widget**: an operator, one row per
dependency with its kind, and *Add group* to nest a sub-condition. The **flag picker**
proposes the flags and values already used in the project.

## The condition editor window

**Project → Condition editor…** opens an independent window that lists every flag of the
project with its **set by** and **used by** sites, the values set and tested, and
highlights the orphans: a value tested but never set, a flag set but never tested. Each
line is a link to the node in the main window. From there you can **rename a flag
everywhere** or **delete its uses**, and the **condition builder** at the bottom edits
the condition of the node selected in the main window as a readable sentence
("IF flag res = 4K AND file Skyrim.esm is Active THEN the step is shown"). The window has
the Expand / Collapse menus and the keyboard navigation of every tree. See
[[Checks and Validation]].

## Presets with customisable defaults

A common wish: let the player pick a **preset** and be done, or pick a preset and still
adjust a few features, without ever installing two conflicting versions of the same file.
The recipe separates *deciding* from *installing*:

1. the preset option sets **one flag only** (`preset`) and installs nothing;
2. for each feature, a *Customise* checkbox writes that feature's `cust_X` flag `on`
   (unticked, the flag stays unset — tested as the empty value); the feature's page is
   visible on `cust_X == on`;
3. on the feature page, the variant the preset chose is **Recommended when the preset
   flag is set** (dynamic type), so it comes pre-ticked; the page's options write the
   feature flag (`feat_X`), and nothing else does;
4. all the files are copied by **conditional sets**: a variant is installed when the
   feature is customised and ticked on its page (`cust_X == on AND feat_X == v`), or
   when it is left to the preset and that preset chose it (`cust_X == "" AND
   preset == P`) — one branch applies, so nothing is installed twice.

The rule behind it: **one flag, one writer**. Mod managers keep the flags in a table
updated at every click (last writer wins, deselecting removes), so two options that can
be selected together must never write the same flag — otherwise going back and
re-clicking one of them silently overrides what the other still shows as selected.

Vortex also works out a page's pre-ticked options only while nothing is selected in it: a
page already seen keeps the defaults of the preset chosen then. To always show the chosen
preset's defaults, generate one copy of each feature page per preset, each visible only
with its preset and writing its own flags (the wizard's *Separate pages per preset*). And
keep files off the options of pages shown under a condition: Vortex installs the files of a
selected option even when its page ends up hidden — conditional sets are evaluated the same
way by every manager.

**Project → Preset wizard…** builds all of this for you, from existing pages or from a
quick description of the features (see [[Built-in Tools]]); § 7.5 of the manual gives
the complete XML.

## Welcome and closing pages

The wizard is drawn by the mod manager: an author controls names, descriptions and
images — no fonts, colours or free layout. A welcome page is a first step with a single
*SelectAll* group holding one *Required* option whose description is the welcome text and
whose image is the visual; a closing page is the same as the last step. A page cannot
show a summary of the player's choices (§ 7.6 of the manual).

## Testing

Use the [[Installer Preview]] to walk through the installer as a player and confirm that
options switch type and steps appear or hide as intended; the *file assumptions* panel
simulates which plugins are active. Validation reports unreachable steps and options
(conditions that can never match).

## Where this ends up in the XML

- an option's `<conditionFlags>` (flags it sets) and `<typeDescriptor>` /
  `<dependencyType>` block (a `<defaultType>` plus `<pattern>` entries);
- a step's `<visible>` block;
- `<conditionalFileInstalls>` with one `<pattern>` per conditional set;
- `<moduleDependencies>` at the top of the file;
- inside each, `<dependencies operator="And|Or">` containing `<flagDependency>`,
  `<fileDependency>`, `<gameDependency>`, `<fommDependency>` and nested
  `<dependencies>`.

You never have to edit these by hand, but you can inspect them in the built-in
[[XML editor|Built-in Tools]]. See [[FOMOD Format]] for the file layout.
