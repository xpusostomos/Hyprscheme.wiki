# Scheme code snippets

## Code snippets

Code snippets provided on this page may prove useful as inspiration or straight-up copy-paste.

### Per-layout binds

```scheme
(define (layout-bind table)
  (lambda ()
    (let ((layout (hl-workspace-tiled-layout (hl-active-workspace))))
      (let ((msg (and layout (cdr (or (assq (string->symbol layout) table)
                  (assq 'other table))))))
        (when msg (hl-layout-msg! msg))))))

(hl-bind-add! (hl-make-bind (hl-kbd "s-A") (layout-bind
    '((scrolling . "swapcol l")
      (dwindle   . "swapsplit")
      (monocle   . "cycleprev")
      (other     . "cycleprev")))))
```

### Minimize windows using special workspaces

This approach uses special workspaces to mimic the “minimize window” function, by using a single keybind to toggle the minimized state. Note that one keybind can only handle one window.

```scheme
(hl-bind-add! (hl-make-bind (hl-kbd "s-X") (lambda ()
    (if (not (null? (hl-workspace-windows "special:minimized")))
      ;; restore: move tagged windows back, clear the tag
      (let loop ((wins (filter (lambda (w) (hl-window-alive? w)) (hl-workspace-windows "special:minimized"))))
        (unless (null? wins)
          (hl-window-tags-clear! (car wins))
          (hl-window-workspace-set! (car wins) (hl-active-workspace))
          (loop (cdr wins))))
      ;; minimize: tag the focused window, park it in the special workspace
      (let ((w (hl-active-window)))
        (when w
          (hl-window-tag-add! w "minimized")
          (hl-window-workspace-set! w "special:minimized")))))))
```

One keybind handles one window at a time.

### Smart gaps

To replicate “smart gaps”/“no gaps when only” from other WMs/compositors:

```scheme
(hl-workspace-rule-add! "w[tv1]" #:gaps_out 0 #:gaps_in 0)
(hl-workspace-rule-add! "f[1]" #:gaps_out 0 #:gaps_in 0)
(hl-window-rule-add! #f #:match '(float #f workspace "w[tv1]") #:border_size 0)
(hl-window-rule-add! #f #:match '(float #f workspace "w[tv1]") #:rounding 0)
(hl-window-rule-add! #f #:match '(float #f workspace "f[1]") #:border_size 0)
(hl-window-rule-add! #f #:match '(float #f workspace "f[1]") #:rounding 0)
```

#### Smart gaps (ignoring special workspaces)

You can combine workspace selectors for more fine-grained control, for example, to ignore special workspaces:

The special-workspace-ignoring variant combines workspace selectors the same way:

```scheme
(hl-workspace-rule-add! "w[tv1]s[false]" #:gaps_out 0 #:gaps_in 0)
(hl-workspace-rule-add! "f[1]s[false]" #:gaps_out 0 #:gaps_in 0)
```

### Float browsers’ extension windows

All known browsers have the annoying “feature” of setting extension window titles to the browser’s own name. This function listens to opened windows and floats the matches:

The event exists (`hl-window-title-notification-add!`, see [[events]]), and the resize/center actions exist — the recipe is buildable:

```scheme
;; float a window whose title changes to match its class (extension popups get
;; the browser's own title)
(hl-window-title-notification-add! (lambda (w)
    (let ((title (hl-window-title w))
        (class (hl-window-class w)))
      (when (and title class (string=? title class))
        (hl-window-float-set! w #:on? #t)))))
```

### Open Tor Browser and Mullvad Browser at their default window size

Tor Browser and Mullvad Browser open at a window size shared by all their users, so nobody stands out by screen dimensions. A tiled, maximized, or fullscreen window has a size of its own, and the browser letterboxes it to compensate. See the Tor Browser 9.0 release notes and TZP.

Float them so they keep their default size:

```scheme
(hl-window-rule-add! "privacy-browsers-float"
  #:match '(class "^(Tor Browser|Mullvad Browser)$")
  #:float #t #:center #t #:fullscreen_state "0 0" #:suppress_event "maximize")
```

