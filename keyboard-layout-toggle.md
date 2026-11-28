# Keyboard Layout Toggle (FR AZERTY ↔ US QWERTY)

## Overview

- **Goal**: switch between the French AZERTY (`fr`) and US QWERTY (`us`) layouts with a single shortcut.
- **Shortcut**: `SUPER + Space` (applies to all keyboards).
- **Affected file**: `~/.config/caelestia/hypr-user.lua`

## Context / Root Cause

The session previously loaded only `kb_layout = "fr"`, so no second layout was available to switch to.
`SUPER + Space` was free (`SUPER + ALT + Space` = floating toggle, `SUPER + CTRL + Space` = Caelestia global bind).

Hyprland resolves keybinds using the **first** layout of `kb_layout`. Keeping `fr` first means all AZERTY keysym binds
(`ampersand`, `eacute`, `semicolon`, …, see [`hyprland-azerty-workspaces.md`](file:///home/mathieu/docs/hyprland-azerty-workspaces.md))
keep working on the same physical keys while the US layout is active.

## Solution Implemented

In `~/.config/caelestia/hypr-user.lua`:

```lua
-- fr first: Hyprland resolves binds with the first layout, so AZERTY binds keep working in US mode
hl.config({ input = { kb_layout = "fr,us" }})

-- SUPER + Space : toggle keyboard layout FR <-> US
hl.bind("SUPER + space", hl.dsp.exec_cmd("hyprctl switchxkblayout all next"))
```

The shortcut was also added to `~/docs/shortcuts-cheatsheet.md` (`SUPER + H`).

## Verification & Status

```fish
hyprctl devices | grep -m2 -E 'l "|active keymap'   # expect: l "fr,us" / active keymap: French
hyprctl switchxkblayout all next                    # → English (US)
hyprctl devices | grep -m1 'active keymap'
```

Verified on 2026-11-28: layouts `fr,us` loaded, toggle works both ways, no config errors.

## Maintenance / Handy Commands

```fish
hyprctl switchxkblayout all 0        # force French
hyprctl switchxkblayout all 1        # force US
hyprctl configerrors                 # check Lua config errors after editing
hyprctl reload                       # reload config
```

To add another layout, append it to `kb_layout` (e.g. `"fr,us,de"`); `next` cycles through all of them.
