# Cemu (Flatpak): black/grey game screen after the Mesa `26.08-extra` runtime update

## Overview

- **Symptoms** (since 2026-12-01, right after a `flatpak update`):
  - **OpenGL backend**: game window stays black/grey, but audio plays and controller input works.
    Terminal shows `ImGui_ImplOpenGL3_CreateDeviceObjects: failed to compile vertex shader!` in a loop.
  - **Vulkan backend**: game starts, then the GPU hangs (`xe ... Timedout job ... in cemu`, `VK_ERROR_DEVICE_LOST`) on the first button press. The hung process keeps running at 250 %+ CPU and fills `log.txt` at ~40 MB/s.
- **Affected**: `info.cemu.Cemu` (system Flatpak, Cemu 2.6, bundled wxWidgets 3.2), Hyprland/Wayland, Intel Lunar Lake iGPU.
- **Not affected**: host Mesa (pacman `mesa` 26.3.1).

## Context / Root Cause

Cemu's `wxGLCanvas` (wxWidgets EGL backend) calls `eglChooseConfig` with only
`DEPTH 16, STENCIL 8, RGBA 8/8/8/8` and **no `EGL_RENDERABLE_TYPE`**, so EGL uses the default `EGL_OPENGL_ES_BIT` (GLES 1).
The Mesa build `org.freedesktop.Platform.GL.default//26.08-extra` commit `b813cff5…` (built 2026-11-30) exposes **no GLES1-renderable configs**, so wxWidgets fails:

```text
Message: Failed to get an EGLConfig for the requested attributes.
Message: Invalid EGLConfig for OpenGL
GL_RENDERER: unknown
```

Found by breaking on `eglChooseConfig` with `gdb` from the SDK (`flatpak run --devel --command=gdb ...`) and comparing config counts:

| Mesa runtime mounted in Cemu | default (ES1) | GL bit |
| :--- | :--- | :--- |
| `26.08-extra` `b813cff5…` (2026-11-30) | **0** | 10 |
| `26.08-extra` `4d87aeea…` (2026-10-26) | 5 | 10 |
| host Mesa 26.3.1 | 4 | 8 |

**Traps that cost time while debugging:**

1. Both `GL.default//26.08` **and** `GL.default//26.08-extra` are installed. Both get mounted on `/usr/lib/x86_64-linux-gnu/GL/default`, and **`-extra` wins**. Rolling back `26.08` alone has no effect.
2. Those runtimes exist in **both the user and the system installation**. Flatpak uses the **user** one first, so `sudo flatpak update --system --commit=...` has no effect.
3. A `flatpak mask` also blocks `flatpak update --commit=...` on that ref: remove the mask first.

Check what is actually mounted in the sandbox:

```fish
flatpak run --command=sh info.cemu.Cemu -c 'grep -o "GL.default=[0-9a-f]*" /.flatpak-info'
```

## Solution Implemented

Rolled back the **user** `26.08-extra` Mesa runtime to the 2026-10-26 build and masked it (no sudo needed):

```fish
flatpak update --user -y --commit=4d87aeea9f59d46e1d7189c0c7b5c6ab608ef6400ac0960f4561adb9933241ff org.freedesktop.Platform.GL.default//26.08-extra
flatpak mask --user org.freedesktop.Platform.GL.default//26.08-extra
```

Cemu graphics backend left on OpenGL (`<Graphic><api>0</api>` in `~/.var/app/info.cemu.Cemu/config/Cemu/settings.xml`). Backup: `settings.xml.bak-opengl`.

The system-level rollbacks/masks tried along the way (`Platform//26.08`, `GL.default//26.08`) were not needed and should be undone:

```fish
sudo flatpak mask --system --remove org.freedesktop.Platform//26.08
sudo flatpak mask --system --remove org.freedesktop.Platform.GL.default//26.08
sudo flatpak update --system -y
```

## Verification & Status

```fish
flatpak run --command=sh info.cemu.Cemu -c 'grep -o "GL.default=[0-9a-f]*" /.flatpak-info'   # expect 4d87aeea…
flatpak mask --user                                                                        # expect GL.default//26.08-extra
grep -E 'GL_RENDERER|EGLConfig' ~/.var/app/info.cemu.Cemu/data/Cemu/log.txt                 # expect a real Intel renderer, no EGLConfig assert
```

## Maintenance / Handy Commands

```fish
# Once a fixed Mesa runtime ships, lift the mask, update, and test a game
flatpak mask --user --remove org.freedesktop.Platform.GL.default//26.08-extra
flatpak update --user

# Commit history of a runtime branch
flatpak remote-info --user --log flathub runtime/org.freedesktop.Platform.GL.default/x86_64/26.08-extra

# If Cemu hangs (Vulkan DEVICE_LOST): stop it before the log fills the disk
pkill -f Cemu_relwithdebinfo
truncate -s 0 ~/.var/app/info.cemu.Cemu/data/Cemu/log.txt
```
