# Monitors

## Fields

All fields beyond `output` are optional and fall back to sensible defaults.

| Field | Description | Type | Default |
|---|---|---|---|
| 'output | Output name or desc:... description prefix | str | required |
| 'disabled | Removes the monitor from the layout | bool | false |
| 'mode | Resolution and refresh rate (e.g. "1920x1080@144"). See the note for predefined modes. Options: mode/"preferred"/"highres"/"highrr"/"maxwidth" | str | "preferred" |
| 'scale | Scale factor (e.g., 1.5). "auto" = use monitor’s PPI to decide the scale. Options: scale/"auto" | float or str | "auto" |
| 'transform | Rotation/flip transform (0–7) | int | 0 |
| 'position | Position in the virtual layout (e.g., "1920x0"). See the note for predefined positions | str | "auto" |
| 'mirror | Output name to mirror | str | empty |
| 'bitdepth | Bit depth. Options: 8/10 | int | 8 |
| 'cm | Color management preset | str | "srgb" |
| 'sdr_eotf | SDR transfer function Options: "default"/"gamma22"/"srgb" | str | "default" |
| 'vrr | VRR modes | int | 0 |
| 'icc | Absolute path to an ICC profile | str | empty |
| 'reserved_area | Reserved area: int for all sides or table | css_gaps | 0 |
| 'supports_wide_color | Force wide color gamut (-1 = off, 0 = auto, 1 = on) | int | 0 |
| 'supports_hdr | Force HDR support. -1 = off, 0 = auto, 1 = on. Options: [-1 - 1] | int | 0 |
| 'sdrbrightness | SDR brightness in HDR mode | float | 1.0 |
| 'sdrsaturation | SDR saturation in HDR mode | float | 1.0 |
| 'sdr_min_luminance | SDR minimum luminance for SDR→HDR mapping | float | 0.2 |
| 'sdr_max_luminance | SDR maximum luminance | int | 80 |
| 'min_luminance | Monitor minimum luminance | float | -1 |
| 'max_luminance | Monitor maximum possible luminance | int | -1 |
| 'max_avg_luminance | Monitor maximum average luminance | int | -1 |

Leaving the `output` empty will define a fallback rule to use when no other rules match.

> [!NOTE]
Monitor rules are created with `hl-monitor-rule-add!` — it takes the output name and one keyword per field, and the rule applies immediately:

```scheme
(hl-monitor-rule-add! "DP-1" #:mode "preferred" #:scale "1.6" #:position "0x0")
(hl-monitor-rule-add! "DP-1" #:bitdepth 10 #:cm "wide")
(hl-monitor-rule-add! "DP-1" #:reserved '(top 60))
(hl-monitor-rule-add! "HDMI-A-1" #:disabled #t)
```

String fields: `mode`, `position`, `scale`, `mirror`, `cm`, `icc`, `sdr_eotf`. Numeric fields: `transform` (0-7), `bitdepth` (8/10), `vrr` (-1..3), `supports_wide_color`, `supports_hdr`, `sdrbrightness`, `sdrsaturation`, `sdr_min_luminance`, `sdr_max_luminance`, `min_luminance`, `max_luminance`, `max_avg_luminance`. `reserved` takes a per-side plist (`'(top 60)`); `disabled` a boolean.

Each `hl-monitor-rule-add!` call rewrites that output's rule (the previous rule — including fields you don't mention — is the starting point), commits it, and refreshes the monitor states, exactly like a runtime monitor rule on the Lua side. The individual field semantics are documented in the sections of this page and its sub-pages.

For example, a fallback rule with `mode = "preferred"`, `position = "auto"` and `scale = 1` will make any monitor that was not specified with an explicit rule be automatically placed on the right of the other(s), with its preferred resolution.

## Handle getters

Every attribute of a monitor is read through an individual getter taking the
monitor handle (`m`); a stale or dead handle returns `#f` from all of them.
Selection: `(hl-monitor-from SELECTOR)`, `(hl-monitor-at X Y)`,
`(hl-monitor-at-cursor)`. Everywhere a monitor is taken — here and in the
dispatchers — the argument is a handle, a monitor id, or a selector string
(`"DP-1"`, `"desc:DELL"`, `"current"`, `"l"`/`"r"`/`"u"`/`"d"`, `"+1"`/`"-1"`);
see **Dispatchers → Monitor selectors** for the full grammar.

