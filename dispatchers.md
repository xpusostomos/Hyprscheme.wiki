# Dispatchers

## Dispatchers

In the Lua API, dispatchers return tables that describe an action you want to make. They do not invoke any action immediately; their purpose is to be fed into `hl.bind()` or `hl.dispatch()`.

**Scheme has no dispatcher layer.** Every Scheme action function is called directly and takes effect immediately: inside a bind thunk, a call like `(hl-window-float w)` toggles floating the moment the bind fires. There is no `hl.dispatch()` step and nothing to wrap — the Scheme equivalent of "using a dispatcher" is simply calling the function.

The tables in this page document the Lua `hl.dsp.*` dispatcher surface. They are kept because they describe everything Hyprland's dispatchers can do — and therefore what is planned for Scheme. Sections without a Scheme equivalent are marked **Not yet available in Scheme**; the equivalents that do exist are listed under each table.

Please keep in mind that some layout-specific dispatchers will be listed in the layout pages (see the sidebar).

**Example**

The thunk in this snippet triggers the action itself: Scheme action functions execute immediately when the bind fires.

```scheme
(hl-bind "SUPER" "F"
  (lambda ()
    (let ((w (hl-active-window)))
      (when w (hl-window-float w)))))
```

> [!NOTE]
> The upstream example in Scheme — direct, immediate action calls:

```scheme
(hl-bind "ALT" "Tab" (lambda ()
  (hl-window-cycle)
  (hl-window-zorder #f 'top)))
```

### Parameter explanation

| Param type | Description |
|---|---|
| window | If not set, defaults to "activewindow". Can be one of window selectors |
| action | If not set, defaults to "toggle". Can be: "toggle", "enable"/"on", "disable"/"off" |
| relative | If not set, defaults to "false". Can be: "false", "true" |

## Dispatchers

### General

`hl.dsp.` contains:

| Method | Description |
|---|---|
| exec_cmd( cmd, { rules }? ) | Execute a command. Rules can be a table of window rule effects to apply (see below). |
| exec_raw( cmd ) | Execute a raw command. While exec_cmd will do sh -c, this won't. |
| focus({ direction }) | Move the focus in a direction |
| focus({ monitor }) | Move the focus to a monitor |
| focus({ workspace, on_current_monitor? }) | Move the focus to a workspace |
| focus({ window }) | Move the focus to a window |
| focus({ urgent_or_last }) | Move the focus to an urgent, or last window |
| focus({ last }) | Move the focus to the last window |
| exit() | Quit Hyprland. It's recommended to use hyprshutdown instead of this. |
| reload_config() | Reload the configuration, just like hyprctl reload |
| submap( name ) | Move to a submap |
| pass({ window? }) | Pass the shortcut to a window |
| send_shortcut({ window?, mods, key }) | Send a specific shortcut to a window |
| send_key_state({ window?, mods, key, state }) | Same as send_shortcut, but state can be controlled with: "down"/"up" |
| layout( message ) | Send a layout message as a string |
| dpms({ monitor?, action? }) | Toggle monitors on/off (not physically, as in idle-screensaver). Do not use with a keybind directly! |
| event( string ) | Send an event to socket2. |
| global( string ) | Activate a D-Bus global shortcut. See [[bind-globals]] |
| force_idle( int ) | Sets elapsed time for all idle timers in seconds, ignoring idle inhibitors. Timers return to normal behavior upon the next activity. Do not use with a keybind directly. |
| no_op() | Does nothing. Useful for conditional binds. |
| force_renderer_reload() | Force reloads the renderer on all monitors. |
| release_input_capture() | Releases any active input capture session. |

Available in Scheme today:

- `exec_cmd` (without rules) → `(hl-exec "cmd")` inside a bind thunk
- `submap` → `(hl-enter-submap "name")`
- `no_op` → an empty thunk, e.g. `(lambda () #f)`

