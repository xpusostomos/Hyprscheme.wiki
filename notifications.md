# Notifications

Hyprland has simple built-in notification system. Notifications are simple text boxes, with an optional icon, positioned in the top-right corner of the active monitor. **They are not meant to handle your system notifications.**

## Parameters

| Name | Description | Type | Default | Limits |
|---|---|---|---|---|
| #:text | Text of the notification | str | (empty) |  |
| #:timeout | Timeout/duration in ms | int | [[Required]] |  |
| #:icon | Icon type, see below | str | "none" |  |
| #:color | Notification color. 0 means "default color for icon" | color | 0 |  |
| #:font-size | Size of the font used to display the notification | int | 13 |  |

### Icon

Icon can be one of the following, selected by hyprctl ID:

| Name | hyprctl ID | Default color |
|---|---|---|
| None | -1 | #000000 |
| Warning | 0 | #FFCC66 |
| Info | 1 | #80FFFF |
| Hint | 2 | #B3FFCC |
| Error | 3 | #FF4D4D |
| Confused | 4 | #FFCC99 |
| Ok | 5 | #80FF80 |

## Creating a notification

### From Scheme

Notifications are created with `hl-notify`:

```scheme
(hl-notify! "Hello from Scheme!" 5000)
(hl-notify! "Something happened" 8000 #:icon "info" #:color "0x80FFFF" #:font-size 14)
```

The keyword options take `icon` (`none`, `warn`, `info`, `hint`, `error`, `question`, `ok`), `color` (a `0xAARRGGBB` hex string; `0` means the icon's default color) and `font-size`; each has a sensible default, so pass only what you want to set. The parameters table below documents all fields.

### Notification objects

Beyond the one-shot form above, `hl-notification-add!` returns a **live notification handle**. Its operations, alongside the Lua object methods:

| Lua object method | Scheme | notes |
|---|---|---|
| `hl.notification.create({...})` | `(hl-notification-add! #:text "…" #:timeout ms #:icon "info" #:color "…" #:font-size n)` | `#:text` and `#:timeout` are required; omitted optional keywords are left to the subsystem's own defaults; unknown keywords are rejected with an error |
| `hl.notification.get()` | `(hl-notifications)` | list of live handles — also how a **reloaded config re-adopts** bubbles it no longer holds handles for |
| `get_text` / `set_text` | `(hl-notification-text n)` / `(hl-notification-text-set! n "…")` | |
| `get_timeout` / `set_timeout` | `(hl-notification-timeout n)` / `(hl-notification-timeout-set! n ms)` | ms, ≥ 0 |
| `get_color` / `set_color` | `(hl-notification-color n)` / `(hl-notification-color-set! n "…")` | readback is the raw `0xAARRGGBB` integer |
| `get_icon` / `set_icon` | `(hl-notification-icon n)` / `(hl-notification-icon-set! n "warn")` | readback is the hyprctl id (names exist on the write side) |
| `get_font_size` / `set_font_size` | `(hl-notification-font-size n)` / `(hl-notification-font-size-set! n n)` | > 0 |
| `pause` / `resume` / `set_paused` / `is_paused` | `(hl-notification-paused-set! n [#:on? BOOL])` / `(hl-notification-paused? n)` | no argument toggles; **pause freezes the timeout timer** — the bubble stays until dismissed |
| `get_elapsed` | `(hl-notification-elapsed n)` | ms excluding paused spans |
| `get_elapsed_since_creation` | `(hl-notification-age n)` | wall time since creation |
| `dismiss` | `(hl-notification-dismiss! n)` | |
| `is_alive` | `(hl-notification-alive? n)` | |
| `==` | `(hl-notification=? a b)` | |

Handles follow the standard model — stale (dismissed or expired) handles read `#f` from every getter and mutate as silent no-ops.

```scheme
;; a backup that reports progress in one pinned notification
(let ((n (hl-notification-add! #:text "backup: starting…" #:timeout 1000)))
  (hl-notification-paused-set! n #:on? #t)              ; pin: the timeout timer stops
  ;; ...as the backup runs:
  (hl-notification-text-set! n "backup: 480/800 files")
  ;; done — read the true running time, then remove it
  (hl-notify! (format #f "backup finished in ~as"
    (inexact->exact (floor (/ (hl-notification-elapsed n) 1000)))) 3000 #:icon "ok")
  (hl-notification-dismiss! n))
```

### Hyprctl

To create a notification from hyprctl, you can use `hyprctl notify` command. It takes the same information as the notification API, but in a slightly different format. See more about it here.

---

*Upstream page: [Configuring — notifications](https://wiki.hypr.land/configuring/core/advanced-configuration/notifications/)*
