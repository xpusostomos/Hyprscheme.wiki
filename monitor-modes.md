# Monitor modes

## Mode

Monitor mode is a combination of resolution and refresh rate. To see available modes, run `hyprctl monitors` and find the `availableModes` field. Modes are sorted by resolution in descending order. Some modes may be duplicated or may have a skewed refresh rate.

### Modes

**Predefined modes cannot be combined**; only one can be selected.

- `preferred` - use the display’s preferred size and refresh rate.
- `highres` - use the highest supported resolution.
- `highrr` - use the highest supported refresh rate.
- `maxwidth` - use the widest supported resolution.

## Custom modelines

You can set up a custom modeline by passing a modeline string as the `mode` field, e.g. `modeline 1071.101 3840 3848 3880 3920 2160 2263 2271 2277 +hsync -vsync`.

> [!NOTE]
In Scheme: `(hl-monitor-rule-add! "DP-1" '((mode . "1920x1080@144")))` — see [[monitors]] for the general shape.

More about modelines can be read here and here.

## Mirrored displays

If you want to mirror a display, use the `mirror` field, set to the output name of the display to mirror (e.g. `mirror = "DP-2"`).

Please remember that mirroring displays will not “re-render” everything for your second monitor, so if mirroring a 1080p screen onto a 4K one, the resolution will still be 1080p on the 4K display. This also means squishing and stretching will occur on aspect ratios that differ (e.g., 16:9 and 16:10).

## VRR

VRR can be enabled globally or on a per-display basis.

Per-display VRR can be configured with the `vrr` field in the monitor rule. Global config can be found in [[config-options]].

Available values:

- `-1` - follow global switch
- `0` - off
- `1` - on
- `2` - fullscreen only
- `3` - fullscreen with `video` or `game` content type

---

*Upstream page: [Configuring — monitor-modes](https://wiki.hypr.land/configuring/core/monitors/modes/)*
