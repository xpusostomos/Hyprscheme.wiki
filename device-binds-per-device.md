# Per-device binds

## Per-Device Binds

You can set keybinds to be device specific with the `'devices` bind option, which takes a list of device names, together with the `'device-inclusive` flag.

If the flag is set to `#t`, only devices specified in the list are capable of triggering the keybind. If set to `#f`, all devices except those specified can trigger the keybind. If the flag is not present, it defaults to true.

The device list is a Scheme list of strings. Device tags (set via a per-device config) may also be used in place of device names.

### Examples

```scheme
(hl-bind MODS KEY (lambda () ...) 'device-inclusive #t 'devices '("device1" "device2"))
```

```scheme
;; Only example-keyboard-1 can use this bind
(hl-bind "SUPER" "Q" (lambda () (hl-exec "kitty")) 'device-inclusive #t 'devices '("example-keyboard-1"))
```

> [!NOTE]
> **Not yet available in Scheme.** Exclusive binds (upstream `device = { inclusive = false, ... }`, triggering on every device except the listed ones) are not exposed yet — the Scheme API only documents the `'device-inclusive #t` form (tracked in the project TODO).

You can check device names with `hyprctl devices`.
