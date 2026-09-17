# Performance

This page documents known tricks and fixes to boost performance, in case you run into problems or don’t care about animations.

## Fractional scaling

Wayland fractional scaling is a lot better than before, but it is not perfect. Some applications do not support it yet or the support is experimental at best. If you have problems with your graphics card having high usage or Hyprland feeling laggy, try setting the scaling to integer numbers such as `1` or `2` in your monitor configuration.

> [!NOTE]
> **Not yet available in Scheme.** Setting monitors from Scheme needs a monitor management API (an `hl-monitor`) that does not exist yet (tracked in the project TODO) — monitors are currently configured on the Lua side of your config.

## Low FPS/stutter/FPS drops on Intel iGPU with TLP (mainly laptops)

The TLP defaults are rather aggressive. Setting `INTEL_GPU_MIN_FREQ_ON_AC` and/or `INTEL_GPU_MIN_FREQ_ON_BAT` in `/etc/tlp.conf` to something slightly higher (e.g., to 500 from 300) will reduce stutter significantly or, in the best case, remove it completely.

## How do I make Hyprland draw as little power as possible on my laptop?

Set `decoration:blur:enabled` to `false` to disable fancy, but hungry effects.

> [!NOTE]
> **Not yet available in Scheme.** Setting config options like `decoration:blur:enabled` needs an `hl-config` API that does not exist yet (tracked in the project TODO) — config options are currently set on the Lua side of your config.

## My games work poorly, especially Proton ones

Using `gamescope` tends to fix any and all issues with Wayland/Hyprland.
