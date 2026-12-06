# Switches

## Switches

> [!WARNING]
> Systemd-logind's `HandleLidSwitch` settings in `logind.conf` may conflict with Hyprland's laptop lid switch configurations.

> [!TIP]
> If you want to have switches operate as normal, but override them only when Hyprland is running, use `systemd-inhibit`. For example, you might launch Hyprland via `systemd-inhibit --what=handle-lid-switch Hyprland`, so that systemd-logind will ignore the switch while it is running.

Switches are useful for binding events like closing and opening a laptop's lid. To view available switches, use `hyprctl devices`.

### Examples

```scheme
;; Trigger when the switch is toggled.
(hl-bind-add! (hl-make-bind (hl-kbd "switch:[switch name]") (lambda () (hl-exec! "swaylock")) #:locked #t))
;; Trigger when the switch is turning on.
(hl-bind-add! (hl-make-bind (hl-kbd "switch:on:[switch name]") (lambda () (hl-exec! "notify-send 'yooo'")) #:locked #t))
;; Trigger when the switch is turning off.
(hl-bind-add! (hl-make-bind (hl-kbd "switch:off:[switch name]") (lambda () (hl-exec! "notify-send 'among us'")) #:locked #t))
```

---

*Upstream page: [Configuring — bind-switches](https://wiki.hypr.land/configuring/core/binds/switches/)*
