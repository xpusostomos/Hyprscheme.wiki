# Custom layouts

You can create custom layouts in the Scheme config (`~/.config/hypr/hyprland.scm`) directly. For this, define your layout with `hl-layout-add!`, then use it as `scheme:NAME`.

A simple example layout — columns that share the work area evenly:

```scheme
(hl-layout-add! "columns"
  'recalculate
  (lambda (area placements)
    (let ((n (length placements))
          (x (hl-box-x area)) (y (hl-box-y area))
          (w (hl-box-w area)) (h (hl-box-h area)))
      (let loop ((i 0) (cx x) (rest placements) (boxes '()))
        (if (null? rest)
            (reverse boxes)
            (let* ((cw  (quotient (- (+ x w) cx) (- n i)))
                   (win (car (car rest))))
              (loop (+ i 1) (+ cx cw) (cdr rest)
                    (cons (cons win (hl-box cx y cw h)) boxes))))))))
```

This can then be used as `scheme:columns`.

Hyprland ships some example layouts — those are written for the Lua layout model. For Scheme, see `examples/hyprland.scm` in the Hyprscheme repository (a master layout with resize callbacks) and the stateful example below.

Unlike the Lua model, a Scheme layout does not receive a `ctx` object with convenience functions like `grid_cell`, `column`, `row` and `split`, and there are no targets with `:place()`. The `recalculate` function computes plain geometry itself — with ordinary arithmetic — and returns boxes. What it is handed and what it returns are the same shape, keyed by window, so nothing is positional and no index has to be tracked.

## The work area and boxes

A **box** is a rectangle: a left edge, a top edge, a width and a height. It is an `hl-box` record — make one with `(hl-box x y w h)` and read it with `hl-box-x`, `hl-box-y`, `hl-box-w` and `hl-box-h`. A box is a **whole-pixel** rectangle: the compositor rounds anything you return, and hands you exact integers, so `(quotient (hl-box-w area) 2)` divides the work area exactly.

> [!IMPORTANT]
> Coordinates are **global**, as everywhere in the API: the whole desktop is one coordinate space with the monitors laid out side by side in it. A second monitor's `x` is not `0`. Do not assume the work area starts at the origin.

The box a layout returns is the **cell**: the compositor then insets the window inside it by the border and `gaps_in`, exactly as it does for the built-in layouts. So a layout computes cells and the gaps look after themselves.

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

- **`'recalculate`** — `(lambda (area placements) ...)`; called whenever the layout has to be recomputed.
  - `area` is an `hl-box`: the work area, in global coordinates.
  - `placements` is a list of `(window . box)` pairs — one per window to place. The `car` is the window handle and the box is where that window **is now**. Handles may be queried (class, title, …) mid-recalculate, and may be discovered to be in a group with `hl-window-group`.

  Return the same shape — `((window . box) ...)` — naming the windows to move and where to put them. A window you leave out keeps its current geometry, so returning `'()` changes nothing and returning only some of them is fine. The windows you return are matched **by window**, not by position, so the order you return them in does not matter.

  A window that is not in this layout is refused rather than placed: the result is discarded and the error logged, so a stale or mistaken handle cannot mis-place anything.
- **`'resize`** — `(lambda (area placements dx dy corner) ...)`: the same, with the mouse delta and the corner being dragged appended. It returns boxes like `'recalculate`, or `#f` meaning "state adjusted — re-run recalculate". When absent, resizes re-run `recalculate`.
- **`'window-open` / `'window-close`** — `(lambda (w) ...)`: called with the window handle when a window is opened or closed.
- **`'layout-msg`** — `(lambda (msg) ...)`: called when a layout message is sent to the layout. Return `#f` to reject the message, a string for an error message, or anything else to accept it — accepting re-runs `'recalculate`.

## State

Layouts usually need state: a remembered split ratio, per-workspace orientations, column widths. Keep it in a closure or a vector around the callbacks. For example, a master-stack layout whose split ratio is adjusted with the messages `wider` and `narrower`:

```scheme
(let ((mfact (vector 0.55)))     ; mutable layout state, created ONCE
  (hl-layout-add! "master-stack"
    'recalculate
    (lambda (area placements)
      (let ((x (hl-box-x area)) (y (hl-box-y area))
            (w (hl-box-w area)) (h (hl-box-h area)))
        (cond
          ((null? placements) '())
          ((null? (cdr placements)) (list (cons (car (car placements)) area)))
          (else
            (let* ((mw (inexact->exact (floor (* w (vector-ref mfact 0)))))
                   (slaves (- (length placements) 1)))
              (cons (cons (car (car placements)) (hl-box x y mw h))
                (let loop ((i 0) (ry 0) (rs (cdr placements)) (boxes '()))
                  (if (null? rs)
                      (reverse boxes)
                      (let ((rh (quotient (- h ry) (- slaves i))))
                        (loop (+ i 1) (+ ry rh) (cdr rs)
                              (cons (cons (car (car rs))
                                          (hl-box (+ x mw) (+ y ry) (- w mw) rh))
                                    boxes)))))))))))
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

The `layout-msg` callback receives the messages sent to your layout with `(hl-layout-msg! MSG)`.

> [!NOTE]
> Sending one from Scheme:

```scheme
(hl-bind-add! (hl-make-bind (hl-kbd "s-W") (lambda () (hl-layout-msg! "wider"))))
```

---

*Upstream page: [Configuring — custom-layouts](https://wiki.hypr.land/configuring/layouts/custom-layouts/)*
