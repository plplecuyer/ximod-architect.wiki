# What's New in 2.2.1

Version 2.2.1 (October 2026) fixes the preset wizard and the installers it builds, and adds
what was missing to maintain them. It follows testing by TheRealDoctorNormal on a real
installer of more than 40 pages. The manual describes these changes in § 4.2, § 4.4, § 7.5
and § 8.29, and the full change list is in
[`CHANGELOG.md`](https://github.com/plplecuyer/ximod-architect/blob/main/CHANGELOG.md).
For the fix that followed, see [[What's New in 2.2.2]]; for the features of 2.2.0, see
[[What's New in 2.2.0]].

## Fixed

- **Files from a hidden page.** In an installer built by the [[Built-in Tools|preset wizard]],
  a user who opened a feature page, then went back to the first page and hid it, could still
  get the files the preset chose on that page: mod managers keep the flags of a page already
  seen. Every *Customise* flag is now set explicitly on the first page — off by the chosen
  preset or by *No preset*, on by the *Customise* option — and each file is installed only
  when its page is customised and the option is ticked there, or when the page is not
  customised and the chosen preset picked it. What is ticked on the customised pages is what
  gets installed.
- **Two *None* options in Vortex.** Vortex adds its own *None* to *SelectAtMostOne* groups. A
  group that receives the wizard's *None* now becomes *SelectExactlyOne*, so only one is shown.
- **ZIP export dates.** Exported ZIP archives (and translation packages) dated every file
  1980-01-01; each file now keeps its modification date. 7z archives already did.

## Added

- **Run the preset wizard again.** On a project it already transformed, the wizard opens
  with the existing pages, names and presets loaded. Add or change presets, tick more pages,
  and *Apply* rebuilds the structure in one undoable step instead of stacking a second one.
  The flag names stay the same, so an update of your mod stays compatible with its previous
  release.
- ***No preset (build my own)*.** The Preset group is now a single choice that ends with this
  option, for users who want to pick everything from the *Customise* pages. Its name is set
  in the wizard.
- **One destination for all conditional sets.** The *Conditional Installs* tab sets one
  destination on every file of every conditional set at once, and the group / page
  destinations now also reach the files the wizard moved to conditional installs.

## Good to know

Mod managers work out what is pre-ticked on a page the first time it is shown. If a user
opens a feature page, goes back and picks another preset, the page keeps the earlier ticks.
Since 2.2.1 those ticks are exactly what gets installed, so nothing happens behind the
user's back (manual § 7.5).

## Updating an existing installer

Open the project in 2.2.1, run **Project → Preset wizard…** again and click **Apply**: the
structure is rebuilt with the new conditions and the same flag names. Then check every
combination with the [[Installer Preview]].

## Compatibility

Projects and FOMODs saved by 2.2.0 open unchanged. The interface strings are translated in
all 33 languages (868 messages per locale), the dependencies are refreshed, and building
from source still requires **Rust 1.99.0** or later.
