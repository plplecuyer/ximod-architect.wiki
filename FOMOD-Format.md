# FOMOD Format

**FOMOD** (Fallout Mod) is the standard, XML-based format for guided mod installers used by
the major mod managers. A FOMOD lives in a `fomod/` sub-folder of the mod and is made of
two files.

## `fomod/info.xml`
Mod metadata: name, author, version, website, description, groups / categories. XIMOD
builds this from the **Mod information** node.

## `fomod/ModuleConfig.xml`
The installer configuration itself: module name and header image, module dependencies,
required installs, installation steps with their option groups and options (the files each
option installs, its condition flags and dependency patterns), and conditional installs.
XIMOD builds this from the project tree.

XIMOD Architect 2.0 covers the **whole ModuleConfig 5.0 schema**, including the parts
version 1 left out:

- nested `<dependencies>` groups with `And` / `Or` at every level;
- `<moduleDependencies>`;
- `<gameDependency>` and `<fommDependency>` version conditions;
- `alwaysInstall` and `installIfUsable` on files and folders;
- explicit ordering (`order="Explicit"`) of steps, groups and options, and the
  `Ascending` / `Descending` orders;
- `<![CDATA[…]]>` descriptions.

Files written by other tools open without loss: XIMOD keeps what it reads, and the few
constructions it cannot model (unknown elements) are reported on load rather than dropped
at the next save. The `fomod` folder and its files are found whatever their letter case
(`Fomod`, `Info.xml`).

## Encoding
Generated files are written in **UTF-8**, with proper escaping of `&`, `<`, `>`, `"` and
`'`. When reopening files created by other tools, XIMOD detects the encoding (UTF-8 or
UTF-16) so nothing is garbled.

## Compatible mod managers
The generated files work with:

- Mod Organizer 2
- Vortex
- Nexus Mod Manager (NMM)

## Distribution
Mod managers expect the `fomod/` folder at the root of the archive, alongside the mod's
data. XIMOD's **Export distribution archive** produces a correctly laid-out `.zip` or
`.7z` in one click (see [[Built-in Tools]]), and the [[Installer Preview]] shows the final
file tree the manager will install.

See also [[Selection and Plugin Types]] for the option semantics and [[Conditional Rules]]
for the condition constructs.
