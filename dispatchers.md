# Dispatchers

## Dispatchers

In the Lua API, dispatchers return tables that describe an action you want to make. They do not invoke any action immediately; their purpose is to be fed into `hl.bind()` or `hl.dispatch()`.

**Scheme has no dispatcher layer.** Every Scheme action function is called directly and takes effect immediately: inside a bind thunk, a call like `(hl-window-float-set! w)` toggles floating the moment the bind fires. There is no `hl.dispatch()` step and nothing to wrap — the Scheme equivalent of "using a dispatcher" is simply calling the function.

The tables below are **Scheme-first**: each entry names the Scheme function, with the Lua dispatcher it mirrors noted underneath (`from lua hl.dsp.*`). Layout-specific dispatchers are listed in the layout pages (see the sidebar).

**Example**

The thunk in this snippet triggers the action itself: Scheme action functions execute immediately when the bind fires.

```scheme
(hl-bind-add! (hl-make-bind (hl-kbd "s-F")
  (lambda ()
    (let ((w (hl-active-window)))
      (when w (hl-window-float-set! w))))))
```

> [!NOTE]
> The example above, in Scheme — direct, immediate action calls:

```scheme
(hl-bind-add! (hl-make-bind (hl-kbd "M-Tab") (lambda ()
    (hl-window-cycle!)
    (hl-window-zorder-set! #f 'top))))
```

### Parameter explanation

| Param type | Description |
|---|---|
| window | If not set, defaults to "activewindow". Can be one of window selectors, or a handle |
| workspace | A workspace **handle**, its **number**, or a workspace **selector string** (below) |
| monitor | A monitor **handle**, its **number**, or a monitor **selector string** (below) |
| action | The optional boolean on toggle-capable setters: no argument → toggle, `#t` → on, `#f` → off |
| relative | If not set, defaults to "false". Can be: "false", "true" |

### Workspace selectors

A workspace is named by a handle, a number, or one of these strings:

