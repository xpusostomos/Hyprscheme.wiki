# Autostart

Autostarting apps is done with the start event: whatever you spawn there runs
once, when the session starts — and, importantly, does *not* re-run when you
reload the config.

```scheme
(hl-start-notification-add! (lambda ()
    (hl-exec "nm-applet")
    (hl-exec "waybar")))
```

> [!IMPORTANT]
> `hl-start-notification-add!` fires on the session's **first render frame**, which is
> before any handler registered later can see it. It therefore requires the
> plugin to be loaded at startup — add the plugin load line to your config
> (see the project README) instead of loading it with `hyprctl plugin load`
> after login. Handlers registered after startup never fire (matching
> upstream's `hyprland.start`).

Beware of the naive alternative: top-level `(hl-exec ...)` forms in
`hyprland.scm` run at startup, but they **re-run on every config reload**
(scheme state is rebuilt from the file each time), so every reload would
spawn the app again.

In the same vein, spawn processes on exit with `hl-shutdown-notification-add!` — e.g. to
stop user services started at startup. See more over at [[events]].

---

*Upstream page: [Configuring — autostart](https://wiki.hypr.land/configuring/core/autostart/)*
