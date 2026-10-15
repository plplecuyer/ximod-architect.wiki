# FAQ & Troubleshooting

### The Windows installer says "unknown publisher" / SmartScreen blocks it
The installer is not code-signed, so Windows SmartScreen shows *"Windows protected your
PC"*. Click **More info → Run anyway**. This is expected for unsigned installers; the app is
safe. A signed build would remove the warning.

### I ticked "desktop icon" but it didn't appear
The shortcut *is* created — Windows Explorer sometimes doesn't repaint the desktop
immediately. Press **F5** on the desktop (or sign out and back in) and it appears. The
installer places it on the all-users desktop.

### Where are my settings stored?
In portable mode, next to the executable; when installed, in `%APPDATA%\XIMOD Architect`
(Windows), `~/.config/XIMOD Architect` (Linux) or `~/Library/Application Support/XIMOD
Architect` (macOS). See [[Configuration]].

The recent projects (File → Recent, `[RecentFiles]`) are stored in that same file: when
XIMOD is installed, the `Config.ini` that matters is the per-user one, not a copy next to the
executable. A project is added to the list when you open it and every time you save it.

### How do I set where a file or folder is installed (the destination)?
Select the option (or open *Required files* / a conditional set) and click in the
**Destination** cell of the row in the *Source* table, then type the path relative to the
game's `Data` folder, e.g. `SKSE\Plugins`. An empty cell — shown as *(root of Data)* —
installs at the root of `Data`, which is right when the source folder already mirrors the
game's layout (`meshes`, `textures`, `SKSE`…). To set one destination for many files at
once, use the destination field of the group, of the page, of *Required files* or of a
conditional set. See [[User Interface]].

### How do I make an option depend on another mod's .esp (as in FOMOD Creation Tool)?
In the option's editor, open **Option dependencies**: set the *Default Type* (e.g.
*NotUsable*), click **New Pattern**, choose the pattern's type (e.g. *Optional* or
*Recommended*), then **Add Condition** with type **File**, the plugin's file name
(e.g. `SkyUI_SE.esp`) and the state *Active* (or *Inactive* / *Missing*). The same File
conditions drive a page's *Visibility conditions* and the *Conditional installs*. When you
add a plugin to an option, XIMOD also reads its masters and adds those that are neither game
files nor installed by your mod as File conditions automatically. See [[Conditional Rules]].

### How do I reorder steps, groups or options?
Drag them in the project tree (an option can be dropped into another group). The order
matters in a FOMOD: it is the order the player sees. See [[User Interface]].

### How do I reuse a step, group or option from another mod?
Open both FOMODs (each in its own tab, or in two XIMOD windows), select the node, **Edit →
Copy** (Ctrl+C), switch to the other project, select where it should go and **Edit → Paste**
(Ctrl+V). XIMOD then lists the files the node uses that are missing from this mod's folder
and the flags it tests that nothing sets here. See [[Built-in Tools]].

### I renamed or moved files and the project lost track of them
Use **Project → Find missing files…**: it lists what no longer exists and proposes the new
location (same name elsewhere, or a similar name where it was); **Apply** fixes all the
references at once. Next time, rename from XIMOD with **Rename on disk…** in the files
table and the references follow automatically. See [[Built-in Tools]].

### The installer only remembers the last page I selected
A condition flag holds **one value at a time**. If several options of a menu page set the
same flag to different values, only the last one survives and only one later page can
open. Give each option its **own flag** and test that flag on its page. The condition
editor shows at a glance which option sets what. See [[Conditional Rules]].

### A FOMOD made with another tool shows a warning on load
XIMOD reports the constructions it cannot model instead of dropping them silently. Nested
conditions, module dependencies and the other ModuleConfig 5.0 features are supported, so
this is rare; see [[FOMOD Format]].

### Some characters show as empty squares
That means a glyph is missing from the current font. XIMOD bundles Noto fonts for every
writing system and loads them on demand; if you see boxes, make sure the `assets/fonts`
folder shipped alongside the executable. Fonts are chosen per writing system (Japanese,
Chinese, Korean, Arabic, Greek…), including for the texts of your own project.

### Linux: the app won't start / missing libraries
Install the runtime dependencies with `packaging/linux/build-deps.sh` (Debian/Ubuntu,
Fedora, Arch). See [[Building from Source]].

### macOS: "cannot be opened because the developer cannot be verified"
Release builds are signed ad-hoc (not notarized). Right-click the app → **Open**, then
confirm, to allow it the first time.

### Does XIMOD connect to the internet? How do the update notifications work?
By default XIMOD checks once per day, on startup, whether a newer version is available, and
shows a banner if so. That is the only network request it makes — a single HTTPS call to the
public GitHub Releases API, sending no personal data. It never downloads or installs anything
automatically; you follow a link to Nexus or GitHub. You can disable it in **Settings → Check
for updates on startup**, or trigger it manually with **Help → Check for updates**. See
[[Configuration]].

### A `backups` folder appeared inside my `fomod` folder
That is intended: before each save, XIMOD copies the previous `info.xml` and
`ModuleConfig.xml` to `fomod/backups/<date-time>/` so you can compare or roll back with
**File → Restore a backup…**; only the most recent ones are kept (Settings → *Backups to
keep*, `0` disables them). The folder is **excluded automatically** from **File → Export
distribution archive…**. If you compress the mod by hand, leave that folder out, or empty
it with *Delete all backups* in the restore window first. See [[Built-in Tools]].

### How do I make presets that the player can still adjust?
Use **Project → Preset wizard…** — it builds the whole "preset + customise" pattern,
with the preset's choices pre-ticked on the feature pages and no double installs. The
technique is explained on [[Conditional Rules]].

### Can I use it without a GUI?
Yes — see [[Command Line]]: `validate`, `build`, `package`, `batch`, `simulate`,
`translate`, `inspect`, `archive`…

### Can I translate a FOMOD I downloaded?
Yes, without touching its XML structure: see [[Translating FOMODs]].
