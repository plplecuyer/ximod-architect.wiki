# Command Line

XIMOD Architect has a headless mode for scripts and CI pipelines. Run the executable with a
command and no window opens.

```
ximod-architect <command> [options]
```

`<root>` is the mod's root directory (the folder that contains, or will contain, the
`fomod` sub-directory). Every command returns a non-zero **exit code** on failure, so it
can be wired into a build script or a CI job.

## Project commands

| Command | Description |
|---------|-------------|
| `validate <root> [--sizes]` | Validate the FOMOD (project model + ModuleConfig 5.0 schema, referenced files, certain destination conflicts); `--sizes` also measures the install size of the options. |
| `build <root>` | (Re)write `fomod/info.xml` and `fomod/ModuleConfig.xml`. |
| `package <root> [-o FILE]` | Write the FOMOD XML, then build a distribution `.zip`. |
| `batch <manifest.json>` | Validate / build / package several FOMODs — and apply their translations, and replay saved scenarios — from one manifest. |
| `simulate <root> [--scenario <name\|file.json>] [--json]` | Replay the installer: visible steps, selections (defaults or a saved scenario), the final install list with sizes and overwrites, and the total size. |
| `nexus-desc <root> [--format bbcode\|md] [--previous <root>] [--lang <code>] [-o FILE]` | Write the Nexus page description (requirements, options, installation, changelog). |
| `strings <root> [--duplicates] [--csv FILE]` | List every name and description of the FOMOD, or only the groups of identical strings. |
| `backups <root> [--list \| --restore <timestamp> \| --prune N]` | List, restore or prune the rotating backups of the FOMOD XML. |
| `extract <archive> [-o DIR] [--fomod-only]` | Extract a `.zip` / `.7z` mod archive and print its FOMOD root. |

## Plugins and archives

| Command | Description |
|---------|-------------|
| `inspect <plugin.esp>` | Print a plugin's masters, author, ESL flag and light-plugin report. |
| `archive <file.bsa\|file.ba2> [--json]` | List the contents of a Bethesda archive (path, size, compressed). |
| `ba2 <dir> <out.ba2> [game]` | Pack a folder into a general BA2 (experimental, uncompressed). |

## Translation

| Command | Description |
|---------|-------------|
| `translate extract <root> --lang <iso3> [--source-lang <iso3>] [-o FILE]` | List the strings of an existing FOMOD in a translation file. |
| `translate status <FILE> [--strict]` | Show translation progress and issues (`--strict`: exit 3 if incomplete). |
| `translate update <root> <FILE>` | Refresh a translation file after the FOMOD changed. |
| `translate apply <root> <FILE> [--mode inplace\|sibling] [--force-explicit-order] [--force]` | Write the translated FOMOD (`sibling`: `<root>/fomod_<lang>/`, the default; `inplace`: over the originals, after a `.bak` copy). |
| `translate package <root> <FILE> [-o OUT] [--format zip\|7z] [--full] [--name-template T]` | Build an archive of the translation (the translated XML files and a README, or the whole mod with `--full`). |
| `translate export-csv <FILE> <CSV>` / `translate import-csv <FILE> <CSV>` | Exchange the strings with a spreadsheet. |
| `translate tm-learn <FILE>` / `translate tm-apply <FILE>` | Feed the translation memory, or pre-fill a file from it. |

See [[Translating FOMODs]] for the workflow.

## Examples

```bash
# Validate a project, with install sizes
ximod-architect validate "C:\Mods\MyMod" --sizes

# Rebuild the XML files
ximod-architect build "C:\Mods\MyMod"

# Build a distribution archive to a specific file
ximod-architect package "C:\Mods\MyMod" -o "MyMod-1.0.zip"

# Replay a saved scenario and get a JSON report
ximod-architect simulate "C:\Mods\MyMod" --scenario Ultra --json

# What does this plugin need?
ximod-architect inspect "C:\Mods\MyMod\MyMod.esp"
```

`ximod-architect help` prints the full usage; `ximod-architect version` the version.
