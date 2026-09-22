# Scheme events

## Events

With the `hl-*-notification-add!` family of functions, you can define callbacks on events. You can register as many as you want. Each returns an **`hl-event` record** — the subscription handle; the handler lives inside the connection and dies with it at reload (or earlier, via `hl-notification-remove!`).

```scheme
(hl-window-open-notification-add! (lambda (w)
    (hl-exec (string-append "notify-send 'Window opened: "
        (hl-window-class w) "'"))))
```

Or, working with an event that passes a name:

```scheme
(hl-workspace-active-notification-add! (lambda (name)
    (hl-exec (string-append "notify-send 'Workspace: " name "'"))))
```

Handlers are registered during config load and re-registered on each reload.

Each function returns an **`hl-event` record** — the subscription handle (upstream's `HL.EventSubscription`). Two operations on it:

- `(hl-notification-remove! rec)` — unlisten: the handler is disconnected now, ahead of the next reload (upstream `subscription:remove()`). Returns `#t`; a second cancel returns `#f` (the record is inert).
- `(hl-notification-active? rec)` — still connected? (upstream `subscription:is_active()`)

```scheme
;; listen for one window, then unlisten
(define sub (hl-window-open-notification-add!
               (lambda (w) (hl-notify! "first window!" 3000))))
(hl-notification-remove! sub)
```

## Available events

| Function | Fires when | Callback parameter |
|---|---|---|---|
| `(hl-window-open-notification-add! FN)` <br> *from lua `hl.on("window.open")`* | a window is fully initialized with window rules applied | Window |
| `(hl-window-open-early-notification-add! FN)` <br> *from lua `hl.on("window.open_early")`* | a window is mapped, before window rules are applied | Window |
| `(hl-window-close-notification-add! FN)` <br> *from lua `hl.on("window.close")`* | a window is closed (it may still be visible during its closing animation) | Window |
| `(hl-window-title-notification-add! FN)` <br> *from lua `hl.on("window.title")`* | a window's title changes | Window |
| `(hl-window-class-notification-add! FN)` <br> *from lua `hl.on("window.class")`* | a window's class changes | Window |
| `(hl-window-urgent-notification-add! FN)` <br> *from lua `hl.on("window.urgent")`* | a window requests urgent state | Window |
| `(hl-window-pin-notification-add! FN)` <br> *from lua `hl.on("window.pin")`* | a window is pinned or unpinned | Window |
| `(hl-window-fullscreen-notification-add! FN)` <br> *from lua `hl.on("window.fullscreen")`* | a window's fullscreen state changes | Window |
| `(hl-window-move-to-workspace-notification-add! FN)` <br> *from lua `hl.on("window.move_to_workspace")`* | a window moves to a different workspace | Window |
| `(hl-window-active-notification-add! FN)` <br> *from lua `hl.on("window.active")`* | the focused window changes | Window (or `#f` when no window has focus) |
| `(hl-window-minimize-notification-add! FN)` <br> *from lua `hl.on("window.minimize")`* | a window is minimized (state `#t`) or restored (`#f`) | Window, Bool |
| `(hl-window-kill-notification-add! FN)` <br> *from lua `hl.on("window.kill")`* | a window is forcefully killed | Window |
| `(hl-window-bell-notification-add! FN)` <br> *from lua `hl.on("window.bell")`* | a window rings the system bell | Window |
| `(hl-window-update-rules-notification-add! FN)` <br> *from lua `hl.on("window.update_rules")`* | a window's rules are re-evaluated | Window |
| `(hl-window-destroy-notification-add! FN)` <br> *from lua `hl.on("window.destroy")`* | a window is removed from the compositor (for windows with a close animation: after it completes) | — |
| `(hl-workspace-active-notification-add! FN)` <br> *from lua `hl.on("workspace.active")`* | the active workspace on a monitor changes (not on initial activation) | String: workspace name |
| `(hl-workspace-created-notification-add! FN)` <br> *from lua `hl.on("workspace.created")`* | a workspace is created | Workspace |
| `(hl-workspace-removed-notification-add! FN)` <br> *from lua `hl.on("workspace.removed")`* | a workspace is removed | Workspace (born dead) |
| `(hl-workspace-special-active-notification-add! FN)` <br> *from lua `hl.on("workspace.special_active")`* | the special workspace open on a monitor changes | Workspace (or `#f`), Monitor |
| `(hl-workspace-move-to-monitor-notification-add! FN)` <br> *from lua `hl.on("workspace.move_to_monitor")`* | a workspace moves to a different monitor | Workspace, Monitor |
| `(hl-monitor-added-notification-add! FN)` <br> *from lua `hl.on("monitor.added")`* | a monitor is added | Monitor |
| `(hl-monitor-removed-notification-add! FN)` <br> *from lua `hl.on("monitor.removed")`* | a monitor is removed | Monitor |
| `(hl-monitor-focused-notification-add! FN)` <br> *from lua `hl.on("monitor.focused")`* | the focused monitor changes | Monitor |
| `(hl-monitor-layout-changed-notification-add! FN)` <br> *from lua `hl.on("monitor.layout_changed")`* | the monitor arrangement changes | — |
| `(hl-submap-notification-add! FN)` <br> *from lua `hl.on("keybinds.submap")`* | the active submap changes; an empty string means the default submap was restored | String: submap name |
| `(hl-start-notification-add! FN)` <br> *from lua `hl.on("hyprland.start")`* | the session starts (its first render frame) | — |
| `(hl-shutdown-notification-add! FN)` <br> *from lua `hl.on("hyprland.shutdown")`* | just before Hyprland exits | — |
| `(hl-config-reloaded-notification-add! FN)` <br> *from lua `hl.on("config.reloaded")`* | the config has been reloaded and applied | — |
| `(hl-config-unload-notification-add! FN)` <br> *from lua `hl.on("config.unload")`* | just before a config reload (upstream maps `config.unload` onto `preReload`) | — |
| `(hl-config-props-refreshed-notification-add! FN)` <br> *from lua `hl.on("config.props_refreshed")`* | a scheduled prop refresh has run | Bool: `#t` when ran as scheduled |
| `(hl-layer-open-notification-add! FN)` <br> *from lua `hl.on("layer.opened")`* | a layer surface is opened | String: layer namespace |
| `(hl-layer-close-notification-add! FN)` <br> *from lua `hl.on("layer.closed")`* | a layer surface is closed | String: layer namespace |
| `(hl-screenshare-state-notification-add! FN)` <br> *from lua `hl.on("screenshare.state")`* | a screenshare session starts or stops | Bool: active, Int: type, String: name |
| `(hl-keyboard-key-notification-add! FN)` <br> *from lua `hl.on("input.keyboard.key")`* | a key is pressed, released or repeated — **high-frequency, keep handlers trivial** (observe-only: Scheme listeners never intercept) | Int: xkb keycode (+8), Int: timestamp ms, Int: 0 released / 1 pressed / 2 repeated |

Window parameters in callbacks are window handles; query them with the `hl-window-*` functions — see [[scheme-utilities]] for the query API and [[code-snippets]] for examples.

> [!IMPORTANT]
> `hl-start-notification-add!` fires before any later registration can observe it: the
> plugin must be loaded at **startup** (the plugin load line in your config)
> for it to fire. Handlers registered after the session has started never
> fire — the same behavior as upstream's `hyprland.start`.
>
> `hl-config-reloaded-notification-add!` handlers fire on the reload *after* the one that
> registered them — register them in `hyprland.scm`, not from `hyprctl scheme`
> (a reload wipes handlers registered at runtime before it can reach them).
>
> `hl-window-destroy-notification-add!` is the one window event with a **zero-argument**
> callback — upstream delivers nil here (the bus event is a weak window ref).
> Window identity belongs to `hl-window-close-notification-add!`, which gets a live handle.

(no events remain unwired — the Scheme surface covers the full upstream
event bus. See the project TODO for future extension candidates.)

---

*Upstream page: [Configuring — events](https://wiki.hypr.land/configuring/core/advanced-configuration/events/)*
