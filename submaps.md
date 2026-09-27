# Submaps

## Submaps

Keybind submaps allow you to activate a separate set of keybinds.

In Scheme, a submap is defined with `(hl-submap NAME THUNK ...)` — binds created inside THUNK are scoped to it — and entered with `(hl-submap-activate! NAME)`. A bind with no modifiers is simply a one-element token list, e.g. `(hl-bind-add! (hl-kbd "f") THUNK)` → `("f")`.

For example, if you want to enter a “resize mode” that allows you to resize windows with the arrow keys, you can do it like this:

```scheme
;; Switch to a submap called `resize`.
(hl-bind-add! (hl-kbd "M-R") (lambda () (hl-submap-activate! "resize")))

;; Define a submap called "resize".
(hl-submap "resize" (lambda ()

    ;; Set repeating binds for resizing the active window.
    ;; (see the note below — hl-window-size-set! with 'relative, and the
    ;; #:repeat #t bind option)

    ;; Use ESCAPE to go back to the global submap
    (hl-bind-add! (hl-kbd "ESCAPE") (lambda () (hl-submap-exit!)))

))

;; Keybinds further down will be global again...
```

> [!NOTE]
> The resize binds use `(hl-window-size-set! WINDOW WIDTH HEIGHT 'relative)` with `#f` for the active window; hold-to-repeat uses the `#:repeat #t` bind option:

```scheme
(hl-submap "resize" (lambda ()
    (hl-bind-add! (hl-kbd "left")  (lambda () (hl-window-size-set! #f -20 0 'relative)) #:repeat #t)
    (hl-bind-add! (hl-kbd "right") (lambda () (hl-window-size-set! #f 20 0 'relative)) #:repeat #t)
    (hl-bind-add! (hl-kbd "up")    (lambda () (hl-window-size-set! #f 0 -20 'relative)) #:repeat #t)
    (hl-bind-add! (hl-kbd "down")  (lambda () (hl-window-size-set! #f 0 20 'relative)) #:repeat #t)
    ;; Use ESCAPE to go back to the global submap
    (hl-bind-add! (hl-kbd "ESCAPE") (lambda () (hl-submap-exit!)))))
```

> [!WARNING]
> Do not forget a keybind (`ESCAPE`, in this case) to reset the keymap while inside it!

If you get stuck inside a keymap, you can use `hyprctl scheme '(hl-submap-exit!)'` to go back. If you do not have a terminal open, open a new TTY and use the `--instance` flag to select which instance of Hyprland to operate on (if you only have one running this is 0). For example: `hyprctl scheme --instance 0 '(hl-submap-exit!)'`.

You can also set the same keybind to perform multiple actions, such as floating the active window and closing the submap, like so:

```scheme
(hl-bind-add! (hl-kbd "M-R") (lambda () (hl-submap-activate! "resize")))

(hl-submap "resize" (lambda ()
    (hl-bind-add! (hl-kbd "F") (lambda ()
        (hl-window-float-set! (hl-active-window))
        (hl-submap-exit!)))))
```

This works because the binds are executed in the order they appear, and assigning multiple actions per bind is possible.

You can set a keybind that will be active no matter the current submap with the submap universal bind flag.

In Scheme:

```scheme
(hl-bind-add! (hl-kbd "s-M")
              (lambda () (hl-notify! "this bind works in every submap" 1500))
              #:submap-universal #t)
```

### Nesting

Submaps can be nested, see the following example:

> [!NOTE]
> A submap must contain at least one bind — entering a submap with no binds is refused.

```scheme
(hl-bind-add! (hl-kbd "s-M") (lambda () (hl-submap-activate! "main_submap")))

(hl-submap "main_submap" (lambda ()

    ;; ...

    ;; nested_one
    (hl-bind-add! (hl-kbd "1") (lambda () (hl-submap-activate! "nested_one")))
    (hl-submap "nested_one" (lambda ()

        ;; ...

        (hl-bind-add! (hl-kbd "S-ESCAPE") (lambda () (hl-submap-exit!)))
        (hl-bind-add! (hl-kbd "ESCAPE") (lambda () (hl-submap-activate! "main_submap")))

        ;; nested_two
        (hl-bind-add! (hl-kbd "2") (lambda () (hl-submap-activate! "nested_two")))
        (hl-submap "nested_two" (lambda ()

            ;; ...

            (hl-bind-add! (hl-kbd "S-ESCAPE") (lambda () (hl-submap-exit!)))
            (hl-bind-add! (hl-kbd "ESCAPE") (lambda () (hl-submap-activate! "main_submap")))))))
    ;; /nested_two, /nested_one

    (hl-bind-add! (hl-kbd "ESCAPE") (lambda () (hl-submap-exit!)))))
;; /main_submap
```

### Automatically close a submap on dispatch

Submaps can be automatically closed or sent to another submap, by providing either a submap name or `"reset"` as the follow-up argument.

Chaining works with the optional third argument: `(hl-submap NAME THUNK NEXT)` — binds created inside the submap return to the submap named `NEXT` after their action runs (or to the default submap with `"reset"`):

```scheme
(hl-submap "group" (lambda ()
    (hl-bind-add! (hl-kbd "g") (lambda () (hl-window-group-set! #:on? #f)) #:description "Toggle group"))
  "reset") ; binds here return to the default submap after dispatch
```

### Catch-All

You can also define a keybind via the special `catchall` keyword, which activates no matter which key is pressed. This can be used to prevent any keys from passing to your active application while in a submap or to exit it immediately when any unknown key is pressed:

```scheme
;; Inside a submap: exit it as soon as any unbound key is pressed.
(hl-bind-add! (hl-kbd "catchall") (lambda () (hl-submap-exit!)))
```

### Disabling keybinds with one master keybind

If you want to disable all keybinds with another keybind (making a keybind toggle of sorts), you can just use a submap with only a keybind to exit it.

```scheme
;; Replace "SUPER" "X" with the keybind of your choice.
(hl-bind-add! (hl-kbd "s-X") (lambda () (hl-submap-activate! "clean")))

(hl-submap "clean" (lambda ()
    (hl-bind-add! (hl-kbd "s-X") (lambda () (hl-submap-exit!)))))
```

---

*Upstream page: [Configuring — submaps](https://wiki.hypr.land/configuring/core/binds/submaps/)*