Do not add a `size` rule for these windows.

Do not add a `size` rule for these windows.

### Config versioning

Some updates add breaking changes, which can be anticipated by looking at the Hyprland version.

You can make your configs conditional by checking the Hyprland version, e.g.:

```scheme
(if (equal? (hl-version) "0.55.2")
  (hl-config-add! "general:changed_property" "value")
  (hl-notify! (string-append "You're using: " (hl-version)) 10000))
```

### “Starts with” helper function

```scheme
(define (starts-with str prefix)
  (and (>= (string-length str) (string-length prefix))
    (string=? (substring str 0 (string-length prefix)) prefix)))
```

### Toggle animations/blur/etc hotkey

Easily toggling animations and other effects with a bind could be useful for temporarily having less distractions, or for saving battery on a laptop:

```scheme
(hl-bind-add! (hl-make-bind (hl-kbd "s-F1") (lambda ()
    (if (equal? (hl-config-get "animations:enabled") #f)
      (hl-exec! "hyprctl reload")   ; game mode off — restore defaults
      (begin
        (hl-config-add! "general:gaps_in" 0)
        (hl-config-add! "general:gaps_out" 0)
        (hl-config-add! "general:border_size" 0)
        (hl-config-add! "animations:enabled" #f)
        (hl-config-add! "decoration:shadow:enabled" #f)
        (hl-config-add! "decoration:blur:enabled" #f)
        (hl-config-add! "decoration:rounding" 0))))))
```

### Per workspace layouts

You can use workspace rules to set per-workspace layouts:

```scheme
(hl-workspace-rule-add! "2" #:layout "scrolling")
(hl-workspace-rule-add! "3" #:layout "dwindle")
```

### Cycle layout for current workspace

To change the layout of the current workspace, you can use this bind:

```scheme
(hl-bind-add! (hl-make-bind (hl-kbd "s-tab") (lambda ()
  (let* ((layouts '("scrolling" "dwindle" "master" "monocle"))
      (current (hl-active-workspace))
      (now (and current (hl-workspace-tiled-layout current))))
    (let loop ((rest layouts) (prev "dwindle"))
      (cond ((null? rest)
          (hl-workspace-rule-add! current #:layout "dwindle"))
        ((equal? (car rest) now)
          (hl-workspace-rule-add! current
            #:layout (if (null? (cdr rest)) (car layouts) (cadr rest))))
        (else (loop (cdr rest) (car rest)))))))))
```

### Windows Magnifier-like cursor zoom

These binds adjust the zoom factor, which zooms into your entire screen and moves to keep the cursor in view. This acts similarly to Windows Magnifier, in its full-screen mode.

```scheme
(define zoom-toggle-factor 1.5)

(hl-bind-add! (hl-make-bind (hl-kbd "s-PLUS") (lambda ()
    (let ((current (or (hl-config-get "cursor:zoom_factor") 1)))
      (when (< current 3) (hl-config-add! "cursor:zoom_factor" (+ current 0.25)))))))
(hl-bind-add! (hl-make-bind (hl-kbd "s-MINUS") (lambda ()
    (let ((current (or (hl-config-get "cursor:zoom_factor") 1)))
      (when (> current 1) (hl-config-add! "cursor:zoom_factor" (- current 0.25)))))))
;; s-z toggles between normal size and the toggle factor
(hl-bind-add! (hl-make-bind (hl-kbd "s-z") (lambda ()
    (let ((current (or (hl-config-get "cursor:zoom_factor") 1)))
      (hl-config-add! "cursor:zoom_factor" (if (>= current 1.25) 1 zoom-toggle-factor))))))
```

### Move focus between tiled and floating windows

This functions similarly to the i3 `focus mode_toggle` bind.

```scheme
(hl-bind-add! (hl-make-bind (hl-kbd "s-space") (lambda ()
    (if (and (hl-active-window) (hl-window-floating? (hl-active-window)))
      (hl-window-cycle! #:tiled #t)
      (hl-window-cycle! #:floating #t)))
  #:description "Switch focus between tiled and floating windows"))
```

## Vim-like keymaps

