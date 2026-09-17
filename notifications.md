# Notifications

Hyprland has simple built-in notification system. Notifications are simple text boxes, with an optional icon, positioned in the top-right corner of the active monitor. **They are not meant to handle your system notifications.**

## Parameters

| Name | Description | Type | Default | Limits |
|---|---|---|---|---|
| text | Text of the notification | str | (empty) |  |
| timeout | Timeout/duration in ms | int | [[Required]] |  |
| icon | Icon type, see below | str | "none" |  |
| color | Notification color. 0 means "default color for icon" | color | 0 |  |
| font_size | Size of the font used to display the notification | int | 13 |  |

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

> [!NOTE]
> **Not yet available in Scheme.** A `hl-notification` API does not exist yet
> (tracked in the project TODO). Meanwhile, `hyprctl notify` (below) works
> fine from Scheme through `hl-exec`:

```scheme
(hl-exec "hyprctl notify -1 5000 0 'Hello from Scheme!'")
```

### Hyprctl

To create a notification from hyprctl, you can use `hyprctl notify` command. It takes the same information as the notification API, but in a slightly different format. See more about it here.
