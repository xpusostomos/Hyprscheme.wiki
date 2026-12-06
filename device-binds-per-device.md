# Per-device binds

## Per-Device Binds

You can set keybinds to be device specific with the `#:devices` bind option, which takes a list of device names, together with the `#:device-inclusive` flag.

If the flag is set to `#t`, only devices specified in the list are capable of triggering the keybind. If set to `#f`, all devices except those specified can trigger the keybind. If the flag is not present, it defaults to true.

The device list is a Scheme list of strings. Device tags (set via a per-device config) may also be used in place of device names.

### Examples

```scheme
(hl-bind-add! (hl-make-bind (hl-kbd "s-q") (lambda () (hl-exec! "kitty")) #:device-inclusive #t #:devices '("device1" "device2")))
```

```scheme
;; Only example-keyboard-1 can use this bind
(hl-bind-add! (hl-make-bind (hl-kbd "s-Q") (lambda () (hl-exec! "kitty")) #:device-inclusive #t #:devices '("example-keyboard-1")))
```

Exclusive binds are the default polarity in Scheme: with `#:devices` set and no `#:device-inclusive #t`, the bind triggers on every device **except** the listed ones.

```scheme
;; triggers on every keyboard EXCEPT the gamepad
(hl-bind-add! (hl-make-bind (hl-kbd "ESCAPE") (lambda () (hl-exec! "notify-send 'esc'"))
  #:devices '("my-gamepad")))
```

Add `#:device-inclusive #t` to restrict the bind to the listed devices only.

You can check device names with `hyprctl devices`.

---

*Upstream page: [Configuring — device-binds-per-device](https://wiki.hypr.land/configuring/core/binds/devices/per-device/)*
