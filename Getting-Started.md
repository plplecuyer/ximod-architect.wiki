# Getting Started

## First launch

The very first time you start XIMOD Architect, the interface opens in English and the
Settings window appears so you can pick your **country** and **interface language**. Once
you save, subsequent launches start directly in your chosen language.

## Create a new project

1. **File → New**, then select a **root directory** — the folder that contains (or will
   contain) your mod's files and the `fomod` sub-folder.
2. Fill in the mod details in the **Mod Info** tab: name, author, version, website,
   category, description, and an optional header image.

## Build the installer

3. In the **Install Steps** tab, add one or more **installation steps**.
4. Within each step, add **plugin groups** and choose a selection type (for example
   *SelectExactlyOne*). See [[Selection and Plugin Types]].
5. Add **plugins** to each group, with a description, image, default type, condition flags
   and the files/folders they install.
6. Use the **Required Installs** tab for files always installed, and **Conditional
   Installs** for files installed only when certain flags/dependencies match.

## Save and export

7. **File → Save** writes `fomod/info.xml` and `fomod/ModuleConfig.xml` into your root
   directory.
8. **File → Export distribution archive** produces a ready-to-upload `.zip`, laid out
   exactly as mod managers and Nexus expect. See [[Built-in Tools]].

## Going further: conditional rules

To build a "smart" installer that reacts to what the player already has, use the conditional
editors in the **Install Steps** tab (added in **1.0.2**): the **Plugin dependencies** panel
makes an option's type depend on an `.esp` state or a flag, and the **Step visibility
conditions** panel shows a step only when its conditions match. See [[Conditional Rules]].

## Tips

- Click an item in a list to **select** it and view its details; use the **arrow buttons**
  to **reorder** the selected step/group/plugin (the order matters in a FOMOD). See
  [[User Interface]].
- The **XML editor** validates your `ModuleConfig.xml` live; the **Properties** window is a
  handy country/language reference. See [[Built-in Tools]].
- Use the **interactive preview** to test your conditional rules before publishing — step
  through the installer as the player will see it. See [[Built-in Tools]].
