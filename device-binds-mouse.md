# Mouse

> [!NOTE]
> Mouse binds, despite their name, behave like normal binds. You are free to use whatever keys/mods you please. When they are held, the mouse function will be activated, and you can then press the relevant mouse button.

## Mouse buttons

You can bind mouse buttons by prefixing a keycode with `mouse:`. Common mouse button key codes (check `wev` for other buttons) are:

- Left Mouse Button: 272
- Right Mouse Button: 273
- Middle Mouse Button: 274

Bind examples below use the emacs-style `hl-kbd` helper (see [[binds]]); the Lua-style `(hl-key …)` helper works the same way.

```scheme
;; Bind SUPER + Left mouse button to launch kitty terminal using emacs key format
(hl-bind-add! (hl-make-bind (hl-kbd "s-<down-mouse-1>") (lambda () (hl-exec! "kitty"))))
;; This code is equivilent using the Hyprland native format
(hl-bind-add! (hl-make-bind (hl-key "SUPER + mouse:272") (lambda () (hl-exec! "kitty"))))
```

## Movement

Some actions rely on mouse movement and need the `#:mouse` bind flag set to `#t`.

| Function | Description |
|---|---|
| `(hl-mouse-action! "drag")` | Move the active window while the button is held. |
| `(hl-mouse-action! "resize")` | Resize the active window while the button is held. |

Drag-to-move and drag-to-resize binds:

```scheme
;; SUPER + LMB: drag to move the window under the cursor
(hl-bind-add! (hl-make-bind (hl-kbd "s-<down-mouse-1>") (lambda () (hl-mouse-action! "drag")) #:mouse #t))
;; SUPER + RMB: drag to resize it
(hl-bind-add! (hl-make-bind (hl-kbd "s-<down-mouse-3>") (lambda () (hl-mouse-action! "resize")) #:mouse #t))
```

The `#:mouse`, `#:click` and `#:drag` bind options also exist (`#:click` and `#:drag` are mutually exclusive).

`binds:drag_threshold` config option can be used to differentiate between clicks and drags with the same button:

```scheme
(hl-config-add! "binds:drag_threshold" 10)
```

A click-only bind you can use today:

```scheme
;; ALT + LMB (click): Floats the active window by clicking.
(hl-bind-add! (hl-make-bind (hl-kbd "A-<down-mouse-1>") (lambda () (hl-window-float-set! (hl-active-window))) #:mouse #t #:click #t))
```

You can also bind mouse wheel events with `mouse_up` and `mouse_down` (or `mouse_left` and `mouse_right` if your mouse supports horizontal scrolling). The wheel buttons have no emacs shorthand, so use `hl-key` or a literal token list:

```scheme
;; SUPER + wheel-up: focus workspace 3
(hl-bind-add! (hl-make-bind (hl-key "SUPER+mouse:276") (lambda () (hl-workspace-focus! 3))))
```

Selectors work in binds too — e.g. scroll-wheel focus cycling with `(hl-window-from ...)` + `(hl-window-focus! ...)`.

> [!NOTE]
> There is a cooldown between consecutive scroll events. You can control this with the `binds:scroll_event_delay` config value.

---

*Upstream page: [Configuring — device-binds-mouse](https://wiki.hypr.land/configuring/core/binds/devices/mouse/)*
