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
`assets/data/Categories.json`. You can add a game or adjust categories **without
recompiling** — edit the file and restart the app. This list was compiled from Nexus for
each Bethesda game (it is not derived from the original tool, which targeted Fallout 4).

Related data files in `assets/data/` — `Countries.json`, `Languages.json`,
`CountryLanguages.json` — power the country/language explorer (see [[Built-in Tools]]).

## Beyond Bethesda
The built-in game list only fills in the Nexus **categories** stored in `info.xml`; it does
**not** limit where your installer can be used. FOMOD is a *mod-manager* format, so anything
XIMOD Architect produces works in **any game handled by a FOMOD-capable manager** such as
[Vortex](https://www.nexusmods.com/about/vortex/) or
[Mod Organizer 2](https://www.nexusmods.com/skyrimspecialedition/mods/6194) — Palworld and
others included. Bethesda games remain the primary focus (and the games that ship in the
list), but you can build a working FOMOD for any such game today: just pick the closest game
when filling in the mod info, or extend `Categories.json` as described above.
