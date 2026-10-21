# What's New in 2.2.2

Version 2.2.2 (October 2026) fixes, for good, the installers built by the preset wizard.
TheRealDoctorNormal tested 2.2.1 on a real mod and found that clicking through the pages,
going back and choosing again could still install files that were not shown as selected, or
leave out files that were. The manual describes the new structure in § 7.5 and § 8.29, and
the full change list is in
[`CHANGELOG.md`](https://github.com/plplecuyer/ximod-architect/blob/main/CHANGELOG.md).
For the next version, see [[What's New in 2.3.0]]; for the previous versions, see
[[What's New in 2.2.1]] and [[What's New in 2.2.0]].

## The cause: one flag, several writers

Mod managers keep the condition flags in a table updated at every click: selecting an
option writes its flags, deselecting it removes the flags it wrote, and the last writer wins.
In the 2.2.1 structure, a preset wrote the *Customise* flags and the feature flags, the
*Customise* checkboxes wrote them too, and so did the options of the feature pages. Ticking
*Customise* and then clicking a preset again silently turned the page's flag back off; picking
a variant on a page, going back and re-ticking *Customise* reset the feature flag. The screen
showed one thing, the flag table held another.

## The fix: one flag, one writer

The wizard now generates a structure where every flag is written by a single group of
mutually exclusive options:

- the **Preset** group writes `preset` only (a preset, or *No preset (build my own)*);
- for each feature page, a two-option group — ***Use the preset's choices*** / ***Customise*** —
  writes that page's `cust_…` flag `off` or `on`, and nothing else does; it replaces the
  *Customise* checkboxes;
- the options of a feature page write the feature's flags, as before, and the *Customise*
  option no longer resets them.

The conditional installs are unchanged: a variant is installed when its page is customised and
it is ticked there, or when the page is left to the preset and that preset chose it. The state
of the flags is now a pure function of what the user sees selected, whatever the order of the
clicks, so what is shown is what gets installed. A model of the two mod-manager behaviours
(the flag table of Vortex, the page-by-page evaluation of Mod Organizer 2) is part of the test
suite and replays random click-and-go-back sessions on the generated structure.

## Updating an existing installer

Open the project in 2.2.2, run **Project → Preset wizard…** and click **Apply**. Structures
made by 2.1.0, 2.2.1 and 2.2.2 are all recognised: the wizard reloads your pages, names and
presets, rebuilds the structure the new way and keeps the flag names. If you had moved the
installation-mode page after a welcome page, it stays there. Then check a few combinations
with the [[Installer Preview]] and publish the update.

## Also

- The wizard's names: the *Customise group* field becomes the *"Use the preset" option* field;
  the *Customise* option label no longer needs `{name}` (it is optional).
- No more empty squares: the help marker next to section titles, the close buttons and the
  arrows of some messages now render in every interface language.
- Manual (32 languages): § 7.5 rewritten around the one-writer rule, with a new XML example;
  § 8.29 updated. Interface strings translated in all 33 languages.