| Getter | Returns |
|---|---|
| `(hl-monitor-name m)` | string — the monitor's name (`"DP-1"`) |
| `(hl-monitor-description m)` | string — short description |
| `(hl-monitor-number m)` | int — the monitor's id |
| `(hl-monitor-serial m)` | string — EDID serial |
| `(hl-monitor-x m)` / `(hl-monitor-y m)` | int — position |
| `(hl-monitor-width m)` / `(hl-monitor-height m)` | int — pixel size |
| `(hl-monitor-scale m)` | float |
| `(hl-monitor-transform m)` | int (0–7) |
| `(hl-monitor-refresh-rate m)` | float — Hz |
| `(hl-monitor-mode m)` | string — the current mode string |
| `(hl-monitor-enabled? m)` / `(hl-monitor-focused? m)` | bool |
| `(hl-monitor-power? m)` / `(hl-monitor-power-set! m [#:on? BOOL])` | bool — DPMS state; optional boolean sets it (absent = toggle) |
| `(hl-monitor-vrr? m)` | bool — is VRR currently active |
| `(hl-monitor-10bit? m)` | bool |
| `(hl-monitor-alive? m)` | bool |
| `(hl-monitor-reserved m)` | plist `(top n left n right n bottom n)` |
| `(hl-monitor-mirror-of m)` | monitor handle this one mirrors, or `#f` |
| `(hl-monitor-mirrors m)` | list of monitor handles mirroring this one |
| `(hl-monitor-available-modes m)` | list of plists `(width w height h refresh-rate r preferred b)` |
| `(hl-monitor-hardware-details m)` | plist `(backend "…" hdr b chroma b bt2020 b vrr-capable b)` |
| `(hl-monitor-physical-size m)` | pair `(w . h)` in mm |
| `(hl-monitor-active-workspace m)` | workspace handle |
| `(hl-monitor-active-special-workspace m)` | workspace handle, or `#f` when none is open |

Actions: `(hl-monitor-focus! m)`, `(hl-monitor-swap! m1 m2)`,
`(hl-monitor-workspace-special-set! m ws-or-#f)`, `(hl-monitor-rule-add! m fields)`.

Here `m` is a monitor **handle**, its **id number**, or a monitor **selector
string** (`"DP-1"`, `"desc:DELL"`, `"current"`, `"l"`/`"r"`/`"u"`/`"d"`,
`"+1"`/`"-1"` — see **Dispatchers → Monitor selectors**). `(hl-monitor-from
SELECTOR)` turns a selector into a handle; that is also how you pick a monitor
from a name in a config.

## General

To list all available monitors (active and inactive), use:

To list all available monitors (active and inactive), use:

```
hyprctl monitors all
```

**Example output**

```
Monitor DP-3 (ID 0):
    2560x1440@165.00000 at 0x0
    description: AOC Q27G2G3R3B RTEN1HA009998
    make: AOC
    model: Q27G2G3R3B
    physical size (mm): 600x340
    serial: RTEN1HA009998
    active workspace: 5 (5)
    special workspace: 0 ()
    reserved: 0 34 0 0
    scale: 1
    transform: 0
    focused: yes
    dpmsStatus: 1
    vrr: false
    solitary: 0
    solitaryBlockedBy: windowed mode,missing candidate
    activelyTearing: false
    tearingBlockedBy: next frame is not torn,user settings,missing candidate
    directScanoutTo: 0
    directScanoutBlockedBy: windowed mode,missing candidate
    disabled: false
    currentFormat: XRGB2101010
    mirrorOf: none
    availableModes: 2560x1440@59.95Hz 2560x1440@165.00Hz 2560x1440@143.91Hz 2560x1440@120.00Hz 1920x1080@120.00Hz 1920x1080@119.88Hz 1920x1080@60.00Hz 1920x1080@60.00Hz 1920x1080@59.94Hz 1920x1080@50.00Hz 1280x1440@59.91Hz 1280x1024@75.03Hz 1280x1024@60.02Hz 1280x720@60.00Hz 1280x720@59.94Hz 1280x720@50.00Hz 1024x768@119.93Hz 1024x768@99.99Hz 1024x768@75.03Hz 1024x768@70.07Hz 1024x768@60.00Hz 832x624@74.55Hz 800x600@119.93Hz 800x600@99.86Hz 800x600@75.00Hz 800x600@72.19Hz 800x600@60.32Hz 800x600@56.25Hz 720x576@50.00Hz 720x576@50.00Hz 720x480@60.00Hz 720x480@60.00Hz 720x480@59.94Hz 720x480@59.94Hz 640x480@119.80Hz 640x480@99.83Hz 640x480@75.00Hz 640x480@72.81Hz 640x480@66.67Hz 640x480@60.00Hz 640x480@59.94Hz 640x480@59.94Hz 720x400@70.08Hz
    colorManagementPreset: srgb
    sdrBrightness: 1
    sdrSaturation: 1
    sdrMinLuminance: 0.2
    sdrMaxLuminance: 80
    hardwareCursorsInUse: true
```

### Disabling a monitor

> [!WARNING]
> Disabling a monitor will remove it from the monitor layout, moving all windows and workspaces to any remaining ones. If you want to disable your monitor the way a screensaver does (just turning off the monitor), use the `dpms` dispatcher.

To disable a monitor, set `disabled = true` in the monitor's rule.

## Custom reserved area

A reserved area is an area that remains unoccupied by tiled windows. If your workflow requires a custom reserved area, you can add it with the `reserved_area` field. It accepts either a single integer (all sides) or a table with individual sides (`top`, `bottom`, `left`, `right`).

This stacks on top of the calculated reserved area (e.g., bars), but you may only use one of these rules per monitor in the config.

## Default workspace

See [[workspace-rules]].

### Binding workspaces to a monitor

See [[workspace-rules]].

---

*Upstream page: [Configuring — monitors](https://wiki.hypr.land/configuring/core/monitors/)*
