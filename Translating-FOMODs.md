# Translating FOMODs

Version 2 adds a complete workflow for translating an **existing** installer — yours or
someone else's — without touching its structure. It lives in **Project → Translate a
FOMOD…** and in the `translate` command of the [[Command Line]].

## How it works

XIMOD never loads a third-party FOMOD into the editor to translate it: that path can lose
constructions the editor does not model. Instead, a **lossless XML patcher** replaces only
the targeted strings in `info.xml` and `ModuleConfig.xml` — names, descriptions, group and
option names, flag *labels* are left alone — so the translated files are byte-for-byte
identical to the originals everywhere else. The translation itself is kept in a
**sidecar file** (`*.ximod-translation`, JSON) under `fomod/translations/`, one per
language, which can be versioned, shared and updated.

## The translation window

1. **Open a mod folder…**, an **archive** (`.zip` / `.7z`, as downloaded from Nexus) or
   the active project, and choose the source and target languages.
2. The table lists every translatable string with its context, **status**
   (untranslated, translated, pre-filled automatically, fuzzy, obsolete, locked), source
   and target. Type the translation in the target column; ↑ ↓ and Page Up / Page Down move
   between rows, the detail pane shows long descriptions, and a checkbox shows spaces and
   line breaks.
3. **Unique texts** groups identical strings (a description repeated in ten options is
   translated once and propagated); the "× N" badge shows how many rows share a text.
4. **Do not translate** locks strings that must stay as they are (author, website, proper
   names). Validation reports placeholders, line-break and length problems before export.
5. The **translation memory** of the language pair fills in strings seen before (marked
   "to review"), and a **glossary** flags terms translated inconsistently.
6. **Export CSV… / Import CSV…** exchange the table with a spreadsheet; **Preview
   translated** opens the [[Installer Preview]] on the translated copy.

## When the original mod changes

**Update from folder** re-reads the FOMOD and merges it with the translation: new,
changed (marked *fuzzy*), moved and removed strings are reported, and nothing already
translated is lost.

## Exporting

- **Apply** writes the translated FOMOD next to the original (`fomod_<lang>/`, the
  default) or over it after a `.bak` copy.
- **Package** builds a ready-to-upload archive: the two translated XML files and a README
  (the default), or the whole translated mod (`Full mod`, if the author allows
  redistribution). The file name follows a template with `{name}`, `{version}`, `{LANG}`,
  `{lang}`, `{lang3}` and `{langname}` tokens; the mod name can be suffixed ("[FR]") and
  the translator added to the author field.

## From the command line

```bash
ximod-architect translate extract "C:\Mods\SomeMod" --lang fra -o fra.ximod-translation
ximod-architect translate status   fra.ximod-translation --strict
ximod-architect translate update   "C:\Mods\SomeMod" fra.ximod-translation
ximod-architect translate apply    "C:\Mods\SomeMod" fra.ximod-translation --mode sibling
ximod-architect translate package  "C:\Mods\SomeMod" fra.ximod-translation --format 7z
```

`translate export-csv` / `import-csv` and `tm-learn` / `tm-apply` cover the CSV exchange
and the translation memory; a `batch` manifest can apply several translations at once.

> XIMOD does not call any machine-translation service: no text leaves your computer.
