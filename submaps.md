# Submaps

## Submaps

Keybind submaps allow you to activate a separate set of keybinds.

In Scheme a submap is **a name stamped on the binds that live in it** — there is no submap object and no wrapper form. `hl-bind-add!` takes `#:submap NAME` (the default map is `""`), and entering the name with `hl-submap-activate!` activates every bind carrying it. A bind with no modifiers is simply a one-element token list, e.g. `(hl-bind-add! (hl-make-bind (hl-kbd "f") THUNK))` → `("f")`.

For example, if you want to enter a “resize mode” that allows you to resize windows with the arrow keys, you can do it like this:

```scheme
;; Switch to a submap called `resize`.
(hl-bind-add! (hl-make-bind (hl-kbd "M-R") (lambda () (hl-submap-activate! "resize"))))

;; Binds carrying #:submap "resize" ARE the submap.
(hl-bind-add! (hl-make-bind (hl-kbd "left")
                            (lambda () (hl-window-size-set! #f -20 0 #:relative #t))
                            #:repeat #t)
              #:submap "resize")
(hl-bind-add! (hl-make-bind (hl-kbd "right")
                            (lambda () (hl-window-size-set! #f 20 0 #:relative #t))
                            #:repeat #t)
              #:submap "resize")
(hl-bind-add! (hl-make-bind (hl-kbd "up")
                            (lambda () (hl-window-size-set! #f 0 -20 #:relative #t))
                            #:repeat #t)
              #:submap "resize")
(hl-bind-add! (hl-make-bind (hl-kbd "down")
                            (lambda () (hl-window-size-set! #f 0 20 #:relative #t))
                            #:repeat #t)
              #:submap "resize")

;; Use ESCAPE to go back to the global submap.
(hl-bind-add! (hl-make-bind (hl-kbd "ESCAPE") (lambda () (hl-submap-exit!)))
              #:submap "resize")

;; Keybinds further down without #:submap are global again.
```

> [!NOTE]
> `hl-window-size-set!` takes the window (`#f` = the focused window), the new width and height, and `#:relative #t` to treat the numbers as deltas. Hold-to-repeat uses the `#:repeat #t` bind option on `hl-make-bind`.

> [!WARNING]
> Do not forget a keybind (`ESCAPE`, in this case) to reset the keymap while inside it!

If you get stuck inside a keymap, you can use `hyprctl scheme '(hl-submap-exit!)'` to go back. If you do not have a terminal open, open a new TTY and use the `--instance` flag to select which instance of Hyprland to operate on (if you only have one running this is 0). For example: `hyprctl scheme --instance 0 '(hl-submap-exit!)'`.

You can also set the same keybind to perform multiple actions, such as floating the active window and closing the submap, like so:

```scheme
(hl-bind-add! (hl-make-bind (hl-kbd "M-R") (lambda () (hl-submap-activate! "resize"))))

(hl-bind-add! (hl-make-bind (hl-kbd "F") (lambda ()
    (hl-window-float-set! (hl-active-window))
    (hl-submap-exit!)))
              #:submap "resize")
```

This works because the binds are executed in the order they appear, and assigning multiple actions per bind is possible.

You can set a keybind that will be active no matter the current submap with the submap universal bind flag:

```scheme
(hl-bind-add! (hl-make-bind (hl-kbd "s-M")
                            (lambda () (hl-notify! "this bind works in every submap" 1500))
                            #:submap-universal #t))
```

### Nesting

Submaps can be nested: a bind that carries a submap name is in that submap, and the submap it is entered *from* does not matter. Entering another name from a bind inside a submap is how you chain them.

> [!NOTE]
> A submap must contain at least one bind — entering a submap with no binds is refused.

```scheme
(hl-bind-add! (hl-make-bind (hl-kbd "s-M") (lambda () (hl-submap-activate! "main_submap"))))

;; ...
(hl-bind-add! (hl-make-bind (hl-kbd "1") (lambda () (hl-submap-activate! "nested_one")))
              #:submap "main_submap")

;; ...
(hl-bind-add! (hl-make-bind (hl-kbd "S-ESCAPE") (lambda () (hl-submap-exit!)))
              #:submap "nested_one")
(hl-bind-add! (hl-make-bind (hl-kbd "ESCAPE") (lambda () (hl-submap-activate! "main_submap")))
              #:submap "nested_one")

(hl-bind-add! (hl-make-bind (hl-kbd "2") (lambda () (hl-submap-activate! "nested_two")))
              #:submap "nested_one")

;; ...
(hl-bind-add! (hl-make-bind (hl-kbd "S-ESCAPE") (lambda () (hl-submap-exit!)))
              #:submap "nested_two")
(hl-bind-add! (hl-make-bind (hl-kbd "ESCAPE") (lambda () (hl-submap-activate! "main_submap")))
              #:submap "nested_two")

(hl-bind-add! (hl-make-bind (hl-kbd "ESCAPE") (lambda () (hl-submap-exit!)))
              #:submap "main_submap")
```

### Automatically close a submap on dispatch

A bind can leave its submap automatically after its action runs: `hl-bind-add!` takes `#:submap-reset NEXT`, the submap to switch to afterwards. `"reset"` returns to the default map; any other name switches to that submap (which must exist, like any other `hl-submap-activate!` target).

```scheme
;; Toggle the active window's group and return to the default map.
(hl-bind-add! (hl-make-bind (hl-kbd "g") (lambda () (hl-window-group-set! #f)))
              #:submap "group"
              #:submap-reset "reset")
```

The reset is skipped when the action switched submap itself, so a thunk that calls `hl-submap-activate!` decides for itself.

### Catch-All

You can also define a keybind via the special `catchall` keyword, which activates no matter which key is pressed. This can be used to prevent any keys from passing to your active application while in a submap or to exit it immediately when any unknown key is pressed:

```scheme
;; Inside a submap: exit it as soon as any unbound key is pressed.
(hl-bind-add! (hl-make-bind (hl-kbd "catchall") (lambda () (hl-submap-exit!)))
              #:submap "resize")
```

### Disabling keybinds with one master keybind

If you want to disable all keybinds with another keybind (making a keybind toggle of sorts), you can just use a submap with only a keybind to exit it.

```scheme
;; Replace "SUPER" "X" with the keybind of your choice.
(hl-bind-add! (hl-make-bind (hl-kbd "s-X") (lambda () (hl-submap-activate! "clean"))))

(hl-bind-add! (hl-make-bind (hl-kbd "s-X") (lambda () (hl-submap-exit!)))
              #:submap "clean")
```

---

*Upstream page: [Configuring — submaps](https://wiki.hypr.land/configuring/core/binds/submaps/)*
