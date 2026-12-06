# Binds

> [!WARNING]
> **Keybind handlers must not block.** Scheme callbacks run on the compositor event loop. Avoid `system`, network I/O, clipboard tools (`wl-paste`, `xclip`), sleeps, and other long-running work inside bind thunks. Prefer `(hl-exec! ...)` for external commands — it spawns asynchronously, outside the bind callback. If you must probe the system from Scheme, bound the wait (for example with `timeout`). A hung or slow call freezes input and the entire desktop until it returns.

> [!TIP]
> If you are unsure of what your key's name/keysym/keycode is, you can use `wev` to find out.

## Basics

`hl-make-bind` takes a **list of key tokens** — the modifiers first, then the key — and a thunk, plus every option that is intrinsic to the binding (see [[bind-flags]]). `hl-bind-add!` then registers the bind object it returns, and takes only **placement** (`#:submap` and `#:submap-reset`, covered in [[submaps]]):

```scheme
(hl-bind-add! (hl-make-bind '(MOD ... KEY) THUNK [OPTIONS...]))
```

Build the token list with a helper, or write it out literally:

```scheme
(hl-bind-add! (hl-make-bind (hl-kbd "s-S-Q") (lambda () (hl-exec! "firefox"))))            ; emacs syntax
(hl-bind-add! (hl-make-bind (hl-key "SUPER+SHIFT+Q") (lambda () (hl-exec! "firefox")))) ; lua syntax
(hl-bind-add! (hl-make-bind '("SUPER" "SHIFT" "Q") (lambda () (hl-exec! "firefox"))))   ; the raw list
```

The tokens are key-name strings exactly as Hyprland spells them — `"SUPER"`, `"ALT"`, `"Q"`, `"RETURN"`, `"code:28"`, `"mouse:272"` — with the **last token as the key** and the rest as modifiers. `THUNK` is a zero-argument lambda that runs when the bind fires. Options are covered on the [[bind-flags]] page.

There is no two-string shorthand: the parser interprets nothing, and modifiers live in the same explicit list as the key. A modless key is a one-element list — `(hl-kbd "g")` → `("g")`. If you miss the shorthand, it's a small wrapper on top:

```scheme
(define (bind-keys mods key thunk . opts)
  ;; MODS is "SUPER SHIFT" (or "" for none) — split it on single spaces
  (define (words s)
    (let loop ((i 0) (start 0) (acc '()))
      (if (= i (string-length s))
        (reverse (cons (substring s start i) acc))
        (if (char=? (string-ref s i) #\space)
          (loop (+ i 1) (+ i 1) (cons (substring s start i) acc))
          (loop (+ i 1) start acc)))))
  (hl-bind-add! (apply hl-make-bind
                       (append (if (string=? mods "") '() (words mods)) (list key))
                       thunk opts)))
```

**Examples**

```scheme
;; bind to an anonymous function with logic inside
(hl-bind-add! (hl-make-bind (hl-kbd "s-S-x") (lambda ()
    ;; more logic...
    (let ((w (hl-active-window)))
      (when w (hl-window-float-set! w))))))
```

## Key specification helpers

Two functions convert key specification strings into the token **list** `hl-make-bind` expects:

### hl-kbd — emacs syntax

`hl-kbd` parses the emacs key notation you already know:

```scheme
(hl-kbd "C-M-a")      ; → ("CTRL" "ALT" "a")
(hl-kbd "C-x")        ; → ("CTRL" "x")
(hl-kbd "s-a")        ; → ("SUPER" "a")
(hl-kbd "RET")        ; → ("Return")
(hl-kbd "SPC")        ; → ("space")
(hl-kbd "ESC")        ; → ("Escape")
(hl-kbd "<f1>")       ; → ("f1") — matching is case-insensitive, see below
(hl-kbd "S-<left>")   ; → ("SHIFT" "left")
(hl-kbd "<kp-1>")     ; → ("kp_1")
(hl-kbd "C--")        ; → ("CTRL" "-")
```

