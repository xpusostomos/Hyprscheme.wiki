# Scheme events

## Events

With the `hl-on-*` family of functions, you can define callbacks on events. You can register as many as you want.

```scheme
(hl-on-window-open (lambda (w)
  (hl-exec (string-append "notify-send 'Window opened: "
                          (hl-window-class w) "'"))))
```

Or, working with an event that passes a name:

```scheme
(hl-on-workspace-active (lambda (name)
  (hl-exec (string-append "notify-send 'Workspace: " name "'"))))
```

Handlers are registered during config load and re-registered on each reload.

## Available events

| Function | Fires when | Callback parameter |
|---|---|---|
| `(hl-on-window-open FN)` | a window is fully initialized with window rules applied | Window |
| `(hl-on-window-close FN)` | a window is closed (it may still be visible during its closing animation) | Window |
| `(hl-on-window-title FN)` | a window's title changes | Window |
| `(hl-on-window-class FN)` | a window's class changes | Window |
| `(hl-on-window-urgent FN)` | a window requests urgent state | Window |
| `(hl-on-window-pin FN)` | a window is pinned or unpinned | Window |
| `(hl-on-window-fullscreen FN)` | a window's fullscreen state changes | Window |
| `(hl-on-window-move-to-workspace FN)` | a window moves to a different workspace | Window |
| `(hl-on-window-active FN)` | the focused window changes | Window (or `#f` when no window has focus) |
| `(hl-on-window-minimize FN)` | a window is minimized (state `#t`) or restored (`#f`) | Window, Bool |
| `(hl-on-workspace-active FN)` | the active workspace on a monitor changes (not on initial activation) | String: workspace name |
| `(hl-on-submap FN)` | the active submap changes; an empty string means the default submap was restored | String: submap name |
| `(hl-on-start FN)` | the session starts (its first render frame) | — |
| `(hl-on-shutdown FN)` | just before Hyprland exits | — |
| `(hl-on-config-reloaded FN)` | the config has been reloaded and applied | — |

Window parameters in callbacks are window handles; query them with the `hl-window-*` functions — see [[scheme-utilities]] for the query API and [[code-snippets]] for examples.

> [!IMPORTANT]
> `hl-on-start` fires before any later registration can observe it: the
> plugin must be loaded at **startup** (the plugin load line in your config)
> for it to fire. Handlers registered after the session has started never
> fire — the same behavior as upstream's `hyprland.start`.
>
> `hl-on-config-reloaded` handlers fire on the reload *after* the one that
> registered them — register them in `hyprland.scm`, not from `hyprctl scheme`
> (a reload wipes handlers registered at runtime before it can reach them).

## Full Hyprland event list

Hyprland exposes the following events internally. The ones above have Scheme registration functions; the rest are planned (tracked in the project TODO):

| Event | Description | Parameters |
|---|---|---|
| window.bell | Emitted when a window rings the system bell, even if it's muted. | Window |
| window.open_early | Emitted when a window is created and mapped, but before window rules are applied. | Window |
| window.destroy | Emitted when a window is removed from the compositor. For windows with a close animation, fires after the animation completes. | Window |
| window.kill | Emitted when a window is forcefully killed via hyprctl kill. | Window |
| window.update_rules | Emitted when a window's rules are re-evaluated, e.g. when its title or class changes. | Window |
| layer.opened | Emitted when a layer surface is opened. | LayerSurface |
| layer.closed | Emitted when a layer surface is closed. | LayerSurface |
| monitor.added | Emitted when a monitor is connected and ready. | Monitor |
| monitor.removed | Emitted when a monitor is disconnected and removed. | Monitor |
| monitor.focused | Emitted when the active monitor changes. | Monitor |
| monitor.layout_changed | Emitted when the monitor arrangement changes. This occurs when a monitor is added or removed, a monitor's resolution or refresh rate is changed, or the config is reloaded with different rules. | None |
| workspace.special_active | Emitted when the opened special workspace on a monitor changes. Workspace of nil means no special workspace is open. | Workspace, Monitor |
| workspace.created | Emitted when a workspace is created. | Workspace |
| workspace.removed | Emitted when a workspace is removed. | Workspace |
| workspace.move_to_monitor | Emitted when a workspace is moved to a different monitor. | Workspace, Monitor |
| config.unload | Emitted just before the config is unloaded, i.e. on reload or shutdown, to close or save things before they are lost. | None |
| config.props_refreshed | Emitted when a prop refresh event is executed. | Bool: true if the prop refresh event is being executed as scheduled, false if executed prematurely |
| screenshare.state | Emitted when a screenshare session starts or stops. | Bool: Active, Integer: Type, String: Name |
| input.keyboard.key | Emitted when a key is pressed or released. | Integer: XKB keycode, Integer: Unix timestamp that the event occurred, Integer: Can be released (0), pressed (1), or repeated (2) |

---

*Upstream page: [Configuring — events](https://wiki.hypr.land/configuring/core/advanced-configuration/events/)*