> [!NOTE]
> **Scheme equivalents:** `exec_cmd` → `(hl-exec CMD)`; `focus` by direction / monitor / workspace → `(hl-focus-direction DIR)`, `(hl-focus-monitor NAME)`, `(hl-focus-workspace WS)`; `focus` on the last or urgent window → `(hl-focus-last)`, `(hl-focus-urgent)`; `exit` → `(hl-exit)`; `reload_config` → `(hl-reload-config)`; `pass` → `(hl-pass W)`; `send_shortcut` → `(hl-send-shortcut MODS KEY W)`; `send_key_state` → `(hl-send-key-state MODS KEY STATE W)`; `layout` → `(hl-layout-msg MSG)`; `dpms` → `(hl-dpms ACT MON)`; `event` → `(hl-event STR)`; `global` → `(hl-global STR)`; `force_idle` → `(hl-force-idle SECONDS)`; `force_renderer_reload` → `(hl-force-renderer-reload)`; `release_input_capture` → `(hl-release-input-capture)`.
>
> **Not yet available in Scheme:** `exec_raw` and the `rules` parameter of `exec_cmd` (exec-with-rules) — tracked in the project TODO.

> [!WARNING]
> It is NOT recommended to set DPMS or force_idle with a keybind directly, as it might cause undefined behavior. Instead, consider something like:

> [!NOTE]
> In Scheme:

```scheme
(hl-bind "" "x" (lambda ()
  (hl-after 500 (lambda () (hl-dpms 'off)))))
```

### Window

`hl.dsp.window.` contains:

| Method | Description |
|---|---|
| close({ window? }) | Send a graceful request to close the window. |
| kill({ window? }) | Kill the process owning the window with a SIGKILL. |
| signal({ window?, signal }) | Send a POSIX signal to the process owning the window. |
| float({ window?, action? }) | Set a window's floating state. |
| fullscreen({ window?, action?, mode?, layout_aware? }) | Set a window's fullscreen state. mode can be "maximized" and "fullscreen". action can be toggle/set/unset. layout_aware takes true(default)/false, allows you to choose if you want to use layout- or default-handled fullscreen behavior. |
| fullscreen_state({ window?, action?, internal, client, layout_aware? }) | Set a window's fullscreen state with more precision. action can be toggle/set/unset. layout_aware takes true(default)/false, allows you to choose if you want to use layout- or default-handled fullscreen behavior. See fullscreen_state, fullscreen handlers |
| pseudo({ window?, action? }) | Set a window's pseudotiling state. |
| move({ window?, direction, group_aware? }) | Move a window in a direction. group_aware = true will put windows in/out of groups alongside the given direction. |
| move({ window?, workspace, follow? }) | Move a window to a workspace |
| move({ window?, monitor, follow? }) | Move a window to a monitor |
| move({ window?, x, y, relative? }) | Move a window by (relative = true) or to (relative = false) a coord |
| move({ window?, into_group = direction }) | Move a window into a group in a direction |
| move({ window?, into_or_create_group = direction }) | Move a window into a group in a direction, or create a group if no group exists in that direction |
| move({ window?, out_of_group }) | Move a window out of a group. true for directionless, direction for a direction |
| swap({ direction }) | Swap the current window with another one in a given direction |
| swap({ target }) | Swap the current window with another one |
| swap({ next }) | Swap the current window with the next one |
| swap({ prev }) | Swap the current window with the previous one |
| center({ window? }) | Center the current window on screen |
| cycle_next({ window?, next?, tiled?, floating? }) | Focus the next window |
| tag({ window?, tag }) | Tag a window |
| clear_tags({ window? }) | Clear all tags from a window |
| toggle_swallow() | Toggle all swallowed windows visible |
| pin({ window?, action? }) | Pin a window |
| alter_zorder({ window?, mode }) | Mode can be "top" or "bottom" |
| set_prop({ window?, prop, value }) | Set a window property |
| deny_from_group({ action? }) | Deny a window from entering a group |
| drag() | Begin an interactive drag. To be used with mouse binds. |
| resize({ keep_aspect_ratio? }) | begin an interactive resize. To be used with mouse binds. Overrides window's keep_aspect_ratio prop. |
| resize({ window?, x, y, relative? }) | Resize a window |

Available in Scheme today (window arguments are opaque handles — get one from `(hl-active-window)`, `(hl-windows)` or a window event):

- `close({ window })` → `(hl-window-close w)`
- `float({ window })` (toggle) → `(hl-window-float w)`
- `fullscreen` (toggle only) → `(hl-window-fullscreen w)` and `(hl-window-maximize w)`
- `move({ window, workspace })` → `(hl-window-move-to-workspace w "name")`

