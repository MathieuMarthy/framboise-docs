# tailscale-toggle — Tailscale up/down toggle with Caelestia toast

## Overview

**Goal**: one command that brings Tailscale up when it is stopped and down when it is running, with a Caelestia toast showing the result (same toast mechanism as [`battery-alert.md`](file:///home/mathieu/docs/battery-alert.md)).

**Affected components**:
- Script: `~/.local/bin/tailscale-toggle`
- `tailscale` CLI / `tailscaled.service`
- Caelestia toaster (`caelestia shell toaster`)

---

## Context / Root Cause

- `tailscale up` / `tailscale down` normally need root. The Tailscale operator is set to `mathieu` (`OperatorUser` in `tailscale debug prefs`), so the user can run them without `sudo`.
- The current state is read from `tailscale status --json` → `.BackendState` (`Running`, `Stopped`, `NeedsLogin`, …). Anything other than `Running` is treated as "down", so toggling it runs `tailscale up`.

---

## Solution Implemented

File: [`~/.local/bin/tailscale-toggle`](file:///home/mathieu/.local/bin/tailscale-toggle)

| Command | Effect |
| :--- | :--- |
| `tailscale-toggle` | Toggle: `down` if `Running`, otherwise `up` |
| `tailscale-toggle up` | Force `tailscale up` |
| `tailscale-toggle down` | Force `tailscale down` |

Toasts:
- `up` succeeded → `success`, "Tailscale connected", Tailscale IPv4, icon `vpn_lock`
- `down` succeeded → `warn`, "Tailscale disconnected", icon `vpn_key_off`
- failure → `error` toast with the `tailscale` error output, exit code 1

```bash
toast() {
    caelestia shell toaster "$1" "$2" "$3" "$4" 2>/dev/null || true
}
```

Dependencies: `tailscale`, `jq`, `caelestia`.

---

## Verification & Status

```fish
tailscale-toggle; tailscale status --json | jq -r .BackendState   # → Stopped
tailscale-toggle; tailscale status --json | jq -r .BackendState   # → Running
```

Tested on 2026-12-07: both directions work and show the toast.

---

## Maintenance / Handy Commands

```fish
# Operator lost (e.g. after a Tailscale reset) → "access denied" toast
sudo tailscale set --operator=$USER

# Service state
systemctl status tailscaled
tailscale status
```
