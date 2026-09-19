# Mouse

> [!NOTE]
> Mouse binds, despite their name, behave like normal binds. You are free to use whatever keys/mods you please. When they are held, the mouse function will be activated, and you can then press the relevant mouse button.

## Mouse buttons

You can bind mouse buttons by prefixing a keycode with `mouse:`. Common mouse button key codes (check `wev` for other buttons) are:

- Left Mouse Button: 272
- Right Mouse Button: 273
- Middle Mouse Button: 274

```scheme
;; Bind SUPER + LMB to launch kitty terminal.
(hl-bind "SUPER" "mouse:272" (lambda () (hl-exec "kitty")))
```

## Movement

Some dispatchers rely on mouse movement and need to have `mouse` flag set to `true`

| Name | Description |
|---|---|
| window.drag() | moves the active window |
| window.resize() | resizes the active window |
| window.resize({ keep_aspect_ratio }) | resizes the active window, overriding the window’s keep_aspect_ratio prop temporarily |

> [!NOTE]
> Drag-to-move and drag-to-resize binds are available — `(hl-mouse-action! "drag")` and `(hl-mouse-action! "resize")` inside a mouse bind:

```scheme
;; SUPER + LMB: drag to move the window under the cursor
(hl-bind "SUPER" "mouse:272" (lambda () (hl-mouse-action! "drag")) 'mouse #t)
;; SUPER + RMB: drag to resize it
(hl-bind "SUPER" "mouse:273" (lambda () (hl-mouse-action! "resize")) 'mouse #t)
```

The `'mouse`, `'click` and `'drag` bind options also exist (`'click` and `'drag` are mutually exclusive).

`binds.drag_threshold` config option can be used to differentiate between clicks and drags with the same button:

> [!NOTE]
In Scheme:

```scheme
(hl-config "binds:drag_threshold" 10)
```

A click-only bind you can use today:

```scheme
;; ALT + LMB (click): Floats the active window by clicking.
(hl-bind "ALT" "mouse:272" (lambda () (hl-window-float (hl-active-window))) 'mouse #t 'click #t)
```

You can also bind mouse wheel events with `mouse_up` and `mouse_down` (or `mouse_left` and `mouse_right` if your mouse supports horizontal scrolling):

> [!NOTE]
> In Scheme:

```scheme
(hl-bind "SUPER" "mouse:276" (lambda () (hl-focus-workspace 3)))
```

Selectors work in binds too — e.g. scroll-wheel focus cycling with `(hl-window-from ...)` + `(hl-window-focus ...)`.

> [!NOTE]
> There is a cooldown between consecutive scroll events. You can control this with the `binds.scroll_event_delay` config value.

---

*Upstream page: [Configuring — device-binds-mouse](https://wiki.hypr.land/configuring/core/binds/devices/mouse/)*
