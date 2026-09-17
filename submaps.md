# Submaps

## Submaps

Keybind submaps allow you to activate a separate set of keybinds.

In Scheme, a submap is defined with `(hl-submap NAME THUNK ...)` — binds created inside THUNK are scoped to it — and entered with `(hl-enter-submap NAME)`. Binds with no modifiers use an empty mods string, e.g. `(hl-bind "" "f" ...)`.

For example, if you want to enter a “resize mode” that allows you to resize windows with the arrow keys, you can do it like this:

```scheme
;; Switch to a submap called `resize`.
(hl-bind "ALT" "R" (lambda () (hl-enter-submap "resize")))

;; Define a submap called "resize".
(hl-submap "resize" (lambda ()

    ;; Set repeating binds for resizing the active window.
    ;; (see the note below — the resize dispatcher does not exist in Scheme yet;
    ;; those binds would use the 'repeat #t bind option)

    ;; Use ESCAPE to go back to the global submap
    (hl-bind "" "ESCAPE" (lambda () (hl-exit-submap)))

))

;; Keybinds further down will be global again...
```

> [!NOTE]
> The resize binds use `(hl-window-resize W W H 'relative)`; hold-to-repeat uses the `'repeat #t` option:

```scheme
(hl-submap "resize" (lambda ()
    (hl-bind "" "left"  (lambda () (hl-window-resize #f -20 0 'relative)) 'repeat #t)
    (hl-bind "" "right" (lambda () (hl-window-resize #f 20 0 'relative)) 'repeat #t)
    (hl-bind "" "up"    (lambda () (hl-window-resize #f 0 -20 'relative)) 'repeat #t)
    (hl-bind "" "down"  (lambda () (hl-window-resize #f 0 20 'relative)) 'repeat #t)
    ;; Use ESCAPE to go back to the global submap
    (hl-bind "" "ESCAPE" (lambda () (hl-exit-submap)))))
```

> [!WARNING]
> Do not forget a keybind (`ESCAPE`, in this case) to reset the keymap while inside it!

If you get stuck inside a keymap, you can use `hyprctl scheme '(hl-exit-submap)'` to go back. If you do not have a terminal open, open a new TTY and use the `--instance` flag to select which instance of Hyprland to operate on (if you only have one running this is 0). For example: `hyprctl scheme --instance 0 '(hl-exit-submap)'`.

You can also set the same keybind to perform multiple actions, such as floating the active window and closing the submap, like so:

```scheme
(hl-bind "ALT" "R" (lambda () (hl-enter-submap "resize")))

(hl-submap "resize" (lambda ()
    (hl-bind "" "F" (lambda ()
        (hl-window-float (hl-active-window))
        (hl-exit-submap)))))
```

This works because the binds are executed in the order they appear, and assigning multiple actions per bind is possible.

You can set a keybind that will be active no matter the current submap with the submap universal bind flag.

> [!NOTE]
> **Not yet available in Scheme.** The submap-universal bind flag (upstream `submap_universal = true`) has no Scheme bind option yet, so a bind cannot be made active outside every submap (tracked in the project TODO).

### Nesting

Submaps can be nested, see the following example:

> [!NOTE]
> A submap must contain at least one bind — entering a submap with no binds is refused.

```scheme
(hl-bind "SUPER" "M" (lambda () (hl-enter-submap "main_submap")))

(hl-submap "main_submap" (lambda ()

    ;; ...

    ;; nested_one
    (hl-bind "" "1" (lambda () (hl-enter-submap "nested_one")))
    (hl-submap "nested_one" (lambda ()

        ;; ...

        (hl-bind "SHIFT" "ESCAPE" (lambda () (hl-exit-submap)))
        (hl-bind "" "ESCAPE" (lambda () (hl-enter-submap "main_submap")))

        ;; nested_two
        (hl-bind "" "2" (lambda () (hl-enter-submap "nested_two")))
        (hl-submap "nested_two" (lambda ()

            ;; ...

            (hl-bind "SHIFT" "ESCAPE" (lambda () (hl-exit-submap)))
            (hl-bind "" "ESCAPE" (lambda () (hl-enter-submap "main_submap")))))))
    ;; /nested_two, /nested_one

    (hl-bind "" "ESCAPE" (lambda () (hl-exit-submap)))))
;; /main_submap
```

### Automatically close a submap on dispatch

Submaps can be automatically closed or sent to another submap, by providing either a submap name or `"reset"` as the follow-up argument.

Chaining works with the optional third argument: `(hl-submap NAME THUNK NEXT)` — binds created inside the submap return to the submap named `NEXT` after their action runs (or to the default submap with `"reset"`):

```scheme
(hl-submap "group" (lambda ()
  (hl-bind "" "g" (lambda () (hl-group-toggle #f)) 'description "Toggle group"))
  "reset") ; binds here return to the default submap after dispatch
```

### Catch-All

You can also define a keybind via the special `catchall` keyword, which activates no matter which key is pressed. This can be used to prevent any keys from passing to your active application while in a submap or to exit it immediately when any unknown key is pressed:

```scheme
;; Inside a submap: exit it as soon as any unbound key is pressed.
(hl-bind "" "catchall" (lambda () (hl-exit-submap)))
```

### Disabling keybinds with one master keybind

If you want to disable all keybinds with another keybind (making a keybind toggle of sorts), you can just use a submap with only a keybind to exit it.

```scheme
;; Replace "SUPER" "X" with the keybind of your choice.
(hl-bind "SUPER" "X" (lambda () (hl-enter-submap "clean")))

(hl-submap "clean" (lambda ()
    (hl-bind "SUPER" "X" (lambda () (hl-exit-submap)))))
```
