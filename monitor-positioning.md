# Positioning

> [!WARNING]
> No monitors can overlap. Overlapping monitors will raise a warning and will not be registered.

## Position

The position is calculated with the scaled (and transformed) resolution, meaning if you want your 4K monitor with scale 2 to the left of your 1080p one, you’d use the position `1920x0` for the second screen (3840 / 2). If the monitor is also rotated 90 degrees (vertical), you’d use `1080x0`.

“Invalid scale” warnings will pop up if your scale does not create valid logical pixels. A valid scale must divide your resolution cleanly (without decimals). For example:

- 1920×1080 / 1.5 = 1280×720 → ok
- 1920×1080 / 1.4 = 1371.4286×771.42857 → not ok.

### Positions

- `auto` - let Hyprland decide on a position. By default, it places each new monitor to the right of existing ones, using the monitor’s top left corner as the root point.
- `auto-right/left/up/down` - place the monitor to the right/left, above or below other monitors, also based on each monitor’s top left corner as the root.
- `auto-center-right/left/up/down` - place the monitor to the right/left, above or below other monitors, but calculate placement from each monitor’s center rather than its top left corner.

If direction in special position is specified for the first output in the monitor layout, it will be ignored and monitor will be placed at (0,0).

The direction is always from the center out, so you can specify `auto-up`, then `auto-left`, but the left monitors will just be left of the origin and above the origin. You can also specify duplicate directions and monitors will continue to go in that direction.

**Examples**

> [!NOTE]
In Scheme: `(hl-monitor-rule-add! "DP-2" '((position . "1920x0")))` (or `"auto"`) — see [[monitors]].

Placing DP-1 at `0x0` and DP-2 at `1920x0` will tell Hyprland to put DP-2 on the *right* of DP-1, while placing DP-1 at `1920x0` and DP-2 at `0x0` will tell Hyprland to put DP-1 on the *right* of DP-2.

The `position` may contain *negative* values, so the above example could also be written with DP-1 at `0x0` and DP-2 at `-1920x0`.

As another example, DP-2 at `0x-1080` (with DP-1 at `0x0`) will tell Hyprland to put DP-2 *above* DP-1, while DP-2 at `0x1080` will tell Hyprland to put DP-2 *below*.

## Rotation

If you want to rotate a monitor, use the `transform` field.

Transform values have the following meanings:

- 0: normal (no transforms)
- 1: 90 degrees
- 2: 180 degrees
- 3: 270 degrees
- 4: flipped
- 5: flipped + 90 degrees
- 6: flipped + 180 degrees
- 7: flipped + 270 degrees

---

*Upstream page: [Configuring — monitor-positioning](https://wiki.hypr.land/configuring/core/monitors/positioning/)*
