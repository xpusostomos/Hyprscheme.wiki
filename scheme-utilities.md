# Scheme utilities

## Scheme utilities

Hyprscheme gives you the full Guile standard library plus the `hl-` API to script your desktop with custom functionality and more.

**Example**

```scheme
;; bind to toggle floating, unless the window is htop,
;; then only float it
(hl-bind-add! (hl-make-bind (hl-kbd "s-X") (lambda ()
    (let ((w (hl-active-window)))
      (if (and w (equal? (hl-window-title w) "htop"))
        (if (not (hl-window-floating? w)) (hl-window-float-set! w))
        (hl-window-float-set! w))))))
```

### Convenience functions

The following query and action functions are available:

- `(hl-active-window)` — the focused window handle, or `#f`
- `(hl-windows)` — list of window handles
- `(hl-workspaces)` — list of workspace name strings
- `(hl-monitors)` — list of monitor name strings
- `(hl-active-title)` — focused window title, or `#f`
- `(hl-cursor-pos)` — `(x . y)`, or `#f`
- `(hl-current-submap)` — active submap name (empty string for none)
- `(hl-exec! CMD)` — spawn an asynchronous process, so there is no need for `& disown` at the end
- window accessors and actions: `(hl-window-title w)`, `(hl-window-class w)`, `(hl-window-workspace w)`, `(hl-window-monitor w)`, `(hl-window-floating? w)`, `(hl-window-size w)`, `(hl-window-pid w)`, `(hl-window-focus! w)`, `(hl-window-float-set! w)`, `(hl-window-close! w)`, `(hl-window-workspace-set! w NAME)`, `(hl-window-fullscreen w)`, `(hl-window-fullscreen-set! w #:mode 'fullscreen)`, `(hl-window-alive? w)`, `(hl-window=? a b)` — the full getter/action table: [[windows]]

Windows are identified by **handles** returned from queries and events, not by selectors. Each call that hands out a window returns a NEW handle for the same window — compare with `(hl-window=? a b)`. A handle goes stale when its window closes; check with `(hl-window-alive? w)`.

Key specification helpers: `(hl-kbd "C-M-a")` and `(hl-key "SUPER+SHIFT+Q")` convert emacs and lua key syntax to `hl-make-bind`'s token list — see [[binds]].

Selectors and queries are also available — `(hl-window-from SELECTOR)` resolves a window by selector (`"class:^foot$"`, `"title:foo"`, `"pid:123"`, `"address:0x..."`, `"floating"`, `"tiled"`, `"active"` — patterns are **anchored regexes**); `(hl-urgent-window)`, `(hl-last-window)`, `(hl-active-workspace)`, `(hl-last-workspace)`, `(hl-active-special-workspace)`, `(hl-active-monitor)`, `(hl-monitor-from SELECTOR)`, `(hl-monitor-at X Y)`, `(hl-monitor-at-cursor)`, `(hl-workspace-from SELECTOR)`, `(hl-monitor-name M)`, `(hl-workspace-windows WORKSPACE)`, `(hl-windows-from SELECTOR)` (all matches as handles), `(hl-layers)`, `(hl-key-down? "Return")`, `(hl-loaded-plugins)`, `(hl-version)`, `(hl-window-fullscreen-handler W)`. The deleted `hl-workspace-info`/`hl-monitor-info` are replaced by the workspace/monitor getters above.

### Dynamically changing a config option

Reading and writing config options is available:

```scheme
(hl-config-add! "general:gaps_in" 5)            ; set (propagates immediately)
(hl-config-get "general:gaps_in")          ; read → a number, or a plist for tables
```

Per-device input overrides (`'sensitivity`, `#:enabled`, `'natural_scroll`, ...)
are set with `(hl-device-add! NAME . FIELDS)` — see [[device-config]].

See [[config-options]] for the full option reference and value shapes.

### Prop Refresh

