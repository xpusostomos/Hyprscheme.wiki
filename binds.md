# Binds

> [!WARNING]
> **Keybind handlers must not block.** Scheme callbacks run on the compositor event loop. Avoid `system`, network I/O, clipboard tools (`wl-paste`, `xclip`), sleeps, and other long-running work inside bind thunks. Prefer `(hl-exec ...)` for external commands — it spawns asynchronously, outside the bind callback. If you must probe the system from Scheme, bound the wait (for example with `timeout`). A hung or slow call freezes input and the entire desktop until it returns.

> [!TIP]
> If you are unsure of what your key's name/keysym/keycode is, you can use `wev` to find out.

## Basics

Basic syntax is:

```scheme
(hl-bind MODS KEY THUNK [OPTIONS...])
```

`MODS` is a string of space-separated modifier names (`"SUPER"`, `"SUPER SHIFT"`, `""` for none), `KEY` is the key name (`"Q"`, `"RETURN"`, `"code:28"`, `"mouse:272"`), and `THUNK` is a zero-argument lambda that runs when the bind fires. Options are covered on the [[bind-flags]] page.

**Examples**

```scheme
;; bind SUPER + SHIFT + Q to open Firefox
(hl-bind "SUPER SHIFT" "Q" (lambda () (hl-exec "firefox")))

;; bind to an anonymous function with logic inside
(hl-bind "SUPER SHIFT" "X" (lambda ()
  ;; more logic...
  (let ((w (hl-active-window)))
    (when w (hl-window-float w)))))
```

## Uncommon syms / binding with a keycode

See the xkbcommon-keysyms.h header for all the keysyms. The name you should use is the segment after `XKB_KEY_`.

To bind a keycode, use the `code:` prefix before the key. For example:

```scheme
(hl-bind "SUPER" "code:28" (lambda () (hl-exec "amongus")))
```

will bind `SUPER + T`, since `T` is keycode 28.

## Binding modkeys only

To bind only a modkey, use the appropriate keysym name as the key, with empty mods. Usually it is a `MOD` key, suffixed with `_L` or `_R`. When a keysym is used, the order in which keys are pressed matters because keys are no longer treated as modifiers — the order of the tokens you pass is the order they are registered in.

**Examples**

```scheme
;; bind `amongus` to left alt
(hl-bind "" "Alt_L" (lambda () (hl-exec "amongus")))

;; bind left super with left alt to open kitty
(hl-bind "Super_L" "Alt_L" (lambda () (hl-exec "kitty")))
```

## Multiple binds to one key

> [!WARNING]
> The keybinds will be executed top to bottom, in the order they were written.

You can trigger multiple actions with the same keybind by putting them all in the same thunk:

```scheme
;; notify and float the focused window with one press
(hl-bind "SUPER" "Tab" (lambda ()
  (let ((w (hl-active-window)))
    (when w (hl-window-float w)))
  (hl-exec "notify-send 'toggled'")))
```

> [!NOTE]
> The upstream example in Scheme:

```scheme
;; To switch between windows in a floating workspace:
(hl-bind "SUPER" "Tab" (lambda ()
  ;; Change focus to another window, bring it to the top
  (hl-window-cycle)
  (hl-window-zorder #f 'top)))
```

## Unbind

`hl-bind` returns an id. To unbind, pass that id to `hl-unbind`:

```scheme
;; assign the bind to a variable
(define move-left (hl-bind "SUPER" "L" (lambda () (hl-exec "notify-send 'left'"))))

;; unbind it
(hl-unbind move-left)
```

Note that all binds are cleared and re-registered on every config (re)load, so unbinding is mainly useful for binds created dynamically (e.g. from `hyprctl scheme`).

> [!NOTE]
> **Not yet available in Scheme.** Unbinding *by key* (upstream's `hl.unbind("key")`, removing all binds registered on a key) has no Scheme equivalent yet (tracked in the project TODO).

## XKB options

To change the behavior of some keys, use `kb_options`.

To view all available options, run:

```sh
cat /usr/share/X11/xkb/rules/base.lst
```

> [!NOTE]
> **Not yet available in Scheme.** `kb_options` are a config option — setting them from Scheme needs a `hl-config` API that does not exist yet (tracked in the project TODO); they are currently set on the Lua side of your config. For example, `kb_options = "ctrl:nocaps"` remaps Caps Lock to Ctrl, and `kb_options = "caps:swapescape"` swaps Caps Lock and Escape.

## Binding quirks

### Conditional bind resolution at bind time

Code outside the thunk runs once, when the config loads; code inside the thunk runs on each keypress. This bind computes its condition once at load time:

```scheme
;; the condition is evaluated ONCE, when the config loads:
(let ((foot-focused? (and (hl-active-window)
                          (equal? (hl-window-class (hl-active-window)) "foot"))))
  (hl-bind "SUPER" "L" (lambda ()
    (if foot-focused?
        (hl-exec "notify-send 'foot was focused at load time'")
        (hl-exec "foot")))))
```

To make the decision on each keypress instead, put the logic inside the thunk:

```scheme
(hl-bind "SUPER" "L" (lambda ()
  (let ((foot-focused? (and (hl-active-window)
                            (equal? (hl-window-class (hl-active-window)) "foot"))))
    (if foot-focused?
        (hl-exec "notify-send 'foot is focused'")
        (hl-exec "foot")))))
```

This is the same distinction the Lua docs draw between a dispatcher evaluated at bind time and a function evaluated at dispatch time — in Scheme the thunk boundary makes it explicit.

### Auto-consuming binds

> [!NOTE]
> **Not yet available in Scheme.** Upstream's `auto_consuming` flag and the `return { ok = false }` protocol (passing the keypress to the window when the action didn't succeed) have no Scheme equivalent yet (tracked in the project TODO). The `'transparent` and `'non-consuming` bind options ([[bind-flags]]) cover related pass-through behavior.

### Binding to keys handled by systemd-logind

Normally, systemd-logind will handle hardware events such as the power button or lid switch. While this can be disabled globally by editing its config file, a better option is to block that handling specifically while Hyprland is running.

This can be accomplished using `systemd-inhibit`. For example, you might launch Hyprland via `systemd-inhibit --what=handle-power-key Hyprland`, and then create a bind to the relevant key event (`XF86PowerOff` in this case).
