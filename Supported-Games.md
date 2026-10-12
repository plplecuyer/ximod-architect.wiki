# Supported Games

XIMOD Architect supports every Bethesda game category on Nexus. **Eleven games** are
available out of the box:

- The Elder Scrolls V: Skyrim (Legendary Edition)
- Skyrim Special Edition
- Skyrim VR
- Fallout 3
- Fallout: New Vegas
- Fallout 4
- Fallout 4 VR
- The Elder Scrolls IV: Oblivion
- Oblivion Remastered
- Morrowind
- Starfield

## Extending the list
The games and their categories live in an editable JSON file:
`assets/data/Categories.json`. Since 2.1.0 you do not need to touch it: **Tools →
Games / categories…** adds, corrects or removes a game — identifier, name, Nexus slug,
light-plugin record limit, base master files, Nexus categories — checks the entries as you
type and applies the new list immediately. If the shipped file is read-only, the edits go
to a per-user copy that is read first (see [[Configuration]]). Editing the JSON by hand
still works; restart the app afterwards. This list was compiled from Nexus for
each Bethesda game (it is not derived from the original tool, which targeted Fallout 4).

Related data files in `assets/data/` — `Countries.json`, `Languages.json`,
`CountryLanguages.json` — power the country/language explorer (see [[Built-in Tools]]).