Modifier prefixes: `C` (Control), `M` (Meta/Alt), `S` (Shift), `s` (Super), `A` (Alt), `H` (Hyper/MOD3). Dash-separated, consumed greedily from the left; the remainder is the key. The remainder is always the key — even when it spells like a modifier letter: `(hl-kbd "s-M")` is Super+M, not Super+Alt. For a pure modifier list (no key), end the spec with a dash — `(hl-kbd "C-M-")` → `("CTRL" "ALT")`. Special names: `RET`→Return, `SPC`→space, `ESC`→Escape, `TAB`→Tab, `DEL`→Delete, `LFD`→Return. Bracketed names have the brackets stripped and dashes replaced with underscores: `<f1>`→`"f1"`, `<left>`→`"left"`, `<kp-1>`→`"kp_1"`. Hyprland resolves key names case-insensitively, so `"f1"` and `"F1"` bind the same keysym — emacs' lowercase spelling is safe.

Mouse events map to Hyprland's `mouse:CODE` format: `<down-mouse-1>`→mouse:272, `<down-mouse-2>`→mouse:274 (middle), `<down-mouse-3>`→mouse:273 (right), `<mouse-4>`→mouse:275, `<mouse-5>`→mouse:276. Modifiers combine as usual: `(hl-kbd "C-<down-mouse-1>")` → CTRL+left button.

Both return a **list of key tokens** — the last element is the key, the rest are modifiers.

### hl-key — lua/hyprland syntax

`hl-key` parses the Hyprland bind display format:

```scheme
(hl-key "SUPER+SHIFT+Q")     ; → ("SUPER" "SHIFT" "Q")
(hl-key "SUPER + ALT + F1")  ; → ("SUPER" "ALT" "F1") — spaces around + are trimmed
(hl-key "Q")                 ; → ("Q")
```

Both return the token **list** `hl-make-bind` expects — pass it directly.

## Uncommon syms / binding with a keycode

See the xkbcommon-keysyms.h header for all the keysyms. The name you should use is the segment after `XKB_KEY_`.

To bind a keycode, use the `code:` prefix before the key. For example:

```scheme
(hl-bind-add! (hl-make-bind (hl-kbd "s-code:28") (lambda () (hl-exec! "amongus"))))
```

will bind `SUPER + T`, since `T` is keycode 28.

## Binding modkeys only

To bind only a modkey, use the appropriate keysym name as the key, with no modifiers — `(hl-kbd "Alt_L")` → `("Alt_L")`. Usually it is a `MOD` key, suffixed with `_L` or `_R`. When a keysym is used, the order in which keys are pressed matters because keys are no longer treated as modifiers — the order of the tokens you pass is the order they are registered in.

**Examples**

```scheme
;; bind `amongus` to left alt
(hl-bind-add! (hl-make-bind (hl-kbd "Alt_L") (lambda () (hl-exec! "amongus"))))

;; bind left super with left alt to open kitty
;; (Super_L is a key name, not an emacs modifier — write the list literally)
(hl-bind-add! (hl-make-bind '("Super_L" "Alt_L") (lambda () (hl-exec! "kitty"))))
```

## Multiple binds to one key

> [!WARNING]
> The keybinds will be executed top to bottom, in the order they were written.

You can trigger multiple actions with the same keybind by putting them all in the same thunk:

```scheme
;; notify and float the focused window with one press
(hl-bind-add! (hl-make-bind (hl-kbd "s-Tab") (lambda ()
    (let ((w (hl-active-window)))
      (when w (hl-window-float-set! w)))
    (hl-exec! "notify-send 'toggled'"))))
```

> [!NOTE]
> The example above, in Scheme:

```scheme
;; To switch between windows in a floating workspace:
(hl-bind-add! (hl-make-bind (hl-kbd "s-Tab") (lambda ()
    ;; Change focus to another window, bring it to the top
    (hl-window-cycle!)
    (hl-window-zorder-set! #f 'top))))
```

## Unbind

`hl-bind-add!` returns an **`hl-bind` record** — the bind's handle, carrying the token list and the thunk. To unbind, pass it back:

```scheme
;; assign the bind to a variable
(define move-left (hl-bind-add! (hl-make-bind (hl-kbd "s-l") (lambda () (hl-exec! "notify-send 'left'")))))

;; unbind exactly this bind
(hl-unbind! move-left)
```

