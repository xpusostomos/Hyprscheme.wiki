# Scheme code snippets

## Code snippets

Code snippets provided on this page may prove useful as inspiration or straight-up copy-paste.

### Per-layout binds

> [!NOTE]
> **Not yet available in Scheme.** This recipe reads the active workspace's layout and sends layout messages — `(hl-layout-msg ...)` exists, but the active-workspace *query* it needs does not yet (tracked in the project TODO).

### Minimize windows using special workspaces

This approach uses special workspaces to mimic the “minimize window” function, by using a single keybind to toggle the minimized state. Note that one keybind can only handle one window.

> [!NOTE]
> **Not yet available in Scheme.** Toggling a “minimized” state needs window tags and the window-move dispatcher; the only window actions in Scheme are the `hl-window-*` functions (tracked in the project TODO).

### Smart gaps

To replicate “smart gaps”/“no gaps when only” from other WMs/compositors:

> [!NOTE]
> **Not yet available in Scheme.** Setting workspace and window rules needs a rules API that does not exist yet (tracked in the project TODO) — configure these rules on the Lua side for now.

#### Smart gaps (ignoring special workspaces)

You can combine workspace selectors for more fine-grained control, for example, to ignore special workspaces:

> [!NOTE]
> **Not yet available in Scheme.** Same as above — no rules API yet (tracked in the project TODO).

### Float browsers’ extension windows

All known browsers have the annoying “feature” of setting extension window titles to the browser’s own name. This function listens to opened windows and floats the matches:

> [!NOTE]
> **Not yet available in Scheme.** The recipe hinges on a window title-change event, which Scheme does not have yet (only window open/close, workspace activation and submap); the resize/center actions themselves exist (`hl-window-resize`, `hl-window-center`) (tracked in the project TODO).

### Open Tor Browser and Mullvad Browser at their default window size

Tor Browser and Mullvad Browser open at a window size shared by all their users, so nobody stands out by screen dimensions. A tiled, maximized, or fullscreen window has a size of its own, and the browser letterboxes it to compensate. See the Tor Browser 9.0 release notes and TZP.

Float them so they keep their default size:

> [!NOTE]
> **Not yet available in Scheme.** Creating window rules needs a rules API that does not exist yet (tracked in the project TODO).

Do not add a `size` rule for these windows.

### Config versioning

Some updates add breaking changes, which can be anticipated by looking at the Hyprland version.

You can make your configs conditional by checking the Hyprland version, e.g.:

> [!NOTE]
> **Not yet available in Scheme.** There is no version query, config setter, or notification API in Scheme yet (tracked in the project TODO).

### “Starts with” helper function

```scheme
(define (starts-with str prefix)
  (and (>= (string-length str) (string-length prefix))
       (string=? (substring str 0 (string-length prefix)) prefix)))
```

### Toggle animations/blur/etc hotkey

Easily toggling animations and other effects with a bind could be useful for temporarily having less distractions, or for saving battery on a laptop:

> [!NOTE]
> **Not yet available in Scheme.** Reading and setting config options needs `hl-config`-style APIs that do not exist yet (tracked in the project TODO).

### Per workspace layouts

You can use workspace rules to set per-workspace layouts:

> [!NOTE]
> **Not yet available in Scheme.** Setting workspace rules needs a rules API that does not exist yet (tracked in the project TODO).

### Cycle layout for current workspace

To change the layout of the current workspace, you can use this bind:

> [!NOTE]
> **Not yet available in Scheme.** Querying the active workspace and its layout, and setting workspace rules, are not possible in Scheme yet (tracked in the project TODO).

### Windows Magnifier-like cursor zoom

These binds adjust the zoom factor, which zooms into your entire screen and moves to keep the cursor in view. This acts similarly to Windows Magnifier, in its full-screen mode.

> [!NOTE]
> **Not yet available in Scheme.** Reading and setting config options (`cursor:zoom_factor`) needs config APIs that do not exist yet (tracked in the project TODO).

### Move focus between tiled and floating windows

This functions similarly to the i3 `focus mode_toggle` bind.