A prop refresh is an event where Hyprland updates/refreshes many of its configurable options (e.g., keyboard layouts, device configurations, monitor states, window gaps, etc.).

Events such as the creation of a workspace rule cause a prop refresh event to be scheduled after the current event.

Hyprland schedules a **single** prop refresh event to be executed at the end of the current event in order to avoid redundant prop refreshes.

In practice, this means that when a new workspace rule is created that removes `gaps_in` from the current workspace, the value for `gaps_in` is only changed at the end of the current event.

To execute a scheduled prop refresh immediately, use `hl-exec-scheduled-prop-refresh-immediately!` — it returns `#t` when it executed, `#f` otherwise:

```scheme
(hl-exec-scheduled-prop-refresh-immediately!)
```

Note that because the scheduled event is executed prematurely, it is removed from the event loop; allowing another prop refresh to be enqueued.

> [!WARNING]
> Overuse of this function may cause slowdowns! Use the `hl-config-props-refreshed-notification-add!` event ([[events]]) to see how many prop refreshes are fired per event.

### Lock screen escape hatch

When a lock screen **crashes**, the session can remain locked with no client attached — a blank lock screen with no way in. `(hl-clear-crashed-lockscreen!)` clears the session lock so the session becomes usable again. It refuses (error) while a lock client is attached — it can never unlock a machine that is genuinely locked — and when the session is not locked at all:

```scheme
(hl-clear-crashed-lockscreen!)   ; → #t, or error when refused
```

### Timers

You can spawn timers with two functions:

```scheme
;; fires once, after 1000ms
(hl-after 1000 (lambda () (display "hello from timer")))

;; repeats every 1000ms until the config reloads
(hl-repeat 1000 (lambda () (display "tick")))

;; a repeating timer stops itself if its callback errors
```

`hl-after`/`hl-repeat` return **timer ids** you can control afterwards:

```scheme
(define t (hl-repeat 10000 (lambda () (display "tick"))))
(hl-timer-enabled-set! t #:on? #f)   ; pause
(hl-timer-enabled? t)         ; => #f
(hl-timer-enabled-set! t #:on? #t)   ; resume
(hl-timer-set-timeout! t 2000) ; re-tune live
```

All timers are cancelled and re-created on every config (re)load, so edits apply live. A "disable" toggle can be built with cross-reload state, by checking a flag inside the callback:

```scheme
;; a heartbeat you can silence without editing the file
(hl-repeat 10000 (lambda ()
    (when (hl-state-ref 'heartbeat #t)
      (hl-exec! "notify-send 'heartbeat'"))))
(hl-bind-add! (hl-make-bind (hl-kbd "s-H") (lambda ()
    (hl-state-set! 'heartbeat (not (hl-state-ref 'heartbeat #t))))))

;; remove a key when you're done with it
(hl-state-remove! 'heartbeat)
```

## Cross-reload state

> [!NOTE]
> **A Hyprscheme extension** — one small table stays alive across reloads,
> for flags and bits of state a config wants to remember about itself.

- `(hl-state-set! KEY VALUE)` — store; a re-set keeps the key's position
- `(hl-state-ref KEY [DEFAULT])` — read; `#f` when absent (or DEFAULT)
- `(hl-state-keys)` — the keys, in stored order
- `(hl-state-remove! KEY)` — delete; `#t` when it was there, `#f` if not

Two honest limits: **stored handles die with their generation** — the state
survives a reload, but a window/timer handle stored in it does not (its
getters return `#f` afterwards); and keys are only removed by
`hl-state-remove!`, so remove what you stop using.

## Sockets (IPC)

It's recommended to use Scheme in most cases. It runs inside the compositor, is less error-prone, and is generally more integrated. However, if you want to use IPC from external programs instead, see the IPC documentation on the Hyprland wiki.

---

*Upstream page: [Configuring — scheme-utilities](https://wiki.hypr.land/configuring/core/advanced-configuration/lua-utilities/)*