| Selector | Means |
|---|---|
| `"3"` | workspace number 3 |
| `"name:web"` | the named workspace `web` |
| `"special"` | the focused monitor's special workspace |
| `"special:scratch"` | the special workspace named `scratch` |
| `"+1"` / `"-1"` | the next / previous numbered workspace |
| `"e+1"` | the next **empty** numbered workspace (`"e-1"` previous) |
| `"emptym"` | an empty workspace on the **same monitor**; add `n` for the next one (`"emptymn"`) |
| `"r+1"` / `"r-1"` | the next / previous workspace **to the right**; `"r~1"` counts from the start |
| `"previous"` | the workspace focused before this one (add `_per_monitor` for this monitor's history) |
| `"next"` | the next numbered workspace |
| anything else | a named workspace |

Focusing a workspace that does not exist yet **creates** it, which is what makes
`(hl-workspace-focus! "e+1")` work on an empty desktop.

### Monitor selectors

A monitor is named by a handle, its id number, or one of these strings:

| Selector | Means |
|---|---|
| `"DP-1"` | the monitor with that name |
| `"desc:DELL"` | the first monitor whose description starts with `DELL` |
| `"current"` | the focused monitor |
| `"l"` / `"r"` / `"u"` / `"d"` | the monitor to the left / right / up / down |
| `"+1"` / `"-1"` | the next / previous monitor in the list |
| `"3"` | the monitor with id 3 |

To *look one up* rather than act on it: `(hl-workspace-from SELECTOR)` and
`(hl-monitor-from SELECTOR)` return a handle, or `#f`.

## General

| Function | Description |
|---|---|
| `(hl-exec! cmd [#:effect value] …)` <br> *from lua `hl.dsp.exec_cmd` and `hl.dsp.exec_raw`* | Spawn `cmd` asynchronously through `/bin/sh -c` — never blocks the config. Keyword EFFECTS build a one-shot window rule pinned to the spawned window by pid — each keyword is one of the window-rule effects (see [[window-rules]] for the full list): `(hl-exec! "foot" #:float #t #:workspace "games")`. With no effects the command may carry the legacy inline prefix `"[rules] cmd"`. Returns the new process's pid. |
| `(hl-focus-direction-set! dir)` <br> *from lua `hl.dsp.focus({ direction })`* | Move the focus in a direction. `dir` is `'left`, `'right`, `'up` or `'down`. |
| `(hl-monitor-focus! mon)` <br> *from lua `hl.dsp.focus({ monitor })`* | Move the focus to a monitor. |
| `(hl-workspace-focus! ws)` <br> *from lua `hl.dsp.focus({ workspace })`* | Move the focus to a workspace. |
| `(hl-window-focus! w)` <br> *from lua `hl.dsp.focus({ window })`* | Move the focus to a window. |
| `(hl-focus-urgent!)` <br> *from lua `hl.dsp.focus({ urgent_or_last })`* | Move the focus to an urgent, or last window. |
| `(hl-focus-last!)` <br> *from lua `hl.dsp.focus({ last })`* | Move the focus to the last window. |
| `(hl-exit!)` <br> *from lua `hl.dsp.exit`* | Quit Hyprland. It's recommended to use hyprshutdown instead of this. |
| `(hl-config-reload!)` <br> *from lua `hl.dsp.reload_config`* | Reload the configuration, just like `hyprctl reload`. |
| `(hl-submap-activate! name)` <br> *from lua `hl.dsp.submap`* | Move to a submap. |
| `(hl-window-pass-shortcut! [window])` <br> *from lua `hl.dsp.pass({ window? })`* | Pass the shortcut to a window. |
| `(hl-window-send-shortcut! mods key [window])` <br> *from lua `hl.dsp.send_shortcut`* | Send a specific shortcut to a window. `mods` is a list of modifier tokens, e.g. `(hl-key "SUPER")` (see [[binds]]). |
| `(hl-window-send-key-state! mods key state [window])` <br> *from lua `hl.dsp.send_key_state`* | Same as send-shortcut, but `state` can be controlled with "down"/"up". `mods` is a modifier token list as above. |
| `(hl-layout-msg! msg)` <br> *from lua `hl.dsp.layout( message )`* | Send a layout message as a string. |
| `(hl-monitor-power-set! mon [#:on? BOOL])` <br> `(hl-monitor-power? mon)` <br> *from lua `hl.dsp.dpms`* | Switch monitor power (DPMS mode, not physically as in idle-screensaver). `mon` is one monitor or `#f` for all. The optional #:on? encodes the action: no argument → toggle, `#t` → on, `#f` → off. Getter: `hl-monitor-power?`. Do not use with a keybind directly! |
| `(hl-event! str)` <br> *from lua `hl.dsp.event( string )`* | Send an event to socket2. |
| `(hl-global! str)` <br> *from lua `hl.dsp.global( string )`* | Activate a D-Bus global shortcut. See [[bind-globals]]. |
| `(hl-force-idle! seconds)` <br> *from lua `hl.dsp.force_idle`* | Sets elapsed time for all idle timers in seconds, ignoring idle inhibitors. Timers return to normal behavior upon the next activity. Do not use with a keybind directly. |
| `(lambda () #f)` <br> *from lua `hl.dsp.no_op`* | Does nothing. Useful for conditional binds. |
| `(hl-force-renderer-reload!)` <br> *from lua `hl.dsp.force_renderer_reload`* | Force reloads the renderer on all monitors. |
| `(hl-release-input-capture!)` <br> *from lua `hl.dsp.release_input_capture`* | Releases any active input capture session. |

> [!WARNING]
> It is NOT recommended to set DPMS or force_idle with a keybind directly, as it might cause undefined behavior. Instead, consider something like:

```scheme
(hl-bind-add! (hl-make-bind (hl-kbd "x") (lambda ()
    (hl-after 500 (lambda () (hl-monitor-power-set! #f #:on? #f))))))
```

## Window

| Function                                                                                                                         | Description                                                                                                                                       |
| -------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `(hl-window-close! [window])` <br> *from lua `hl.dsp.window.close`*                                                              | Send a graceful request to close the window.                                                                                                      |
| `(hl-window-kill! [window])` <br> *from lua `hl.dsp.window.kill`*                                                                | Kill the process owning the window with a SIGKILL.                                                                                                |
| `(hl-window-signal! [window] sig)` <br> *from lua `hl.dsp.window.signal`*                                                        | Send a POSIX signal to the process owning the window.                                                                                             |
| `(hl-window-float-set! [window] [#:on? BOOL])` <br> `(hl-window-floating? [window])` <br> *from lua `hl.dsp.window.float`*                                                    | Set a window's floating state: no #:on? toggles, `#t` floats, `#f` unfloats. Getter: `hl-window-floating?`.                                       |
| `(hl-window-fullscreen-set! [window] [#:mode MODE] [#:action ACTION])` <br> `(hl-window-fullscreen window)` <br> `(hl-window-maximized? window)` <br> *from lua `hl.dsp.window.fullscreen`* | Set a window's fullscreen state. `#:mode` is `'fullscreen` (the default) or `'maximized`; `#:action` is `'toggle` (the default), `'set` or `'unset`. Getters: `hl-window-fullscreen` answers `'none`, `'maximized` or `'fullscreen`; `hl-window-maximized?` is the boolean convenience. |
| `(hl-window-fullscreen-sync! window internal client [#:action ACTION] [#:layout-aware BOOL])` <br> *from lua `hl.dsp.window.fullscreen_state`*            | Set the internal (compositor) and client (app-visible) sides independently. Each side is `'none`, `'maximized`, `'fullscreen`, or `'keep` to leave it alone. See fullscreen_state below. |
| `(hl-window-pseudo-set! [window] [#:on? BOOL])` <br> `(hl-window-pseudo? [window])` <br> *from lua `hl.dsp.window.pseudo`*                                                  | Set a window's pseudotiling state: no #:on? toggles, `#t`/`#f` set. Getter: `hl-window-pseudo?`.                                                  |
| `(hl-window-prop-set! window 'prop "value")` <br> `(hl-window-prop window 'prop)` <br> *from lua `hl.window.set_prop`*                                              | Set a dynamic effect (see [[window-rules]] — the dynamic effects table) on a live window, e.g. `'max_size "800 600"`, `'opacity "0.8"`. Values take the config's value forms as strings; `move`/`size` accept window expressions. Getter: `hl-window-prop`. |
| `(hl-window-move! [window] [#:direction 'left])` <br> *from lua `hl.dsp.window.move({ direction })`*                                     | Move a window in a direction. `#:direction` is `'left`, `'right`, `'up` or `'down`.                                                                       |
| `(hl-window-workspace-set! window workspace)` <br> *from lua `hl.dsp.window.move({ workspace, follow? })`*                       | Move a window to a workspace.                                                                                                                     |
| `(hl-window-monitor-set! window monitor)` <br> *from lua `hl.dsp.window.move({ monitor, follow? })`* | Move a window to another monitor — to the monitor's active workspace. |
| `(hl-window-position-set! window x y [relative])` <br> *from lua `hl.dsp.window.move({ x, y, relative? })`*                           | Move a window by (relative = true) or to (relative = false) a coordinate.                                                                         |
| `(hl-window-move-into-group! [window] [#:direction 'left])` <br> *from lua `hl.dsp.window.move({ into_group = direction })`*                         | Move a window into a group in a direction (`'up`, `'right`, `'down` or `'left`).                                                                                                        |
| `(hl-window-move-into-or-create-group! [window] [#:direction 'left])` <br> *from lua `hl.dsp.window.move({ into_or_create_group = direction })`*     | Move a window into a group in a direction, or create a group if no group exists in that direction.                                                |
| `(hl-window-move-out-of-group! [window] [#:direction 'none])` <br> *from lua `hl.dsp.window.move({ out_of_group })`*                                | Move a window out of a group. `#:direction` defaults to `'none`, which releases it without aiming it anywhere.                                                                  |
| `(hl-window-swap! [window] [#:direction 'left])` <br> *from lua `hl.dsp.window.swap({ direction })`*                                     | Swap the current window with another one in a given direction.                                                                                    |
| `(hl-window-swap-with! window other)` <br> *from lua `hl.dsp.window.swap({ target })`*                                           | Swap the current window with another one.                                                                                                         |
| `(hl-window-swap-next! window)` <br> *from lua `hl.dsp.window.swap({ next })`*                                                   | Swap the current window with the next one.                                                                                                        |
| `(hl-window-swap-next! window [#:prev #t])` <br> *from lua `hl.dsp.window.swap({ prev })`*                                             | Swap the current window with the previous one.                                                                                                    |
| `(hl-window-center! [window])` <br> *from lua `hl.dsp.window.center`*                                                            | Center the current window on screen.                                                                                                              |
| `(hl-window-cycle! [#:tiled #t \| #:floating #t] [#:prev #t])` <br> *from lua `hl.dsp.window.cycle_next`*                                   | Focus the next window; `#:tiled #t` or `#:floating #t` restricts the cycle to that kind, and `#:prev #t` cycles the other way.                                                        |
| `(hl-window-tag-add! window tag)` <br> *from lua `hl.dsp.window.tag`*                                                            | Tag a window.                                                                                                                                     |
| `(hl-window-tags-clear! [window])` <br> *from lua `hl.dsp.window.clear_tags`*                                                    | Clear all tags from a window.                                                                                                                     |
| `(hl-window-swallow-toggle!)` <br> *from lua `hl.dsp.window.toggle_swallow`*                                                     | Toggle all swallowed windows visible.                                                                                                             |
| `(hl-window-pinned-set! [window] [#:on? BOOL])` <br> `(hl-window-pinned? [window])` <br> *from lua `hl.dsp.window.pin`*                                                     | Pin a window: no #:on? toggles, `#t` pins, `#f` unpins. Getter: `hl-window-pinned?`.                                                             |
| `(hl-window-zorder-set! window mode)` <br> *from lua `hl.dsp.window.alter_zorder`*                                               | `mode` is `'top` or `'bottom`.                                                                                                                    |
| `(hl-window-prop-set! window prop val)` <br> `(hl-window-prop window prop)` <br> *from lua `hl.dsp.window.set_prop`* | Set a window property; read it back with `(hl-window-prop window prop)` — supports `opacity`(+`_inactive`/`_fullscreen`), `border_size`, `rounding`, and the boolean family (`decorate`, `no_blur`, `opaque`, ...) as `#t`/`#f` or a number; `#f` for unknown props. |
| `(hl-window-deny-from-group-set! [window] [#:on? BOOL])` <br> `(hl-window-deny-from-group? [window])` <br> *from lua `hl.dsp.window.deny_from_group`* | Deny a window from entering a group: no #:on? toggles, `#t`/`#f` set. Getter: `hl-window-deny-from-group?` (its group's denied state). |
| `(hl-mouse-action! "drag")` <br> *from lua `hl.dsp.window.drag`*                                                                 | Begin an interactive drag. To be used with mouse binds.                                                                                           |
| `(hl-mouse-action! "resize")` <br> *from lua `hl.dsp.window.resize({ keep_aspect_ratio? })`*                                     | Begin an interactive resize. To be used with mouse binds. Overrides window's keep_aspect_ratio prop.                                              |
| `(hl-window-size-set! window w h [relative])` <br> *from lua `hl.dsp.window.resize({ x, y, relative? })`*                        | Resize a window.                                                                                                                                  |

Window arguments are opaque handles — get one from `(hl-active-window)`, `(hl-windows)` or a window event.

## Workspace

| Function | Description |
|---|---|
| `(hl-workspace-id-set! workspace new-id)` <br> *from lua `hl.dsp.workspace.change_id`* | Change a workspace's ID. Cannot be an ID already in use. Must be > 0. Only *numbered* workspaces can be re-IDed. |
| `(hl-workspace-name-set! workspace name)` <br> *from lua `hl.dsp.workspace.rename`* | Rename a workspace. The workspace's identity doesn't change, only the display name. Config actions will still refer to it by what it was created as. |
| `(hl-workspace-monitor-set! workspace monitor)` <br> *from lua `hl.dsp.workspace.move`* | Move a workspace to a monitor. |
| `(hl-monitor-swap! monitor1 monitor2)` <br> *from lua `hl.dsp.workspace.swap_monitors`* | Swap current workspaces of two monitors. |
| `(hl-workspace-special-set! name [#:on? BOOL])` <br> *from lua `hl.dsp.workspace.toggle_special`* | Open (creating on demand), close — or with no `on?`, toggle — a named special workspace on the focused monitor. The monitor-scoped explicit form is `(hl-monitor-workspace-special-set! MON WS-OR-#F)`. |

## Group

| Function | Description |
|---|---|
| `(hl-window-group-set! window [#:on? BOOL])` <br> `(hl-window-group? window)` <br> *from lua `hl.dsp.group.toggle`* | Toggle/set whether a window is in a group (WINDOW mandatory, `#f` for the active window). Membership getter: `hl-window-group?`. |
| `(hl-group-cycle! [window])` <br> *from lua `hl.dsp.group.next`* | Switch to the next window in a group. |
| `(hl-group-cycle! [window] [#:prev #t])` <br> *from lua `hl.dsp.group.prev`* | Switch to the previous window in a group. |
| `(hl-group-window-active! [window] index)` <br> *from lua `hl.dsp.group.active`* | Switch to a window in a group, indexed. |
| `(hl-group-window-move-next! [window] [#:prev #t])` <br> *from lua `hl.dsp.group.move_window`* | Move a window in the group order. |
| `(hl-group-lock-all-set! [#:on? BOOL])` <br> `(hl-group-lock-all?)` <br> *from lua `hl.dsp.group.lock`* | Lock/unlock **all** groups compositor-wide — a global switch, no window involved. Getter: `hl-group-lock-all?`. |
| `(hl-window-group-lock-set! window [#:on? BOOL])` <br> `(hl-window-group-lock? window)` <br> *from lua `hl.dsp.group.lock_active`* | Lock/unlock the group containing a window (WINDOW mandatory, `#f` for the active window; no group → no-op). Getter: `hl-window-group-lock?`. |

For all of the above, the optional boolean encodes the action: **no argument → toggle, `#t` → on, `#f` → off**.

## Cursor

| Function | Description |
|---|---|
| `(hl-cursor-move-to-corner! window corner)` <br> *from lua `hl.dsp.cursor.move_to_corner`* | Move the cursor to a given corner of the window. Corner is [0 - 3]. |
| `(hl-cursor-move! x y)` <br> *from lua `hl.dsp.cursor.move`* | Move the cursor to a given coordinate. |

The position can also be queried with `(hl-cursor-pos)`.

## Grouped (tabbed) windows

Hyprland allows you to make a group from the current active window with `hl-window-group-set!` (the group toggle dispatcher).

A group is like i3wm's "tabbed" container. It takes the space of one window, and you can toggle the windows within it.

You can lock all groups globally with `(hl-group-lock-all-set! #:on? #t)`, or lock just the group containing a window with `(hl-window-group-lock-set! w #:on? #t)`.

You can prevent a window from being added to a group or becoming a group with `hl-window-deny-from-group-set!`.

> [!NOTE]
> **Scheme equivalents for group moves:** `into_group` → `(hl-window-move-into-group! window #:direction 'left)`; `out_of_group` → `(hl-window-move-out-of-group! window #:direction 'none)`; `into_or_create_group` → `(hl-window-move-into-or-create-group! window #:direction 'left)`; `deny_from_group` → `(hl-window-deny-from-group-set! window)`.

## Special workspaces

> [!NOTE]
> You can define multiple named special workspaces, but only up to 97 may exist at one time.

A special workspace is what is called a "scratchpad" in some other places. It is a workspace that you can toggle on/off on any monitor.

| Function | Description |
|---|---|
| `(hl-workspace-special-set! name [#:on? BOOL])` <br> *from lua `hl.dsp.workspace.toggle_special`* | Open/close/toggle a named special workspace on the focused monitor: no #:on? toggles, `#t` opens, `#f` closes. |
| `(hl-monitor-workspace-special-set! monitor workspace-or-#f)` <br> *from lua `mon:set_special_workspace`* | Explicit set: open the special workspace on MON (creating it when missing); `#f` closes whatever is open there. |
| `(hl-window-workspace-set! window "special:magic")` <br> *from lua `hl.dsp.window.move({ workspace })`* | Move a window to a named special workspace (created if missing). |

> [!NOTE]
> Dispatchers that only handle special workspaces accept a name and apply the `special:` prefix themselves. Dispatchers that accept *any* workspace must be given the `special:` prefix in order to target the correct special workspace.

## Executing with rules

The `exec_cmd` dispatcher supports adding rules. Please note some windows might work better, some worse. It records the PID of the spawned process and uses that. For example, if your process forks and then the fork opens a window, this will not work.

> [!NOTE]
> **Scheme:** `(hl-exec! "[float size 800 500] mygame")` — the classic inline exec-rules syntax, or the keyword form `(hl-exec! "mygame" #:float #t)` (effects only; the spawned window is tagged by pid).

## set_prop

Props are any of the *dynamic effects* of Window Rules.

> [!NOTE]
> **Scheme:** `(hl-window-prop-set! window prop val)`.

Some props are set according to applied window-rule values:

- `border_color`: set from `active_border_color`, `inactive_border_color`
- `opacity`: set from `opacity`, `opacity_inactive`, `opacity_fullscreen`, `opacity_override`, `opacity_inactive_override`, `opacity_fullscreen_override`

## fullscreen_state

> [!NOTE]
> **Scheme:** `(hl-window-fullscreen-sync! window internal client [#:action ACTION] [#:layout-aware BOOL])` — explicit internal and client modes as symbols (`'none`, `'maximized`, `'fullscreen`), or `'keep` to leave a side alone. For toggling/boolean convenience, `(hl-window-fullscreen-set! window #:mode 'fullscreen [#:action 'toggle])` and `(hl-window-fullscreen-set! window #:mode 'maximized [#:action 'toggle])` act on one mode.

The `fullscreen_state` dispatcher decouples the state that Hyprland maintains for a window from the fullscreen state that is communicated to the client.

`internal` is a reference to the state maintained by Hyprland. `client` is a reference to the state that the application receives.

| Value | State | Description |
|---|---|---|
| `'keep` | Current | Maintains the current fullscreen state. |
| `'none` | None | Window allocates the space defined by the current layout. |
| `'maximized` | Maximized | Window takes up the entire working space, keeping the margins. |
| `'fullscreen` | Fullscreen | Window takes up the entire screen. |

For example:

- `internal` `'fullscreen`, `client` `'none` fullscreens the application but pretends to the client that it is still in non-fullscreen mode. This can be useful to prevent Chromium-based browsers from going into presentation mode when they detect they have been fullscreened.
- `internal` `'none`, `client` `'fullscreen` keeps the window non-fullscreen, but pretends to the client that it is now in fullscreen mode.

### Restore client maximized state

This is not a user accessible mode, but a state that occurs when a client requests fullscreen when the internal mode of that window is maximized.

When this happens, the next request to un-fullscreen the window will cause the window to become maximized instead. A practical example of this is when you fullscreen a video you're watching on a maximized window.

### Fullscreen Handlers

Some layouts, like scrolling, provide their own fullscreen handling that overrides the default.

You can use both layout-handled and default-handled fullscreen modes in these layouts, via the `layout_aware` option in fullscreen dispatchers.

> [!NOTE]
> **Scheme:** `(hl-window-fullscreen-handler window)` returns the handler name as a string.

---

*Upstream page: [Configuring — dispatchers](https://wiki.hypr.land/configuring/core/dispatchers/)*