```scheme
(hl-bind "SUPER" "space" (lambda ()
  (if (and (hl-active-window) (hl-window-floating? (hl-active-window)))
      (hl-window-cycle 'tiled)
      (hl-window-cycle 'floating)))
  'description "Switch focus between tiled and floating windows")
```

## Vim-like keymaps

Hyprland has so many features that you might run out of keys on your keyboard if you want to bind them all. Rest assured, you can utilize submaps to create keymaps if you want more, and they’re also easier to press than a single bind with many modidiers.

Here’s an example of managing window groups this way:

In Scheme, the whole recipe translates:

```scheme
(hl-bind "SUPER" "G" (lambda () (hl-enter-submap "group_management"))
         'description "Enter a group management submap")

;; each action bind runs its action, then returns to the global submap
(hl-submap "group_management"
  (lambda ()
    (define (map-g key thunk description)
      (hl-bind "" key (lambda () (thunk) (hl-exit-submap)) 'description description))

    (map-g "g" (lambda () (hl-group-toggle #f)) "Toggle window group")

    (map-g "h" (lambda () (hl-window-into-group #f "l")) "Move window into a group on the left")
    (map-g "j" (lambda () (hl-window-into-group #f "d")) "Move window into a group on the bottom")
    (map-g "k" (lambda () (hl-window-into-group #f "u")) "Move window into a group on the top")
    (map-g "l" (lambda () (hl-window-into-group #f "r")) "Move window into a group on the right")

    (map-g "e" (lambda () (hl-window-out-of-group #f "l")) "Move window out of group")

    (map-g "n" (lambda () (hl-group-cycle #f)) "Next window in group")
    (map-g "p" (lambda () (hl-group-cycle #f 'prev)) "Previous window in group")

    (map-g "f" (lambda () (hl-group-move-window #f)) "Move window forward in the group order")
    (map-g "b" (lambda () (hl-group-move-window #f 'prev)) "Move window backward in the group order")

    (map-g "t" (lambda () (hl-group-lock-active 'toggle)) "Toggle group lock")

    ;; focus group member 1-9, 0
    (let loop ((i 1))
      (when (<= i 10)
        (let ((idx i))
          (map-g (number->string (modulo i 10))
                 (lambda () (hl-group-index #f idx))
                 (string-append "Focus window " (number->string idx) " in a group")))
        (loop (+ i 1))))

    (hl-bind "" "ESCAPE" (lambda () (hl-exit-submap))
             'description "Quit submap")))
```

### Close All Windows At Once

```scheme
(define (close-all-windows)
  (for-each hl-window-close (hl-windows)))

(define (close-all-windows-current-workspace)
  ;; There is no active-workspace query, so the active window's
  ;; workspace is used instead.
  (let ((active (hl-active-window)))
    (when active
      (let ((ws (hl-window-workspace active)))
        (for-each (lambda (w)
                    (when (string=? (hl-window-workspace w) ws)
                      (hl-window-close w)))
                  (hl-windows))))))

(hl-bind "SUPER" "BackSpace" close-all-windows-current-workspace)
(hl-bind "SUPER" "Delete" close-all-windows)
```

### Move All Windows In Current Workspace To Another

```scheme
(define (move-windows-current-workspace target follow?)
  ;; There is no active-workspace query, so the active window's workspace
  ;; is used instead. "follow" is approximated by focusing the last moved
  ;; window, since hl-window-move-to-workspace never follows focus.
  (let* ((active (hl-active-window))
         (current (and active (hl-window-workspace active)))
         (moved '()))
    (when current
      (for-each (lambda (w)
                  (when (string=? (hl-window-workspace w) current)
                    (hl-window-move-to-workspace w target)
                    (set! moved (cons w moved))))
                (hl-windows))
      (when (and follow? (pair? moved))
        (hl-window-focus (car moved))))))

(let loop ((i 1))
  (when (<= i 10)
    (let ((key (string (integer->char (+ (char->integer #\0) (mod i 10))))))
      (hl-bind "SUPER SHIFT ALT" key
               (lambda () (move-windows-current-workspace (number->string i) #t)))
      (hl-bind "SUPER CTRL ALT" key
               (lambda () (move-windows-current-workspace (number->string i) #f))))
    (loop (+ i 1))))
```
