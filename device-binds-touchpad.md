# Touchpad

## Touchpad

As clicking and moving the mouse on a touchpad is unergonomic, you can also use keyboard keys instead of mouse clicks.

> [!NOTE]
> In Scheme:

```scheme
(hl-bind-add! (hl-make-bind (hl-kbd "s-CTRL_L") (lambda () (hl-mouse-action! "drag")) #:mouse #t))
(hl-bind-add! (hl-make-bind (hl-kbd "s-ALT_L")  (lambda () (hl-mouse-action! "resize")) #:mouse #t))
```

---

*Upstream page: [Configuring — device-binds-touchpad](https://wiki.hypr.land/configuring/core/binds/devices/touchpad/)*
