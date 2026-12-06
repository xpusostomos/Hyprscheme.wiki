# Gestures

## General

Hyprland supports 1:1 gestures for the trackpad for some operations. The basic syntax looks like this:

`hl-gesture-add!` takes the fields `#:fingers` and `#:direction` (required), `#:action` (the gesture's behavior — see [Actions](#actions)), and the optional `#:mods`, `#:scale` and `#:disable-inhibit`. You can restrict gestures to modifiers with `#:mods` — a list of modifier tokens built by `hl-key`/`hl-kbd` — or scale the animation speed with `#:scale`:

```scheme
(hl-gesture-add! #:fingers 7 #:direction "horizontal" #:action (hl-make-workspace-swipe-gesture))
(hl-gesture-add! #:fingers 7 #:direction "down" #:mods (hl-key "ALT") #:action (hl-make-close-gesture))
(hl-gesture-add! #:fingers 7 #:direction "up" #:mods (hl-key "SUPER") #:scale 1.5 #:action (hl-make-fullscreen-gesture))
(hl-gesture-add! #:fingers 8 #:direction "left" #:scale 1.5 #:action (hl-make-float-gesture))
```

Unknown fields, missing `#:fingers`/`#:direction`, a missing or malformed `#:action`, and a degenerate `#:scale` (between -0.1 and 0.1; it must lie in [-10, -0.1] ∪ [0.1, 10]) are all rejected with an error.

### Fields

| Field | Type | Description |
|---|---|---|
| `#:fingers` | integer | Number of fingers (2-9) |
| `#:direction` | string | Gesture direction (see below) |
| `#:action` | hl-gesture-action | Action to perform (see below) |
| `#:mods` | list of modifier tokens | e.g. `(hl-key "SUPER")` or the literal list `'("SUPER" "SHIFT")` — a mask, so order and duplicates do not matter |
| `#:scale` | float | Optional gesture delta multiplier |
| `#:disable-inhibit` | boolean | If true, allows the gesture to bypass shortcut inhibitors |

Some actions have their own additional arguments, which are described in the Actions table.

### Directions

The following directions are supported:

| direction             | Description       |
| --------------------- | ----------------- |
| "swipe"                | any swipe         |
| "horizontal"           | horizontal swipe  |
| "vertical"             | vertical swipe    |
| "left", "right", "up", "down" | swipe directions  |
| "pinch"                | any pinch         |
| "pinchin", "pinchout" | directional pinch |

### Actions

Actions come in two kinds: **built-in** actions, which are compositor behaviors Hyprland ships (each has a constructor below), and **custom** actions, which run Scheme callbacks at the gesture's lifecycle phases. From the caller's side they are indistinguishable — both are values built by an `hl-make-*-gesture` constructor and passed as `#:action`.

Unregistering a gesture: `hl-gesture-remove!` takes the handle returned by `hl-gesture-add!` and unregisters it immediately. It returns `#t`, or `#f` if nothing is registered under that spec (a second remove is inert). Removal matches on the registration spec — the handle — so the gesture does not need to be re-described.

| Action | Description | Additional arguments |
|---|---|---|
| `(hl-make-custom-gesture [#:start FN] [#:update FN] [#:finish FN])` <br> *from lua a function, or `{ start =, update =, finish = }`* | Runs Scheme callbacks at the gesture's lifecycle phases. See Custom actions below. | at least one of `#:start`, `#:update`, `#:finish` |
| `(hl-make-workspace-swipe-gesture)` <br> *from lua `"workspace"`* | Workspace swipe gesture, for switching workspaces. | none |
| `(hl-make-move-gesture)` <br> *from lua `"move"`* | Moves the active window. | none |
| `(hl-make-resize-gesture)` <br> *from lua `"resize"`* | Resizes the active window. | none |
| `(hl-make-special-workspace-gesture name)` <br> *from lua `"special"`* | Toggles a special workspace. | `name`, self-explanatory |
| `(hl-make-close-gesture)` <br> *from lua `"close"`* | Closes the active window. | none |
| `(hl-make-fullscreen-gesture [mode])` <br> *from lua `"fullscreen"`* | Fullscreens the active window. | `'mode` can be `'maximize` to do maximize instead of fullscreen |
| `(hl-make-float-gesture [mode])` <br> *from lua `"float"`* | Floats the active window. | `'mode` can be `'float` or `'tile` to force a direction of floating |
| `(hl-make-cursor-zoom-gesture zoom [#:mode MODE])` <br> *from lua `"cursor_zoom"`* | Zooms into the cursor. | `zoom` for a zoom factor; `#:mode 'mult` to use a multiplier, `#:mode 'live` to update continuously during the pinch |
| `(hl-make-scroll-move-gesture)` <br> *from lua `"scroll_move"`* | Scrolls the tape, if the current layout is scrolling | none |

#### cursor_zoom

Examples:

```scheme
(hl-gesture-add! #:fingers 9 #:direction "pinch" #:action (hl-make-cursor-zoom-gesture 2))
(hl-gesture-add! #:fingers 8 #:direction "pinchin" #:action (hl-make-cursor-zoom-gesture 1.2 #:mode 'mult))
(hl-gesture-add! #:fingers 7 #:direction "pinchout" #:action (hl-make-cursor-zoom-gesture 1 #:mode 'live))
```

`cursor_zoom` toggles by default.
`mult` multiplies the current zoom value.
`live` adjusts the zoom continuously to the pinch scale and keeps the zoom anchored to the cursor position at the start of the gesture.
The numeric argument is currently unused in `live` mode, so `1` is a good placeholder.

#### Custom actions

A custom action is a set of callbacks for the gesture's lifecycle phases — the fingers landing (`#:start`), moving (`#:update`), lifting (`#:finish`) — at least one of which is required.

An example with a lambda:

```scheme
(hl-gesture-add! #:fingers 7 #:direction "up"
  #:action (hl-make-custom-gesture
             #:finish (lambda _ (hl-notify! "I just swiped on my trackpad!" 5000 'icon "ok"))))
```

An example with a named function:

```scheme
(define swipe (lambda _ (hl-notify! "I just swiped on my trackpad!" 5000 'icon "ok")))

(hl-gesture-add! #:fingers 2 #:direction "up" #:action (hl-make-custom-gesture #:finish swipe))
```

The callbacks can be stateful: a trackpad gesture is a stream, not a click, so the phases typically accumulate state. The closures share a `let` naturally — inline, no separate constructor needed:

```scheme
(hl-gesture-add! #:fingers 6 #:direction "swipe"
  #:action (let ((total-x 0))
            (hl-make-custom-gesture
              #:start  (lambda _ (set! total-x 0))
              #:update (lambda (phase direction type time-ms fingers delta . rest)
                        (set! total-x (+ total-x (car delta))))
              #:finish (lambda (phase direction type time-ms . rest)
                        (when (> (abs total-x) 100)
                          (hl-notify! (if (> total-x 0) "flicked right" "flicked left") 2000))))))
```

Wrapping the constructor in a function gives one fresh state cell **per registration** — one construction site, one state. One recipe can back several gestures (each registration constructs a fresh instance — e.g. 2-finger and 3-finger swipes both opening a special workspace, see Examples):

```scheme
;; flick: accumulate the horizontal delta live; decide at finish
(define (make-flick-action)
  (let ((total-x 0))
    (hl-make-custom-gesture
      #:start  (lambda _ (set! total-x 0))
      #:update (lambda (phase direction type time-ms fingers delta . rest)
                (set! total-x (+ total-x (car delta))))
      #:finish (lambda (phase direction type time-ms . rest)
                (when (> (abs total-x) 100)
                  (hl-notify! (if (> total-x 0) "flicked right" "flicked left") 2000))))))
```

#### Live custom gestures

For live gestures — ones that react to the gesture state — pass `#:start`, `#:update` and `#:finish` callbacks (any subset, at least one). The `#:start` and `#:update` callbacks are passed the following fields (the plist is applied as spread arguments, so take-all lambdas — `(lambda args …)` or dotted lambdas — are the reliable form):

| Field | Type | Description |
|---|---|---|
| `'type` | string | Either `swipe` or `pinch` |
| `'time-ms` | integer | The timestamp at which the event occurred, measured from when the system was booted |
| `#:fingers` | integer | Number of fingers (2-9) |
| `'delta` | pair | `(x . y)` — horizontal and vertical motion relative to the last update. Right and down are positive |
| `#:scale` | float | The change in size of the finger arrangement, relative to the start of the gesture. Spread is positive, pinch is negative. `#f` if the gesture type is not `pinch` |
| `'rotation` | float | The change in angle of the finger arrangement, relative to the last update. Clockwise is positive, counterclockwise is negative. `#f` if the gesture type is not `pinch` |
| `'phase` | string | Which callback is firing: `"start"` or `"update"` |
| `#:direction` | string | The normalized direction name, e.g. `"SWIPE"` |

The `#:finish` callback is passed:

| Field | Type | Description |
|---|---|---|
| `'type` | string | Either `swipe` or `pinch` |
| `'time-ms` | integer | The timestamp at which the event occurred, measured from when the system was booted |
| `'cancelled` | boolean | True if the gesture was ended abnormally by the backend. False otherwise |
| `'phase` | string | Always `"end"` |
| `#:direction` | string | The normalized direction name |

Since the field count varies by gesture type (pinch updates carry two extra fields), take-all lambdas are the reliable form; positional destructuring is fragile.

For example:

```scheme
;; Output all events as notifications, for testing
(define (report phase args)
  (hl-notify!
    (format #f "~a: type=~a time-ms=~a fingers=~a delta=~a scale=~a rotation=~a cancelled=~a"
            phase
            (hl-plist-get args 'type "")
            (hl-plist-get args 'time-ms 0)
            (hl-plist-get args 'fingers 0)
            (hl-plist-get args 'delta '(0 . 0))
            (hl-plist-get args 'scale #f)
            (hl-plist-get args 'rotation #f)
            (hl-plist-get args 'cancelled #f))
    1000))
(hl-gesture-add! #:fingers 9 #:direction "horizontal"
  #:action (hl-make-custom-gesture
    #:start  (lambda args (report "start" args))
    #:update (lambda args (report "update" args))
    #:finish (lambda args (report "finish" args))))

;; Adjust volume with a vertical swipe (no #:finish — update does the work)
(define volume-change (lambda (change)
  (hl-exec! (string-append "wpctl set-volume @DEFAULT_AUDIO_SINK@ "
                          (number->string (abs change)) "%"
                          (if (< change 0) "-" "+")))))
(define (gesture-dy args) (cdr (hl-plist-get args 'delta '(0 . 0))))
(hl-gesture-add! #:fingers 4 #:direction "vertical" #:mods (hl-key "ALT")
  #:action (hl-make-custom-gesture
    #:start  (lambda args (volume-change (* -0.25 (gesture-dy args))))
    #:update (lambda args (volume-change (* -0.25 (gesture-dy args))))))
```

### Examples

Run a procedure, open a terminal with a swipe up:

```scheme
(hl-gesture-add! #:fingers 8 #:direction "up" #:action (hl-make-custom-gesture #:finish (lambda _ (hl-exec! "kitty"))))
```

Toggle a special workspace with a swipe down, only when holding SUPER, bypassing inhibitors:

```scheme
(hl-gesture-add! #:fingers 4 #:direction "down" #:mods (hl-key "SUPER") #:disable-inhibit #t
  #:action (hl-make-special-workspace-gesture "scratchpad"))
```

Zoom into the cursor with a pinch, using a multiplier instead of a fixed zoom level:

```scheme
(hl-gesture-add! #:fingers 2 #:direction "pinchin" #:action (hl-make-cursor-zoom-gesture 2.0 #:mode 'mult))
```

A recipe is a value: one recipe can back several gestures, each registration constructing a fresh instance:

```scheme
(define notes (hl-make-special-workspace-gesture "notes"))
(hl-gesture-add! #:fingers 2 #:direction "swipe" #:action notes)
(hl-gesture-add! #:fingers 3 #:direction "swipe" #:action notes)
```

---

*Upstream page: [Configuring — bind-gestures](https://wiki.hypr.land/configuring/core/binds/gestures/)*