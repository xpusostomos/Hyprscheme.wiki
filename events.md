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
| `(hl-on-window-destroy FN)` | a window is removed from the compositor (for windows with a close animation: after it completes) | — |
| `(hl-on-config-reloaded FN)` | the config has been reloaded and applied | — |
| `(hl-on-config-unload FN)` | just before a config reload (upstream maps `config.unload` onto `preReload`) | — |
| `(hl-on-layer-open FN)` | a layer surface is opened | String: layer namespace |
| `(hl-on-layer-close FN)` | a layer surface is closed | String: layer namespace |
| `(hl-on-screenshare-state FN)` | a screenshare session starts or stops | Bool: active, Int: type, String: name |
| `(hl-on-keyboard-key FN)` | a key is pressed, released or repeated — **high-frequency, keep handlers trivial** (observe-only: Scheme listeners never intercept) | Int: xkb keycode (+8), Int: timestamp ms, Int: 0 released / 1 pressed / 2 repeated |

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
>
> `hl-on-window-destroy` is the one window event with a **zero-argument**
> callback — upstream delivers nil here (the bus event is a weak window ref).
> Window identity belongs to `hl-on-window-close`, which gets a live handle.

(no events remain unwired — the Scheme surface covers the full upstream
event bus. See the project TODO for future extension candidates.)

---

*Upstream page: [Configuring — events](https://wiki.hypr.land/configuring/core/advanced-configuration/events/)*