> [!NOTE]
> **Scheme equivalents:** `kill` → `(hl-window-kill W)`; `signal` → `(hl-window-signal W SIG)`; `fullscreen` with an explicit mode → `(hl-window-fullscreen W MODE)`; `fullscreen_state` → `(hl-window-fullscreen-state W INTERNAL CLIENT LAYOUT-AWARE?)`; `pseudo` → `(hl-window-pseudo W)`; `move` by direction → `(hl-window-move-dir W DIR)`; `move` by coordinates → `(hl-window-move-px W X Y ['relative])`; `swap` → `(hl-window-swap-dir W DIR)`, `(hl-window-swap-next W)`, `(hl-window-swap-with W OTHER)`; `center` → `(hl-window-center W)`; `cycle_next` → `(hl-window-cycle)`; `tag` / `clear_tags` → `(hl-window-tag W TAG)` / `(hl-window-clear-tags W)`; `toggle_swallow` → `(hl-window-toggle-swallow)`; `pin` → `(hl-window-pin W)`; `alter_zorder` → `(hl-window-zorder W MODE)` (`"top"` / `"bottom"`); `set_prop` → `(hl-window-set-prop W PROP VAL)`; `deny_from_group` → `(hl-window-deny-from-group W)`; interactive `drag` / `resize` → `(hl-mouse "drag")` / `(hl-mouse "resize")`; `resize` by coordinates → `(hl-window-resize W W H ['relative])`. Group moves — see the Group section below.
>
> **Not yet available in Scheme:** moving a window directly to another *monitor* (`hl-window-move-to-workspace` reaches other monitors via their workspaces) — tracked in the project TODO.

### Workspace

`hl.dsp.workspace.` contains:

| Method | Description |
|---|---|
| change_id({ workspace, id }) | change a workspace's ID. Cannot be an ID already in use. Must be > 0. |
| rename({ workspace, name? }) | Rename a workspace. Note the workspace's identity doesn't change, only the display name. Config actions will still refer to it by what it was created as. |
| move({ workspace?, monitor }) | Move a workspace to a monitor |
| swap_monitors({ monitor1, monitor2 }) | Swap current workspaces of two monitors |
| toggle_special( special_name ) | Toggle a special workspace by name |

> [!NOTE]
> **Scheme equivalents:** `rename` → `(hl-workspace-rename OLD NEW)`; `move` → `(hl-workspace-move-to-monitor WS MON)`; `swap_monitors` → `(hl-workspace-swap-monitors M1 M2)`; `toggle_special` → `(hl-workspace-toggle-special NAME)`. Workspace *focus* → `(hl-focus-workspace WS)`.
>
> **Not yet available in Scheme:** `change_id` — tracked in the project TODO.

### Group

`hl.dsp.group.` contains:

| Method | Description |
|---|---|
| toggle({ window? }) | Toggle a group |
| next({ window? }) | Switch to the next window in a group |
| prev({ window? }) | Switch to the previous window in a group |
| active({ window?, index }) | Switch to a window in a group, indexed |
| move_window({ window?, forward? }) | Move a window in the group order |
| lock({ window?, action? }) | Lock a group |
| lock_active({ action? }) | Lock the active group |

> [!NOTE]
> **Scheme equivalents:** `toggle` → `(hl-group-toggle W)`; `next` / `prev` → `(hl-group-cycle W ['prev])`; `active` → `(hl-group-index W I)`; `move_window` → `(hl-group-move-window W ['prev])`; `lock` → `(hl-group-lock ACT)`; `lock_active` → `(hl-group-lock-active ACT)`. `ACT` is `'toggle`, `'on` or `'off`.

### Cursor

`hl.dsp.cursor.` contains:

| Method | Description |
|---|---|
| move_to_corner({ window?, corner = int }) | Move the cursor to a given corner of the window. Corner is [0 - 3] |
| move({ x, y }) | Move the cursor to a given coordinate |

> [!NOTE]
> **Scheme equivalents:** `move` → `(hl-cursor-move X Y)`; `move_to_corner` → `(hl-cursor-corner W N)`. The position can also be queried with `(hl-cursor-pos)`.

### Grouped (tabbed) windows

Hyprland allows you to make a group from the current active window with the group toggle dispatcher (`hl.dsp.group.toggle()` in the Lua API).

