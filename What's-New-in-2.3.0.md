# What's New in 2.3.0

Version 2.3.0 (October 2026) completes the preset wizard. After TheRealDoctorNormal's tests
on 2.2.2, a reading of the installer code of Vortex (fomod-installer) and Mod Organizer 2
showed why a page could keep the previous preset's defaults, and how to avoid it. The manual
describes the new structure in § 7.5 and § 8.29, and the full change list is in
[`CHANGELOG.md`](https://github.com/plplecuyer/ximod-architect/blob/main/CHANGELOG.md).
For the previous versions, see [[What's New in 2.2.2]] and [[What's New in 2.2.1]].

## One checkbox per page again

The installation-mode page holds the **Preset** group and a single **Customise** group,
one checkbox per feature page, as before 2.2.2. The rule of 2.2.2 is kept — **one flag, one
writer**: the checkbox alone writes its page's `cust_X` flag. An unticked box writes
nothing; deselecting it removes the flag, and both Vortex and Mod Organizer 2 read a flag
that is not set as the empty value, which a condition can test. The conditional installs
become:

- installed from the page: `cust_X == on AND feat_X == v`;
- installed from the preset: `cust_X == "" AND preset == P`.

The flags are still a pure function of what the user sees selected, so what is shown is
what gets installed, whatever the order of the clicks.

## Separate pages per preset

Vortex works out what is pre-ticked on a page only while none of its groups has a
selection. A page already seen keeps the defaults of the preset chosen then: if the user
opens a feature page, goes back and picks another preset, the page still shows the first
preset's choices (Mod Organizer 2 applies the defaults again; the issue was reported to the
Vortex team). Nothing wrong is installed — the user sees what will be installed — but the
defaults are not the ones they expect.

The new wizard option **Separate pages per preset** avoids it. Each feature page is
generated once per distinct set of preset choices:

- presets that choose the same options on a page share one copy, and *No preset* shares
  the copy of the presets that choose nothing there;
- each copy is visible only with its presets (`cust_X == on AND preset == …`) and writes its
  own flags, so the selections left on a hidden copy never count;
- each copy is therefore shown for the first time with the right defaults, and the user
  still sees one page per feature.

### Working with the copies

The copies follow one another in the project tree under the same name. The **first one**,
shown with *No preset*, keeps the page's flag names and is the **template**:

- to change a page (options, names, descriptions, images), edit the template, then run
  **Project → Preset wizard…** and **Apply**: the other copies are regenerated from it;
- to add options, add them to the template, run the wizard, tick them in the presets'
  columns, Apply;
- to add a feature page, create it, run the wizard, tick it, set the presets' choices,
  Apply; unticking a page turns it back into an ordinary page with its files;
- presets are added or removed in the wizard; the copies follow.

**Project → Validate FOMOD** warns when a copy was edited instead of the template, since the
next Apply would discard the change. The option can be switched on or off on an existing
installer: Apply converts it both ways.

## Two new checks

- **Files on a conditional page.** Vortex installs the files of every option selected
  during the installation — even on a page that ends up hidden because the user went back
  and changed the choice that showed it. Mod Organizer 2 installs only those of the visible
  pages. A page shown only under a flag condition whose options carry files is now reported:
  move those files to conditional installs keyed on the same flags (the wizard already does).
- **Per-preset copy edited by hand**, see above.

A condition testing the empty value (an unset flag) is no longer reported as testing a value
that no option sets.

## Also

- **Fallout 76** (masters `SeventySix.esm` and `NW.esm`) and **Palworld** join the built-in
  games list, with their Nexus categories.
- Wizard names: *Customise group* and *Checkbox label* (`{name}` stands for the page name
  and is required) replace the 2.2.2 fields.
- Updating an installer: open the project, run the wizard, tick *Separate pages per preset*
  if you want it, Apply. Structures made by 2.1.0, 2.2.1 and 2.2.2 are recognised, with the
  same flag names.
- New splash screen; manual (32 languages) updated in § 7.5 — with the XML example of the
  new structure — and § 8.29; interface strings translated in all 33 languages
  (873 messages per locale); dependencies refreshed.
