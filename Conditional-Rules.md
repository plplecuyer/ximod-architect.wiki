# Conditional Rules

*Added in **version 1.0.2**.*

XIMOD Architect brings the two conditional-rules editors of the FOMOD format directly into
the graphical interface, so you can build "smart", branching installers without hand-writing
any XML. Both editors live in the **Install Steps** tab, they read and write the standard
FOMOD XML, and everything they produce is covered by the [[interactive preview and
validation|Built-in Tools]].

There are two of them:

- the **Plugin dependencies** panel — makes a *single option's* type dynamic;
- the **Step visibility conditions** panel — controls whether a *whole step* is shown.

---

## Plugin dependencies panel

This panel makes an option's **type** depend on the state of the game — typically on whether
a given plugin (`.esp` / `.esm` / `.esl`) is active. It mirrors the "Plugin dependencies"
panel of Wenderer's original FOMOD Creation Tool.

It appears in the **details** of the selected plugin (right column of the Install Steps tab),
below the option's basic properties.

### How it works

1. **Default Type** — the type the option uses when no pattern matches (see
   [[Selection and Plugin Types]] for the five types: *Optional*, *Required*, *Recommended*,
   *NotUsable*, *CouldBeUsable*).
2. **Patterns** — add one or more patterns. Each pattern has:
   - an **Operator** — `And` (all its conditions must match) or `Or` (any of them);
   - the **Type** to apply when the pattern matches;
   - one or more **conditions**:
     - a **File** dependency — a plugin file, with the required state **Active**,
       **Inactive** or **Missing**;
     - a **Flag** dependency — a condition flag set elsewhere in the installer, with the
       value it must hold.

At install time the manager evaluates the patterns and gives the option the type of the first
one that matches; otherwise it uses the Default Type.

### Typical use

Make an option **NotUsable** by default, and **Optional** only when the plugin it patches is
present:

- **Default Type:** `NotUsable`
- **Pattern:** Operator `And` → Type `Optional` → File condition `SkyUI.esp` = **Active**

The option is greyed out until the player has SkyUI active, then it becomes selectable.

---

## Step visibility conditions panel

This panel gives a **step** its own `<visible>` block, so the step appears in the installer
wizard only when its conditions are met. It appears when a step is selected, above (or
alongside) that step's groups.

### How it works

- Set the **Operator** — `And` or `Or`.
- Add **File** and/or **Flag** conditions, exactly as in the Plugin dependencies panel
  (file state Active / Inactive / Missing, or a flag value).

If the conditions do not match, the whole step is skipped and the player never sees it. A step
with no visibility conditions is always shown.

### Typical use

Show a compatibility-patch step only when the mod it patches is installed:

- **Operator:** `And`
- **Condition:** File `SomeMod.esp` = **Active**

Players who don't have `SomeMod.esp` active simply won't be offered the patch step.

---

## Worked example — show several steps from a single multiple-choice page

A page (install step) is never tied directly to an option: it is shown whenever its
**visibility condition** is met. That is how you make one multiple-choice page open a
different step for *each* option the player ticks.

Goal: page 1 offers A, B, C, D; ticking A and B shows pages A and B, ticking A, B and C shows
three pages, and so on.

1. **Page 1 — the choices.** Add a group of type **SelectAny** (any number, including none)
   with the options A, B, C and D.
2. **Each option sets a flag.** On option A, add a **condition flag** that it sets when
   selected — for example `want_A = on`. Do the same for B, C and D (`want_B`, `want_C`,
   `want_D`).
3. **Each target page is shown by its flag.** Create pages A, B, C and D. On each one, open
   the **Step visibility conditions** panel, set the operator to **And**, and add a **Flag**
   condition: `want_A = on` for page A, `want_B = on` for page B, and so on.

Result: ticking A and B sets `want_A` and `want_B`, so only pages A and B appear; the other
pages are skipped. Tick A, B and C and you get three pages. You do not need a catch-all
"choose your own" option — each choice queues its own page automatically.

> **Tip:** use the [[interactive preview|Built-in Tools]] to step through it and confirm the
> right pages appear for each combination of choices.

---

## Where this ends up in the XML

- The Plugin dependencies panel writes each option's `<dependencyType>` block (a
  `<defaultType>` plus `<pattern>` entries with their `<dependencies>` and `<type>`).
- The Step visibility panel writes the step's `<visible>` block (`<dependencies>` with the
  chosen operator).

You never have to edit these by hand, but you can inspect them in the built-in
[[XML editor|Built-in Tools]]. See [[FOMOD Format]] for the file layout and
[[Selection and Plugin Types]] for the meaning of each option type.

> **Tip:** use the [[interactive preview|Built-in Tools]] to test your rules — step through
> the installer as the player will see it and confirm that options switch type and steps
> appear or hide exactly as intended, before you publish.
