# Device config

Per-device input configuration — write-only: fields are validated and stored against a device name, then applied to the live device.

```scheme
(hl-device-add! "my-touchpad" 'natural_scroll #t 'sensitivity 0.6)
```

`NAME` is the device name from `hyprctl devices` (spaces become dashes, as in the config file). The fields are a **plist** spread across the call — a quoted field name followed by its value, validated against the table below. A call to a device that isn't present is harmless; fields written to a matching device take effect immediately via an input-device refresh.

Unknown field names, wrong types (`'natural_scroll "yes"`), and out-of-range values (`'sensitivity 5`) are all rejected with an error naming the field. There is no per-field *unset* — re-adding a field with a new value replaces it, and clearing one entirely is not possible (matching the Lua API).

## Fields

| Field | Type | Bounds |
|---|---|---|
| `'sensitivity` | float | -1 – 1 |
| `'accel_profile` | string | |
| `'rotation` | int | 0 – 359 |
| `'kb_file`, `'kb_layout`, `'kb_variant`, `'kb_options`, `'kb_rules`, `'kb_model` | string | |
| `'repeat_rate` | int | 0 – 200 |
| `'repeat_delay` | int | 0 – 2000 |
| `'natural_scroll` | bool | |
| `'tap_button_map` | string | |
| `'numlock_by_default`, `'resolve_binds_by_sym`, `'disable_while_typing`, `'clickfinger_behavior`, `'middle_button_emulation` | bool | |
| `'tap_to_click`, `'tap_and_drag` | bool | |
| `'drag_lock` | int | 0 – 2 |
| `'left_handed` | bool | |
| `'scroll_method` | string | |
| `'scroll_button` | int | 0 – 300 |
| `'scroll_button_lock` | bool | |
| `'scroll_points` | string | |
| `'scroll_factor` | float | 0 – 100 |
| `'transform` | int | |
| `'output` | string | |
| `'enabled` | bool | |
| `'region_position`, `'region_size`, `'active_area_position`, `'active_area_size` | coordinate pair `(x y)` | |
| `'absolute_region_position`, `'relative_input`, `'flip_x`, `'flip_y` | bool | |
| `'drag_3fg` | int | 0 – 2 |
| `'keybinds` | bool | |
| `'share_states` | int | 0 – 2 |
| `'release_pressed_on_close` | bool | |
| `'tags` | string | |

## Example

```scheme
(hl-device-add! "my-touchpad"
  'natural_scroll #t
  'tap_to_click  #t
  'sensitivity   0.6
  'scroll_factor 0.5)

(hl-device-add! "my-keyboard" 'repeat_rate 40 'repeat_delay 300)
```

---

*Upstream page: [Configuring — devices](https://wiki.hypr.land/configuring/per-device/)*