The record is the whole association: `hl-unbind!` finds the bind by its handle even if other binds share the same key, and the handle becomes inert once its bind is unbound (or dies at reload).

Unbinding *by key* removes all binds registered on a key string:

```scheme
(hl-unbind-key! "SUPER L")     ; removes all SUPER+L binds
(hl-unbind-key! "C-M-x")       ; removes all CTRL+ALT+x binds
```

Matching is case-insensitive and whitespace-insensitive — `"super l"` works the same as `"SUPER L"`. Returns `#t` if binds were removed, `#f` if none matched.

Note that all binds are cleared and re-registered on every config (re)load, so unbinding is mainly useful for binds created dynamically (e.g. from `hyprctl scheme`).

## XKB options

To change the behavior of some keys, use `kb_options`.

To view all available options, run:

```sh
cat /usr/share/X11/xkb/rules/base.lst
```

In Scheme (they are config options):

```scheme
(hl-config-add! "input:kb_options" "ctrl:nocaps")     ; Caps Lock → Ctrl
(hl-config-add! "input:kb_options" "caps:swapescape") ; swap Caps and Escape
```

## Binding quirks

### Conditional bind resolution at bind time

Code outside the thunk runs once, when the config loads; code inside the thunk runs on each keypress. This bind computes its condition once at load time:

```scheme
;; the condition is evaluated ONCE, when the config loads:
(let ((foot-focused? (and (hl-active-window)
        (equal? (hl-window-class (hl-active-window)) "foot"))))
  (hl-bind-add! (hl-make-bind (hl-kbd "s-l") (lambda ()
      (if foot-focused?
        (hl-exec! "notify-send 'foot was focused at load time'")
        (hl-exec! "foot"))))))
```

To make the decision on each keypress instead, put the logic inside the thunk:

```scheme
(hl-bind-add! (hl-make-bind (hl-kbd "s-l") (lambda ()
    (let ((foot-focused? (and (hl-active-window)
            (equal? (hl-window-class (hl-active-window)) "foot"))))
      (if foot-focused?
        (hl-exec! "notify-send 'foot is focused'")
        (hl-exec! "foot"))))))
```

This is the same distinction the Lua docs draw between a dispatcher evaluated at bind time and a function evaluated at dispatch time — in Scheme the thunk boundary makes it explicit.

### Auto-consuming binds

With the `#:auto-consuming` bind option ([[bind-flags]]), a binding decides whether the keypress is passed on to the focused window. The rule is the thunk's return value — the plain forms are `#f` (**decline** — the key is passed to the window) and anything else (**handled**, the key is consumed). For full control, return a **plist** instead:

| the thunk returns | meaning |
|---|---|
| `#f` | decline — the key passes to the focused window; a repeating timer stops |
| `#t` or any other value | handled — the key is consumed |
| `'(pass-event #t)` | handled **and** the key is still forwarded to the focused window |
| `'(ok #f 'error "...")` | explicit decline, with an error message for the log |
| `'(request-release #t)` | handled, and the release event is requested (click/drag/long-press binds) |

`'ok` defaults to `#t` when a plist omits it, and unknown fields are ignored.

```scheme
;; press-and-let-through: only claim the key when we actually did something
(hl-bind-add! (hl-make-bind (hl-kbd "s-x") (lambda () #f) #:auto-consuming #t))

;; claim the key but still let the window see it
(hl-bind-add! (hl-make-bind (hl-kbd "s-x") (lambda () '(pass-event #t)) #:auto-consuming #t))
```

A thunk that errors is treated as declined too.

The related options cover other pass-through shapes: `#:non-consuming` (the bind fires but never consumes) and `#:transparent` (a pressed key passes through even when the bind matches).

### Binding to keys handled by systemd-logind

Normally, systemd-logind will handle hardware events such as the power button or lid switch. While this can be disabled globally by editing its config file, a better option is to block that handling specifically while Hyprland is running.

This can be accomplished using `systemd-inhibit`. For example, you might launch Hyprland via `systemd-inhibit --what=handle-power-key Hyprland`, and then create a bind to the relevant key event (`XF86PowerOff` in this case).

---

*Upstream page: [Configuring — binds](https://wiki.hypr.land/configuring/core/binds/)*
