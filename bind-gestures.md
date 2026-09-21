# Gestures

## General

Hyprland supports 1:1 gestures for the trackpad for some operations.

Gestures are defined with `hl-gesture-add!` — it takes an **arbitrary plist** of fields, mirroring upstream's `hl.gesture({...})` table (the keys `'fingers`, `'direction`, `'action`, `'mods`, `'scale`, `'disable-inhibit`). `'fingers` and `'direction` are required; the action is either a **procedure** (fires zero-argument when the gesture ends) or a set of three procedures for a **live** gesture that reacts to the gesture stream (see Live gestures below):

```scheme
;; 4-finger left swipe: fires when the gesture ends
(hl-gesture-add! 'fingers 4 'direction "left"
  'action (lambda ()
    (hl-layout-msg "cyclenext")))

;; restrict to a modifier with 'mods, or scale the motion with 'scale
(hl-gesture-add! 'fingers 3 'direction "swipe"
  'action (lambda () (hl-exec "notify-send '3-finger swipe'"))
  'mods "SUPER")
```

Unknown fields, missing `'fingers`/`'direction`, and a missing action are all rejected with an error.

## Directions

The following directions are supported:

| direction | Description |
|---|---|
| swipe | any swipe |
| horizontal | horizontal swipe |
| vertical | vertical swipe |
| left, right, up, down | swipe directions |
| pinch | any pinch |
| pinchin, pinchout | directional pinch |

## Actions

| action | Description | Additional arguments |
|---|---|---|
| procedure | Fires when the gesture ends (zero-argument, or the live form below) | none |
| workspace | Workspace swipe gesture, for switching workspaces. | none |
| move | Moves the active window. | none |
| resize | Resizes the active window. | none |
| special | Toggles a special workspace. | workspace_name, self-explanatory |
| close | Closes the active window. | none |
| fullscreen | Fullscreens the active window. | mode can be "maximize" to do maximize instead of fullscreen |
| float | Floats the active window. | mode can be "float" or "tile" to force a direction of floating |
| cursor_zoom | Zooms into the cursor. | zoom_level for a zoom factor, mode of "mult" to use a multiplier or "live" to update continuously during the pinch |
| scroll_move | Scrolls the tape, if the current layout is scrolling | none |

> [!NOTE]
> **Built-in action strings are not yet available in Scheme** — `'action` currently only accepts a procedure (or the live callback set below). The string forms (`"workspace"`, `"close"`, `"special"`, `"cursor_zoom"`, …) and the `unset` action are tracked in the project TODO.

#### cursor_zoom

`cursor_zoom` toggles by default. `mult` multiplies the current zoom value. `live` adjusts the zoom continuously to the pinch scale and keeps the zoom anchored to the cursor position at the start of the gesture. The numeric argument is currently unused in `live` mode, so `1` is a good placeholder.

## Scheme functions

The action can be a named or an inline procedure — upstream's "Lua function" form:

```scheme
;; inline procedure: notify on a 3-finger up swipe
(hl-gesture-add! 'fingers 3 'direction "up"
  'action (lambda ()
    (hl-notify! "I just swiped on my trackpad!" 5000 'icon "ok")))

;; named procedure: open a terminal with a 4-finger swipe up
(define open-terminal (lambda () (hl-exec "kitty")))
(hl-gesture-add! 'fingers 4 'direction "up" 'action open-terminal)
```

## Live gestures