A group is like i3wm's "tabbed" container. It takes the space of one window, and you can toggle the windows within it.

You can lock a group with the `lock` dispatcher in order to stop new windows from entering this group.

You can prevent a window from being added to a group or becoming a group with the `window.deny_from_group` dispatcher.

> [!NOTE]
> **Scheme equivalents:** `into_group` → `(hl-window-into-group W DIR)`; `out_of_group` → `(hl-window-out-of-group W DIR)`; `into_or_create_group` → `(hl-window-into-or-create-group W DIR)`; `deny_from_group` → `(hl-window-deny-from-group W)`.

## Special workspaces

> [!NOTE]
> You can define multiple named special workspaces, but only up to 97 may exist at one time.

A special workspace is what is called a "scratchpad" in some other places. It is a workspace that you can toggle on/off on any monitor.

For example, to move a window to a named special workspace you can use the following syntax:

> [!NOTE]
> **Scheme equivalents:** toggling → `(hl-workspace-toggle-special "special:magic")`; moving a window there → `(hl-window-move-to-workspace w "special:magic")` (the workspace is created if missing).

> [!NOTE]
> Dispatchers that only handle special workspaces, such as `hl.dsp.workspace.toggle_special()`, accept a name and apply the `special:` prefix themselves. Dispatchers that accept *any* workspace must be given the `special:` prefix in order to target the correct special workspace. The example above illustrates this.

## Executing with rules

The `exec_cmd` dispatcher supports adding rules. Please note some windows might work better, some worse. It records the PID of the spawned process and uses that. For example, if your process forks and then the fork opens a window, this will not work.

**Example**

> [!NOTE]
> **Not yet available in Scheme.** Executing a command with window-rule effects needs an exec-with-rules API that does not exist yet; `(hl-exec "cmd")` runs a plain command with no rule effects (tracked in the project TODO).

## set_prop

Props are any of the *dynamic effects* of Window Rules.

For example:

> [!NOTE]
> **Scheme equivalent:** `(hl-window-set-prop W PROP VAL)`.

Some props are set according to applied window-rule values:

- `border_color`: set from `active_border_color`, `inactive_border_color`
- `opacity`: set from `opacity`, `opacity_inactive`, `opacity_fullscreen`, `opacity_override`, `opacity_inactive_override`, `opacity_fullscreen_override`

## fullscreen_state

> [!NOTE]
> **Scheme equivalent:** `(hl-window-fullscreen-state W INTERNAL CLIENT LAYOUT-AWARE?)` — explicit internal and client modes (0 none / 1 max / 2 full). The plain toggles `(hl-window-fullscreen W)` and `(hl-window-maximize W)` also exist.

The `fullscreen_state` dispatcher decouples the state that Hyprland maintains for a window from the fullscreen state that is communicated to the client.

`internal` is a reference to the state maintained by Hyprland. `client` is a reference to the state that the application receives.

| Value | State | Description |
|---|---|---|
| -1 | Current | Maintains the current fullscreen state. |
| 0 | None | Window allocates the space defined by the current layout. |
| 1 | Maximized | Window takes up the entire working space, keeping the margins. |
| 2 | Fullscreen | Window takes up the entire screen. |

For example:

- `{internal = 2, client = 0}` fullscreens the application but pretends to the client that it is still in non-fullscreen mode. This can be useful to prevent Chromium-based browsers from going into presentation mode when they detect they have been fullscreened.
- `{internal = 0, client = 2}` keeps the window non-fullscreen, but pretends to the client that is is now in fullscreen mode.

### Restore client maximized state

This is not a user accessible mode, but a state that occurs when a client requests fullscreen when the internal mode of that window is maximized.

When this happens, the next request to un-fullscreen the window will cause the window to become maximized instead. A practical example of this is when you fullscreen a video you're watching on a maximized window.

### Fullscreen Handlers

Some layouts, like scrolling, provide their own fullscreen handling that overrides the default.

You can use both layout-handled and default-handled fullscreen modes in these layouts, via the `layout_aware` option in fullscreen dispatchers.

Scheme code cannot currently see which fullscreen handler a given window is using. For example, the Lua API allows:

> [!NOTE]
> **Not yet available in Scheme.** Querying the fullscreen handler of a window needs a `hl-window-fullscreen-handler` accessor that does not exist yet (tracked in the project TODO).
