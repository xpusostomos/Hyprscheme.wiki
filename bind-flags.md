# Flags

## Bind flags

`hl-make-bind` takes the bind's options as trailing `KEY VALUE` pairs; `hl-bind-add!` then registers the result:

```scheme
(hl-bind-add! (hl-make-bind (hl-kbd "s-q") THUNK #:release #t #:locked #t))
```

For example:

```scheme
(hl-bind-add! (hl-make-bind (hl-kbd "x") (lambda () (hl-exec! "amongus")) #:release #t #:locked #t))
```

Available options are:

| Option | Description |
|---|---|
| `#:locked #t` | Will also work when an input inhibitor (e.g. a lock screen) is active. |
| `#:release #t` | Will trigger on release of a key. |
| `#:click #t` | Will trigger on release of a key or button as long as the mouse cursor stays inside the drag threshold. |
| `#:drag #t` | Will trigger on release of a key or button as long as the mouse cursor moves outside the drag threshold. |
| `#:long-press #t` | Will trigger on long press of a key. |
| `#:repeat #t` | Will repeat when held. |
| `#:non-consuming #t` | Key/mouse events will be passed to the active window in addition to triggering the bind. |
| `#:mouse #t` | See the dedicated Mouse binds section ([[device-binds-mouse]]). |
| `#:transparent #t` | Cannot be shadowed by other binds. |
| `#:ignore-mods #t` | Will ignore modifiers. |
| `#:description "text"` | Will allow you to write a description for your bind. |
| `#:devices '("name")` | Allow binds to be set per device. See [[device-binds-per-device]]. |
| `#:device-inclusive #t` | Make a devices-scoped bind inclusive rather than exclusive. |

Additional flags — `#:submap-universal #t` (active in every submap), `#:dont-inhibit #t` (bypass app keybind-inhibit requests), `#:allow-input-capture #t` (still processed during client input capture) and `#:auto-consuming #t` (the bind consumes the key only when its thunk doesn't decline — `#f`, or a result plist with `'ok #f`; see the auto-consuming section in [[binds]]) — are available.

Device-scoped binds default to **inclusive** (the bind triggers only on the listed devices).

`click` and `drag` are mutually exclusive, and `mouse` is exclusive with `repeat`/`locked`/`release`. A bind that violates this raises an error.

**Examples**

These binds set the expected behavior for regular keyboard media volume keys, including when the screen is locked:

```scheme
(hl-bind-add! (hl-make-bind (hl-kbd "XF86AudioRaiseVolume")
  (lambda () (hl-exec! "wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%+"))
  #:repeat #t))
;; Example volume button that will activate even while an input inhibitor is active
(hl-bind-add! (hl-make-bind (hl-kbd "XF86AudioLowerVolume")
  (lambda () (hl-exec! "wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%-"))
  #:repeat #t #:locked #t))
(hl-bind-add! (hl-make-bind (hl-kbd "XF86AudioMute")
  (lambda () (hl-exec! "wpctl set-mute @DEFAULT_AUDIO_SINK@ toggle"))
  #:locked #t))

;; Requires playerctl
(hl-bind-add! (hl-make-bind (hl-kbd "XF86AudioPlay") (lambda () (hl-exec! "playerctl play-pause")) #:locked #t))
(hl-bind-add! (hl-make-bind (hl-kbd "XF86AudioPrev") (lambda () (hl-exec! "playerctl previous"))   #:locked #t))
(hl-bind-add! (hl-make-bind (hl-kbd "XF86AudioNext") (lambda () (hl-exec! "playerctl next"))       #:locked #t))

;; Skip player on long press and only skip 5s on normal press
(hl-bind-add! (hl-make-bind (hl-kbd "s-XF86AudioNext") (lambda () (hl-exec! "playerctl next"))          #:long-press #t))
(hl-bind-add! (hl-make-bind (hl-kbd "s-XF86AudioNext") (lambda () (hl-exec! "playerctl position +5"))))
```

### Description

You can describe your keybind with the `description` option. Your description always goes in the flags section.

```scheme
(hl-bind-add! (hl-make-bind (hl-kbd "s-Q") (lambda () (hl-exec! "kitty")) #:description "Open my favourite terminal"))
```

To access your binds' descriptions, use `hyprctl binds` — scheme binds appear with the description you set. For more information, have a look at [[using-hyprctl]].

---

*Upstream page: [Configuring — bind-flags](https://wiki.hypr.land/configuring/core/binds/flags/)*