Hyprland has so many features that you might run out of keys on your keyboard if you want to bind them all. Rest assured, you can utilize submaps to create keymaps if you want more, and they’re also easier to press than a single bind with many modidiers.

Here’s an example of managing window groups this way:

In Scheme, the whole recipe translates:

```scheme
(hl-bind-add! (hl-make-bind (hl-kbd "s-G") (lambda () (hl-submap-activate! "group_management"))
                            #:description "Enter a group management submap"))

;; Each action bind carries #:submap, which is what creates the submap: a
;; submap is only a name stamped on the binds that live in it. This helper
;; also returns to the global map after the action.
(define (map-g key thunk description)
  (hl-bind-add! (hl-make-bind (hl-kbd key) (lambda () (thunk) (hl-submap-exit!))
                              #:description description)
                #:submap "group_management"))

(map-g "g" (lambda () (hl-window-group-set! #f)) "Toggle window group")

(map-g "h" (lambda () (hl-window-move-into-group! #f #:direction 'left)) "Move window into a group on the left")
(map-g "j" (lambda () (hl-window-move-into-group! #f #:direction 'down)) "Move window into a group on the bottom")
(map-g "k" (lambda () (hl-window-move-into-group! #f #:direction 'up)) "Move window into a group on the top")
(map-g "l" (lambda () (hl-window-move-into-group! #f #:direction 'right)) "Move window into a group on the right")

(map-g "e" (lambda () (hl-window-move-out-of-group! #f #:direction 'left)) "Move window out of group")

(map-g "n" (lambda () (hl-group-cycle! #f)) "Next window in group")
(map-g "p" (lambda () (hl-group-cycle! #f #:prev #t)) "Previous window in group")

(map-g "f" (lambda () (hl-group-window-move-next! #f)) "Move window forward in the group order")
(map-g "b" (lambda () (hl-group-window-move-next! #f #:prev #t)) "Move window backward in the group order")

(map-g "t" (lambda () (hl-window-group-lock-set! #f)) "Toggle group lock")

;; focus group member 1-9, 0
(let loop ((i 1))
  (when (<= i 10)
    (let ((idx i))
      (map-g (number->string (modulo i 10))
        (lambda () (hl-group-window-active! #f idx))
        (string-append "Focus window " (number->string idx) " in a group")))
    (loop (+ i 1))))

(hl-bind-add! (hl-make-bind (hl-kbd "ESCAPE") (lambda () (hl-submap-exit!))
                            #:description "Quit submap")
              #:submap "group_management")
```

### Close All Windows At Once

```scheme
(define (close-all-windows)
  (for-each hl-window-close! (hl-windows)))

(define (close-all-windows-current-workspace)
  ;; There is no active-workspace query, so the active window's
  ;; workspace is used instead.
  (let ((active (hl-active-window)))
    (when active
      (let ((ws (hl-window-workspace active)))
        (for-each (lambda (w)
            (when (string=? (hl-window-workspace w) ws)
              (hl-window-close! w)))
          (hl-windows))))))

(hl-bind-add! (hl-make-bind (hl-kbd "s-BackSpace") close-all-windows-current-workspace))
(hl-bind-add! (hl-make-bind (hl-kbd "s-Delete") close-all-windows))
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
            (hl-window-workspace-set! w target)
            (set! moved (cons w moved))))
        (hl-windows))
      (when (and follow? (pair? moved))
        (hl-window-focus! (car moved))))))

(let loop ((i 1))
  (when (<= i 10)
    (let ((key (string (integer->char (+ (char->integer #\0) (modulo i 10))))))
      (hl-bind-add! (hl-make-bind (append '("SUPER" "SHIFT" "ALT") (list key))
        (lambda () (move-windows-current-workspace (number->string i) #t))))
      (hl-bind-add! (hl-make-bind (append '("SUPER" "CTRL" "ALT") (list key))
        (lambda () (move-windows-current-workspace (number->string i) #f)))))
    (loop (+ i 1))))
```

---

*Upstream page: [Configuring — code-snippets](https://wiki.hypr.land/configuring/code-snippets/)*
