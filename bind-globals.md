# Global hotkeys and binds

## Global Keybinds

### Classic

Yes, you heard that right, Hyprland does support global keybinds for *ALL* apps, including OBS, Discord, Firefox, etc.

> [!NOTE]
In Scheme:

```scheme
;; pass SUPER + F10 to OBS, focused or not
(hl-bind-add! (hl-make-bind (hl-kbd "s-F10") (lambda ()
    (let ((obs (hl-window-from "class:^com\\.obsproject\\.Studio$")))
      (when obs (hl-window-pass-shortcut! obs))))))
```

`(hl-window-from SELECTOR)` resolves a window by selector (anchored regex on `class:`/`title:`, plus `pid:`, `address:`, `floating`, ... — see [[scheme-utilities]]). The window handle drives `hl-window-pass-shortcut!` and `hl-window-send-shortcut!`, so global keybinds to *background* windows work from Scheme.

Let's take OBS as an example: the "Start/Stop Recording" keybind is set to SUPER + F10, to make it work globally, pass the press to the OBS window (matched with the window selector `class:com\.obsproject\.Studio`). `hl-window-pass-shortcut!` will pass the `PRESS` and `RELEASE` events by itself, no need for a release flag. This also means that push-to-talk will work flawlessly with one call, e.g. passing `mouse:276` (MOUSE5) to TeamSpeak 3.

You may also add shortcuts, where other keys are sent to the window — for example, send SUPER + F4 to OBS when SUPER + F10 is pressed, with `(hl-window-send-shortcut! OBS #:keys (hl-key "SUPER+F4"))`.

> [!WARNING]
> This works flawlessly with all native Wayland applications. However, Xwayland is a bit wonky. Make sure that what you're passing is a "global Xorg keybind", otherwise passing from a different Xwayland app may not work.

### D-Bus global shortcuts

> [!NOTE]
> This function will *only* work with XDPH.

Some applications may already support the GlobalShortcuts portal in xdg-desktop-portal. If that's the case, it's recommended to use the following method instead of `pass`:

Open your desired app and run `hyprctl globalshortcuts` in a terminal. This will give you a list of currently registered shortcuts with their descriptions.

Choose whichever you like, for example `coolApp:myToggle`, and bind it to whatever you want with the `global` dispatcher.

> [!NOTE]
> **Scheme equivalent:** `(hl-global "coolApp:myToggle")` inside a bind thunk.

---

*Upstream page: [Configuring — bind-globals](https://wiki.hypr.land/configuring/core/binds/globals/)*
