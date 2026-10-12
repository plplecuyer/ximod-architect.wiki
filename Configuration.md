# Configuration

Settings are stored in a `Config.ini` file. XIMOD Architect chooses its location
automatically:

- **Portable mode** — if a `Config.ini` already sits **next to the executable**, it is used
  directly and nothing is written elsewhere. This is how the portable `.zip` archives
  behave (they ship a `Config.ini` marker), which is ideal for USB sticks or mod managers.
- **Installed mode** — otherwise the settings go to the per-user configuration directory:
  - **Windows:** `%APPDATA%\XIMOD Architect`
  - **Linux:** `~/.config/XIMOD Architect`
  - **macOS:** `~/Library/Application Support/XIMOD Architect`

  This lets the app be installed under `C:\Program Files` (all users) or another read-only
  location without needing write access there.

## What is stored
`Config.ini` keeps your interface language and country, theme, font size, "replace
newlines" option, splash-screen duration, recent files, the pre/post-save scripts, the
number of backups kept and the autosave interval, whether plugin masters become
conditions automatically, the update-check preferences (`CheckUpdates`,
`LastUpdateCheck`, `SkipUpdateVersion`), and the remembered positions and sizes of the
free tool windows, and the **project-tree colours** (`[TreeColors]`, `TreeDark_<kind>` /
`TreeLight_<kind>` = r,g,b). Templates, the translation memory, extracted archives and crash
recoveries live in sub-folders of the same configuration directory. It is a plain INI file; you normally never edit it by hand.

When the games list is edited with **Tools → Games / categories…** and the shipped
`assets/data/Categories.json` is not writable (e.g. under `C:\Program Files`), the edited
list is saved to `data/Categories.json` in this configuration directory, and that copy is
read first from then on.

> On uninstall (Windows installer), the app and its data are removed but your
> `%APPDATA%\XIMOD Architect` settings are kept on purpose, so a reinstall restores your
> preferences.

## Update check and privacy

When **Check for updates on startup** is enabled (the default), XIMOD queries the public
GitHub Releases API once per day to see whether a newer version exists, and shows a banner if
so (see [[User Interface]]). This is the only network request the application makes: it sends
no personal data, only a standard HTTPS request for the latest release number. `LastUpdateCheck`
records the date of the last check so it runs at most once a day, and `SkipUpdateVersion`
remembers a version you chose to skip. You can turn the whole thing off in
**Settings → Check for updates on startup** (`CheckUpdates=0`); a manual **Help → Check for
updates** still works when you want it.
