# Custom layouts

You can create custom layouts in the Scheme config (`~/.config/hypr/hyprland.scm`) directly. For this, define your layout with `hl-layout-add!`, then use it as `scheme:NAME`.

A simple example layout:

```scheme
(hl-layout-add! "columns"
  'recalculate
  (lambda (count W H windows)
    (let loop ((i 0) (x 0) (boxes '()))
      (if (= i count)
          (reverse boxes)
          (let ((w (quotient (- W x) (- count i))))
            (loop (+ i 1) (+ x w) (cons (list x 0 w H) boxes)))))))
```

This can then be used as `scheme:columns`.

The upstream Hyprland repository contains some example layouts — those are written for the Lua layout model. For Scheme, see `examples/hyprland.scm` in the Hyprscheme repository (a master layout with resize callbacks) and the stateful example below.

Unlike the Lua model, a Scheme layout does not receive a `ctx` object with convenience functions like `grid_cell`, `column`, `row` and `split`, and there are no targets with `:place()`. The `recalculate` function computes plain geometry itself — with ordinary arithmetic — and returns a list of `(x y w h)` boxes, one per window, in the work area. There is also no target abstraction with a `.window` field: the window handles are passed to `recalculate` directly in `windows`, and may be queried (class, title, ...) mid-recalculate.

> [!NOTE]
> There is no `:place()`/`:set_box()` choice in the Scheme model: the boxes returned by `recalculate` are the geometry each window is placed in, within the work area.

## Callbacks

`hl-layout-add!` takes the layout name and, spread across the call, a **plist** of callbacks: each callback is a **quoted name followed by its lambda**. Every callback is named explicitly — there is no shorthand that guesses what a bare lambda is (passing a lone procedure is an error), so `'recalculate (lambda ...)` is always spelled out. It's an ordinary call, so no backquote and no commas:

```scheme
(hl-layout-add! "my-layout"
  'recalculate  recalculate-fn
  'resize       resize-fn
  'window-open  window-open-fn
  'window-close window-close-fn
  'layout-msg   layout-msg-fn)
```

Only `recalculate` is required; the other callbacks are optional — simply leave them out when you don't need them.

- **`recalculate`** — `(lambda (count W H windows) ...)`: called whenever the layout has to be recomputed. `count` is the number of windows to place, `W` and `H` the size of the work area, and `windows` the list of window handles, where `windows[i]` is the handle for box i. Return a list of `(x y w h)` boxes, one per window, in the work area. Handles may be queried (class, title, ...) mid-recalculate.
- **`resize`** — `(lambda (count W H windows dx dy corner) ...)`: returns boxes like `recalculate`, or `#f` meaning "state adjusted — re-run recalculate". When absent, resizes re-run `recalculate`.
- **`window-open` / `window-close`** — `(lambda (w) ...)`: called with the window handle when a window is opened or closed.
- **`layout-msg`** — `(lambda (msg) ...)`: called when a layout message is sent to the layout. Return `#f` to reject the message, a string for an error message, or anything else to accept it — accepting re-runs `recalculate`.

## State

Layouts usually need state: a remembered split ratio, per-workspace orientations, column widths. Keep it in a closure or a vector around the callbacks. For example, a master-stack layout whose split ratio is adjusted with the messages `wider` and `narrower`:

```scheme
(let ((mfact (vector 0.55)))     ; mutable layout state, created ONCE
  (hl-layout-add! "master-stack"
    'recalculate
    (lambda (count W H windows)
      (cond ((= count 0) '())
            ((= count 1) (list (list 0 0 W H)))
            (else
             (let* ((mw (exact (floor (* W (vector-ref mfact 0)))))
                    (slaves (- count 1)))
               (cons (list 0 0 mw H)
                     (let loop ((i 0) (y 0) (boxes '()))
                       (if (= i slaves)
                           (reverse boxes)
                           (let ((h (quotient (- H y) (- slaves i))))
                             (loop (+ i 1) (+ y h)
                                   (cons (list mw y (- W mw) h)
                                         boxes))))))))))
    'layout-msg
    (lambda (msg)
      (cond ((equal? msg "wider")
             (vector-set! mfact 0 (min 0.9 (+ (vector-ref mfact 0) 0.05)))
             #t)
            ((equal? msg "narrower")
             (vector-set! mfact 0 (max 0.1 (- (vector-ref mfact 0) 0.05)))
             #t)
            (else #f)))))
```

If state should survive config reloads, store it with `hl-state-set!` / `hl-state-ref` instead.

## Selection

A layout is selected by setting `general:layout` to `scheme:NAME` — for the example above, `scheme:columns`. Selection is read at config load, and workspace rules may override it per workspace.

> [!NOTE]
Select it from Scheme:

```scheme
(hl-config-add! "general:layout" "scheme:columns")
```

(the write propagates immediately — the workspaces switch to the layout on the spot).

## Layout messages

The `layout-msg` callback receives the messages sent to your layout with `(hl-layout-msg MSG)`.

> [!NOTE]
> Sending one from Scheme:

```scheme
(hl-bind (kbd "s-W") (lambda () (hl-layout-msg "wider")))
```

---

*Upstream page: [Configuring — custom-layouts](https://wiki.hypr.land/configuring/layouts/custom-layouts/)*
