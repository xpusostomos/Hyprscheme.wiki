# Layer rules

## Syntax

> [!NOTE]
Layer rules are defined with `hl-layer-rule` — matching by `namespace`, with the effects from the table below:

```scheme
(hl-layer-rule-add! "barblur" '((match . ((namespace . "waybar")))
                           (blur . #t)))
```

Like window rules, named layer rules return handles for runtime toggling.

## Layer Rules

Some things in Wayland are not windows, but layers — app launchers, status bars, wallpapers, etc. These have separate rules using `hl.layer_rule()`. The syntax is the same as `hl.window_rule()`.

### Props

| Prop | Description | Type |
|---|---|---|
| namespace | Namespace of the layer. Check hyprctl layers | [RegEx] |

### Effects

| Effect | Description | Type | Limits |
|---|---|---|---|
| above_lock | If non-zero, renders the layer above the lock screen. 2 = interactive on lock screen | int |  |
| animation | Sets a specific animation style for this layer | str |  |
| blur | Enables blur for the layer | bool |  |
| blur_popups | Enables blur for popups | bool |  |
| dim_around | Dims everything behind the layer | bool |  |
| ignore_alpha | Makes blur ignore pixels with an opacity equal or lower to this | float | [0.0 - 1.0] |
| no_anim | Disables animations | bool |  |
| no_screen_share | Hides the layer from screen sharing | bool |  |
| order | Sets the space-reservation order relative to other layers. A higher order layer takes priority when trying to reserve space over other lower order layers. Can be negative | int |  |
| xray | Sets the blur xray mode for the layer | bool |  |

Layer rules also return a rule handle — toggle them with `hl-rule-set-enabled` / `hl-rule-enabled?` (see [[rules]]).

---

*Upstream page: [Configuring — layer-rules](https://wiki.hypr.land/configuring/core/rules/layer-rules/)*