For **live** gestures — ones that react to the gesture state — pass the callbacks as `'start`, `'update` and `'finish` (upstream's `action = { start =, update =, finish = }` shape). Each callback is **applied the event's fields as spread arguments**: a flat plist (`phase value direction value …`) that `hl-plist-get` reads directly:

```scheme
;; output all events as notifications, for testing
(hl-gesture-add! 'fingers 3 'direction "horizontal"
  'start  (lambda args
    (hl-notify! (format "start: type=~a time-ms=~a fingers=~a delta=~a"
        (hl-plist-get args 'type "")
        (hl-plist-get args 'time-ms 0)
        (hl-plist-get args 'fingers 0)
        (hl-plist-get args 'delta '(0 . 0))) 1000))
  'update (lambda args
    (hl-notify! (format "update: delta=~a scale=~a rotation=~a"
        (hl-plist-get args 'delta '(0 . 0))
        (hl-plist-get args 'scale 1)
        (hl-plist-get args 'rotation 0)) 1000))
  'finish (lambda args
    (hl-notify! (format "finish: cancelled=~a" (hl-plist-get args 'cancelled #f)) 1000)))
```

The `'start` and `'update` callbacks are applied the following fields:

| Field | Type | Description |
|---|---|---|
| 'phase | string | `"start"` or `"update"` |
| 'direction | string | the registered direction |
| 'type | string | Either swipe or pinch |
| 'time-ms | integer | The timestamp at which the event occurred, measured from when the system was booted |
| 'fingers | integer | Number of fingers (2–9) |
| 'delta | pair | `(dx . dy)` — horizontal/vertical motion relative to the last update. Right/down is positive |
| 'scale | float | The change in size of the finger arrangement, relative to the start of the gesture. Spread is positive, pinch is negative. Present only if the gesture type is pinch |
| 'rotation | float | The change in angle of the finger arrangement, relative to the last update. Clockwise is positive, counterclockwise is negative. Present only if the gesture type is pinch |

The `'finish` callback is applied:

| Field | Type | Description |
|---|---|---|
| 'phase | string | `"end"` |
| 'direction | string | the registered direction |
| 'type | string | Either swipe or pinch |
| 'time-ms | integer | The timestamp at which the event occurred, measured from when the system was booted |
| 'cancelled | boolean | True if the gesture was ended abnormally by the backend. False otherwise |

Since the field count varies by gesture type (pinch updates carry two extra fields), **take-all lambdas — `(lambda args …)` — are the reliable form**; positional destructuring is fragile.

## Fields

| Field | Type | Description |
|---|---|---|
| 'fingers | integer | Number of fingers (2–9) |
| 'direction | string | Gesture direction (see above) |
| 'action | procedure | Action to perform (see above) |
| 'mods | string | Optional modifier mask, e.g. `"SUPER"` or `"ALT SHIFT"` |
| 'scale | float | Optional gesture delta multiplier |
| 'disable-inhibit | boolean | If true, allows the gesture to bypass shortcut inhibitors |

## Examples

Run a procedure, open a terminal with a 4-finger swipe up:

```scheme
(hl-gesture-add! 'fingers 4 'direction "up"
  'action (lambda () (hl-exec "kitty")))
```

Toggle the group layout with a 4-finger left swipe:

```scheme
(hl-gesture-add! 'fingers 4 'direction "left"
  'action (lambda () (hl-layout-msg "cyclenext")))
```

The upstream examples using built-in action strings translate 1:1 — these need the built-in gestures wired first (see the Actions note above):

```scheme
;; workspace swipe, for switching workspaces
(hl-gesture-add! 'fingers 3 'direction "horizontal" 'action "workspace")

;; close the active window
(hl-gesture-add! 'fingers 3 'direction "down" 'mods "ALT" 'action "close")

;; fullscreen the active window
(hl-gesture-add! 'fingers 3 'direction "up" 'mods "SUPER" 'scale 1.5 'action "fullscreen")

;; float the active window
(hl-gesture-add! 'fingers 3 'direction "left" 'scale 1.5 'action "float")
```

Zoom into the cursor with a pinch — three `cursor_zoom` modes (also pending the built-in actions):

```scheme
(hl-gesture-add! 'fingers 2 'direction "pinch" 'action "cursor_zoom"
  'zoom-level 2)

(hl-gesture-add! 'fingers 2 'direction "pinch" 'action "cursor_zoom"
  'zoom-level 1.2 'mode "mult")

(hl-gesture-add! 'fingers 2 'direction "pinch" 'action "cursor_zoom"
  'zoom-level 1 'mode "live")
```

Output all events as notifications, for testing:

```scheme
(hl-gesture-add! 'fingers 3 'direction "horizontal"
  'start (lambda args
    (hl-notify! (format "start: type=~a time-ms=~a fingers=~a delta=~a"
        (hl-plist-get args 'type "")
        (hl-plist-get args 'time-ms 0)
        (hl-plist-get args 'fingers 0)
        (hl-plist-get args 'delta '(0 . 0))) 1000))
  'update (lambda args
    (hl-notify! (format "update: delta=~a scale=~a rotation=~a"
        (hl-plist-get args 'delta '(0 . 0))
        (hl-plist-get args 'scale 1)
        (hl-plist-get args 'rotation 0)) 1000))
  'finish (lambda args
    (hl-notify! (format "finish: cancelled=~a" (hl-plist-get args 'cancelled #f)) 1000)))
```

---

*Upstream page: [Configuring — bind-gestures](https://wiki.hypr.land/configuring/core/binds/gestures/)* — the upstream examples using built-in action strings (`workspace`, `close`, `fullscreen`, `float`, `cursor_zoom`, `special`) translate 1:1 once action strings land.
