# Environment variables

Environment variables that matter to Hyprland must be set **before the
display server initializes** — in your launch environment (e.g. in your
shell profile, your session file, or with `systemctl --user import-environment`
/ uwsm). The scheme config loads after initialization and cannot set them,
so upstream's config-language `env()` calls don't apply here; use plain
`export` lines:

```sh
export GTK_THEME=Nord
```

> [!WARNING]
> Please avoid putting Wayland-specific environment variables in `/etc/environment`. On traditional distros, doing so will cause all sessions (including Xorg ones) to pick them up, likely breaking them.

Please make sure you know what you are doing before copy-pasting environment variables listed here. Some of them are for debugging, others may cause system instability if not used correctly.

## Hyprland Environment Variables

- `HYPRLAND_TRACE=1` - Enables more verbose logging.
- `HYPRLAND_NO_RT=1` - Disables realtime priority setting by Hyprland.
- `HYPRLAND_NO_SD_NOTIFY=1` - If systemd, disables the `sd_notify` calls.
- `HYPRLAND_NO_SD_VARS=1` - Disables management of variables in systemd and D-Bus activation environments.
- `HYPRLAND_CONFIG=/path/to/hyprland.scm` - Specifies where you want your Hyprland configuration.

## Aquamarine

- `AQ_TRACE=1` - Enables trace logging (very verbose).
- `AQ_DRM_DEVICES=...` - Set an explicit list of DRM devices (GPUs) to use. It's a colon-separated list of paths, the first will be used as the primary GPU. Example: `/dev/dri/card1:/dev/dri/card0`.
- `AQ_FORCE_LINEAR_BLIT=0` - Disables forcing linear explicit modifiers on Multi-GPU buffers to potentially workaround NVIDIA issues.
- `AQ_MGPU_NO_EXPLICIT=1` - Disables passing of explicit fences for multi-GPU scanouts.
- `AQ_NO_MODIFIERS=1` - Disables modifiers for DRM buffers.
- `AQ_NO_KMS_REQUIREMENT=1` - Disable KMS requirement for starting on headless GPUs.
- `AQ_NO_ATOMIC=1` - **(HEAVILY NOT RECOMMENDED)** Disable atomic modesetting.

## Mouse cursor

- `XCURSOR_THEME=MyCursorTheme` - Set your cursor theme. The theme needs to be installed and readable by your user.
- `XCURSOR_SIZE=24` - Set cursor size.
- `HYPRCURSOR_THEME=MyHyprcursorTheme` - Set the hyprcursor theme.
- `HYPRCURSOR_SIZE=24`

## Qt

- `QT_QPA_PLATFORMTHEME=qt6ct` - Tells Qt based applications to pick your theme from qt6ct.
- `QT_AUTO_SCREEN_SCALE_FACTOR=1` - (From the Qt documentation) enables automatic scaling, based on the monitor's pixel density.
- `QT_WAYLAND_DISABLE_WINDOWDECORATION=1` - Disables window decorations on Qt applications.

## GTK

- `GTK_THEME=yourVeryPrettyTheme` - Set a GTK theme manually, for those who want to avoid appearance tools such as lxappearance or nwg-look.

## NVIDIA-specific

See the NVIDIA page on the upstream Hyprland wiki.

## GUI toolkits' backend

- `GDK_BACKEND=wayland,x11,*` - GTK: Use Wayland if available; if not, try X11 and then any other GDK backend.
- `QT_QPA_PLATFORM=wayland;xcb` - Qt: Use Wayland if available, fall back to X11 if not.
- `SDL_VIDEODRIVER=wayland` - Run SDL2 applications on Wayland. Remove or set to `x11` if games that provide older versions of SDL cause compatibility issues.
- `CLUTTER_BACKEND=wayland` - Clutter package already has Wayland enabled, this variable will force Clutter applications to try and use the Wayland backend.

---

*Upstream page: [Configuring — environment-variables](https://wiki.hypr.land/configuring/core/environment-variables/)*
