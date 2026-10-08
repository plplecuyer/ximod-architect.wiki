# Internationalization

XIMOD Architect ships with **33 interface translations**, loaded dynamically at runtime from
the `assets/locales/` directory. Each language has a folder named with its **ISO 639-3**
code (`eng`, `fra`, `deu`, `jpn`, `zho`, `kor`, `rus`, `tur`, `ara`, …).

- **English** (`eng`) and **French** (`fra`) are the reference translations; every key
  exists in every language (a test enforces it).
- Bundled **Noto** fonts are loaded on demand, per writing system: Japanese, Chinese,
  Korean, Arabic, Greek, Cyrillic, Hebrew, Thai… display correctly everywhere — in the
  interface, in your project's texts and in the translation windows — with no
  missing-glyph boxes.

## User manuals

The full **user manual** is available in **English and French** (PDF), bundled with the
application in the `Manuals` folder and opened by **Help → User manual** (F1) in the
language of the interface.

## Translating the interface

Use the built-in translation editor (**Tools → Translate the interface…**): pick a source
language to read from and a target language to translate into. Macros and `{ $variables }`
are protected automatically, so translations cannot break the interface.

## Adding a new language

1. Create a folder named with the ISO 639-3 code, e.g. `assets/locales/deu/`.
2. Copy `main.ftl` from an existing language.
3. Translate the values (keep the keys and `{ $variables }` unchanged). The translation
   editor does this safely for you.
4. The language appears automatically in Settings on the next launch, for the countries
   where it is spoken (`assets/data/CountryLanguages.json`).

The translation format is [Fluent](https://projectfluent.org/) (`.ftl`). Keys and code-like
literals stay in English; only the human-readable values are translated. Contributions of
new or improved translations are welcome — see [[Contributing]].

## Translating installers

Translating the interface is not the same as translating a **FOMOD**: for that, see
[[Translating FOMODs]].
