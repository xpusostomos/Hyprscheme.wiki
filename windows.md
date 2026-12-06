# Windows

Windows are identified by **handles** returned from queries and events, not by selectors. Each call that hands out a window returns a NEW handle for the same window — compare with `(hl-window=? a b)`. A handle goes stale when its window closes; check with `(hl-window-alive? w)`.

For stable identity across handles, `(hl-window-address w)` returns the window's `0x…` address — two handles for the same window always carry the same address.

## Getters

| Getter | Returns |
|---|---|
| `(hl-window-title w)` / `(hl-window-class w)` | string — current title / class |
| `(hl-window-initial-title w)` / `(hl-window-initial-class w)` | string — the values the window opened with (what static rules match on) |
| `(hl-window-address w)` | string — stable `0x…` identity |
| `(hl-window-stable-id w)` | string — hex id of the window metadata |
| `(hl-window-pid w)` | int — owning process id |
| `(hl-window-workspace w)` | workspace handle |
| `(hl-window-monitor w)` | monitor handle |
| `(hl-window-size w)` | pair `(width . height)` |
| `(hl-window-position w)` | pair `(x . y)` — monitor-local position |
| `(hl-window-mapped? w)` | bool — the window is mapped |
| `(hl-window-visible? w)` | bool — mapped AND accepting input AND non-zero alpha |
| `(hl-window-accepts-input? w)` | bool |
| `(hl-window-hidden? w)` | bool |
| `(hl-window-floating? w)` | bool |
| `(hl-window-pinned? w)` | bool |
| `(hl-window-pin-fullscreened? w)` | bool — stays pinned even when fullscreened |
| `(hl-window-allowed-over-fullscreen? w)` | bool — renders above fullscreen windows |
| `(hl-window-tearing-hint? w)` | bool — window hints it wants tearing |
| `(hl-window-inhibiting-idle? w)` | bool — the window holds an idle inhibitor |
| `(hl-window-x11? w)` | bool — Xwayland window |
| `(hl-window-fullscreen w)` | symbol — `'none`, `'maximized` or `'fullscreen` |
| `(hl-window-fullscreen-client w)` | symbol — the mode the app has been told (usually the same) |
| `(hl-window-maximized? w)` | bool |
| `(hl-window-pseudo? w)` | bool — pseudotiled |
| `(hl-window-group? w)` | bool — in a group |
| `(hl-window-group-lock? w)` | bool — per-window group lock |
| `(hl-window-deny-from-group? w)` | bool |
| `(hl-window-focus-history-id w)` | int — 0 is the most recently focused window; `-1` when not in history |
| `(hl-window-content-type w)` | string — `"none"`, `"photo"`, `"video"` or `"game"` |
| `(hl-window-tags w)` | list of static tag strings (see [[window-rules]]) |
| `(hl-window-swallowing w)` | window handle this window is swallowing, or `#f` |
| `(hl-window-xdg-tag w)` / `(hl-window-xdg-description w)` | string, or `#f` when unset |
| `(hl-window-layout w)` | plist — see below |
| `(hl-window-prop w 'prop)` | the dynamic effect value on this window (cf. `hl-window-prop-set!`, [[window-rules]]) |
| `(hl-window-fullscreen-handler w)` | string — the fullscreen handler name |
| `(hl-window-alive? w)` | bool |
| `(hl-window=? a b)` | bool — same window? |

## Layout info

`(hl-window-layout w)` returns the window's tiled-layout placement:

- master-family layouts: `('name "master" 'is-master #f 'perc-master 0.55 'perc-size 1.0)`
- scrolling: `('name "scrolling" 'column (index 2 width 480.0 windows (…handles…)) 'index-in-column 1)`
- other layouts: `('name "dwindle")`
- floating (or no tiled target): `#f`

```scheme
;; is the focused window the master? (no layout for floating windows)
(let* ((w (hl-active-window))
    (l (and w (hl-window-layout w))))
  (and l (hl-plist-get l 'is-master #f)))
```

## Groups

Several windows can share one tiled slot as a **group** (tabbed together). Groups can be created per-window with the group actions below — and managed as objects (`hl-group` records):

| Function | Returns |
|---|---|---|
| `(hl-workspace-groups WS)` <br> *from lua `workspace:get_groups()`* | list of `hl-group` records on the workspace |
| `(hl-group-members g)` <br> *from lua `group.members`* | the group's windows, as window handles |
| `(hl-group-size g)` <br> *from lua `group.size`* | int — how many |
| `(hl-group-current g)` <br> *from lua `group.current`* | the focused member as a window handle, or `#f` |
| `(hl-group-current-index g)` <br> *from lua `group.current_index`* | int — its position, 1-based |
| `(hl-group-lock? g)` <br> *from lua `group.locked`* | bool |
| `(hl-group-denied? g)` <br> *from lua `group.denied`* | bool |
| `(hl-group-add! g window [index])` <br> *from lua `group:add(window, [index])`* | `#t`, or error (group denied / window cannot be grouped) |
| `(hl-group-remove! g window)` | *`group:remove(window)`* | `#t`, or error (window not a member) |
| `(hl-group-alive? g)` / `(hl-group=? a b)` | — | ours: still dissolved-alive? / same underlying group? |

Groups dissolve behind your backs, so handles are weak: a stale record (group dissolved, or from a dead generation) reads `#f` from every getter. There are **no callbacks** — group objects are passive state reads plus the two mutators; changes are only observable by reading again.

```scheme
;; watch for the next window, then fold it into the focused group
(define sub (hl-window-open-notification-add!
               (lambda (w) (hl-notification-remove! sub))))
```

## Layer surfaces

Layer surfaces are the non-window pieces of UI — bars, launchers, wallpapers, lock screens (see the layer-shell protocol). `(hl-layers)` returns **`hl-layer` records** for every mapped layer surface. Optional plist filters:

```scheme
(hl-layers)                                  ; every layer surface
(hl-layers #:monitor "DP-1")                  ; one monitor
(hl-layers #:namespace "waybar")              ; by namespace
(hl-layers #:monitor "DP-1" #:namespace "waybar")
```

| Function | *from lua* | Returns |
|---|---|---|
| `(hl-layer-address s)` | *`layer.address`* | string — stable `0x…` identity |
| `(hl-layer-pid s)` | *`layer.pid`* | int — owning process |
| `(hl-layer-monitor s)` | *`layer.monitor`* | monitor handle |
| `(hl-layer-namespace s)` | *`layer.namespace`* | string |
| `(hl-layer-level s)` | *`layer.layer`* | int — 0 background / 1 bottom / 2 top / 3 overlay |
| `(hl-layer-mapped? s)` | *`layer.mapped`* | bool |
| `(hl-layer-kb-interactivity s)` | *`layer.keyboard_interactivity`* | int — 0 none / 1 exclusive / 2 on-demand |
| `(hl-layer-above-fullscreen? s)` | *`layer.above_fullscreen`* | bool |
| `(hl-layer-position s)` | *`layer.x / layer.y`* | pair `(x . y)`, monitor-local |
| `(hl-layer-size s)` | *`layer.w / layer.h`* | pair `(width . height)` |
| `(hl-layer-alive? s)` / `(hl-layer=? a b)` | — | ours: still alive? / same surface? |

Handles are weak: a surface that maps out (or a stale record) reads `#f` from every getter. There are **no callbacks** — layer surfaces are passive state reads; the events `hl-layer-open/close-notification-add!` deliver only the namespace string, so to get full details from an event, query `(hl-layers #:namespace NS)` inside the handler.

```scheme
;; is a lock screen showing? (exclusive keyboard grab on an overlay layer)
(exists (lambda (s)
    (and (= 3 (hl-layer-level s)) (= 1 (hl-layer-kb-interactivity s))))
  (hl-layers))
```

## Actions

| Action | Effect |
|---|---|
| `(hl-window-focus! w)` / `(hl-window-close! w)` / `(hl-window-kill! w)` | focus / graceful close / SIGKILL |
| `(hl-window-signal! w sig)` | POSIX signal to the owner |
| `(hl-window-float-set! w [#:on? BOOL])` / `(hl-window-fullscreen-set! w [#:mode 'fullscreen] [#:action 'toggle])` / `(hl-window-pseudo-set! w [#:on? BOOL])` / `(hl-window-pinned-set! w [#:on? BOOL])` | state setters — no argument toggles, `#t`/`#f` force. Fullscreen `#:mode` is `'fullscreen` (default) or `'maximized`; `#:action` is `'toggle` (default), `'set` or `'unset` |
| `(hl-window-position-set! w x y [#:relative BOOL])` / `(hl-window-size-set! w w h [#:relative BOOL])` | move/resize; `#:relative #t` treats the numbers as deltas |
| `(hl-window-workspace-set! w ws)` / `(hl-window-monitor-set! w mon)` | move — `ws`/`mon` may be a handle or a selector string (**Dispatchers → selectors**) |
| `(hl-window-move! w [#:direction 'left])` / `(hl-window-swap! w [#:direction 'left])` | directional move/swap (`'left`, `'right`, `'up`, `'down`) |
| `(hl-window-swap-next! w)` / `(hl-window-swap-with! a b)` | group-internal swaps |
| `(hl-window-center! w)` / `(hl-window-cycle!)` / `(hl-window-zorder-set! w pos)` | center / cycle focus / z-order (`'top`, `'bottom`) |
| `(hl-window-tag-add! w "tag")` / `(hl-window-tags-clear! w)` | static tags |
| `(hl-window-prop-set! w 'prop "value")` | set a dynamic effect on a live window |
| `(hl-window-group-set! w [#:on? BOOL])` / `(hl-window-move-into-group! w [#:direction 'left])` / … | groups — see the Groups section above |
| `(hl-window-send-shortcut! [w] [#:keys CHORD])` / `(hl-window-send-key-state! [w] [#:keys CHORD] [#:state 'down])` / `(hl-window-pass-shortcut! [w])` | send keys / pass through — CHORD is one token list, e.g. `(hl-key "SUPER+F4")` |
| `(hl-window-swallow-toggle! w)` | toggle swallowing |

`direction` in the move/swap functions is a symbol (`'left`, `'right`, `'up`, `'down`); pass `#:relative #t` for relative coordinates and omit it for absolute.

---

*Mirrors the fields of the `hl.window` Lua object.*
