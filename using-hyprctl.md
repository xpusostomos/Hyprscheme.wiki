# Using hyprctl

`hyprctl` is a utility for controlling some parts of the compositor from a CLI or a script. It is automatically installed as part of Hyprland.

> [!WARNING]
> `hyprctl` calls will be dispatched by the compositor *synchronously*, meaning any spam of the utility will cause slowdowns. It's recommended to use `--batch` for many control calls, and limiting the amount of info calls.

For live event handling, see the [[events]] page.

## Commands

### scheme

Evaluate Scheme forms in the running compositor and print the last value — the Scheme counterpart of `eval`/`repl`:

```sh
hyprctl scheme '(hl-window-move-to-workspace (hl-active-window) "3")'
hyprctl scheme '(map hl-window-class (hl-windows))'
```

Errors come back as the error text instead of the value.

## reload

Issue a `reload` to force reload the config. This also re-loads your `hyprland.scm` (binds, timers, event handlers and layouts are cleared and re-registered).

## kill

Issue a `kill` to get into a kill mode, where you can kill an app by clicking on it. You can exit it with ESCAPE.

Kind of like `xkill`.

### setcursor

Sets the cursor theme and reloads the cursor manager. Will set the theme for everything except GTK, because GTK.

Please note that this only accepts hyprcursor themes. For legacy XCursor themes, use the `XCURSOR_THEME` and `XCURSOR_SIZE` env vars.

params: theme and size

For example:

```sh
hyprctl setcursor Bibata-Modern-Classic 24
```

### output

Allows you to add and remove fake outputs to your preferred backend.

Usage:

```sh
hyprctl output create [backend] (name)
# or
hyprctl output remove [name]
```

Where `[backend]` is the name of the backend and `(name)` is an optional name for the output. If `(name)` is not specified, the default naming scheme will be used (`HEADLESS-2`, `WL-1`, etc.).

> [!NOTE]
> `create` and `remove` can also be `add` or `destroy`, respectively.

Available backends:

- `wayland`: Creates an output as a Wayland window. This will only work if you're already running Hyprland with the Wayland backend, i.e. as a nested session.
- `headless`: Creates a headless monitor output. If you're running a VNC/RDP/Sunshine server, you should use this.
- `auto`: Picks a backend for you. For example, if you're running Hyprland from the TTY, `headless` will be chosen.

For example, to create a headless output named "test":

```sh
hyprctl output create headless test
```

And to remove it:

```sh
hyprctl output remove test
```

### switchxkblayout

Sets the XKB layout index for a keyboard.

If your keyboard has multiple layouts configured (see [[keyboard-layouts]]), you can use this command to switch between them.

```sh
hyprctl switchxkblayout <DEVICE> <CMD>
```

where `CMD` is either `next` for next, `prev` for previous, or `ID` for a specific one (in the case of `us,pl,de`: `us`: 0, `pl`: 1, `de`: 2). You can find the `DEVICE` using `hyprctl devices` command.

`DEVICE` can also be `current` or `all`, self-explanatory. Current is the `main` keyboard from `devices`.

Example command for a typical keyboard:

```sh
hyprctl switchxkblayout at-translated-set-2-keyboard next
```

> [!NOTE]
> If you want a single variant (e.g., pl/dvorak on one layout but us/qwerty on the other) XKB parameters can still be blank. However, the amount of comma-separated parameters has to match. Alternatively, a single parameter can be specified for it to apply to all three.

### seterror

Sets the hyprctl error string. Will reset when Hyprland's config is reloaded.

```sh
hyprctl seterror 'rgba(66ee66ff)' hello world this is my problem
```

To disable:

```sh
hyprctl seterror disable
```

### getprop

Gets a property value of a window.

```sh
hyprctl getprop <window> <property>
```

Note that:

- If `animationstyle` is unset, `(unset)` is returned.
- `min_size` defaults to `20 20`.
- `max_size` defaults to `inf inf` or `[null,null]` in JSON.

### notify

Sends a notification using the built-in Hyprland notification system. Read more about it in [[notifications]], especially for icon and color options.

```sh
hyprctl notify <ICON> <TIME_MS> <COLOR> <MESSAGE>
```

To specify font size, add `fontsize:<SIZE = int>`

**Examples**

```sh
hyprctl notify -1 10000 "rgb(ff1ea3)" "Hello everyone!"
hyprctl notify -1 10000 "rgb(ff0000)" "fontsize:35 This text is big"
```

### dismissnotify

Dismisses all or up to AMOUNT notifications.

```sh
hyprctl dismissnotify    # dismiss all notifications
hyprctl dismissnotify -1 # dismiss all notifications (same as no arguments)
hyprctl dismissnotify 2  # dismiss the oldest 2 notifications
```

## Usage

```text
version              - prints the Hyprland version along with flags, commit and branch of build.
monitors             - lists active outputs with their properties, 'monitors all' lists active and inactive outputs
workspaces           - lists all workspaces with their properties
activeworkspace      - gets the active workspace and its properties
workspacerules       - gets the list of defined workspace rules
clients              - lists all windows with their properties
devices              - lists all connected keyboards and mice
decorations [window] - lists all decorations and their info
binds                - lists all registered binds
activewindow         - gets the active window name and its properties
layers               - lists all the layers
splash               - prints the current random splash
getoption [option]   - gets the config option status (values)
cursorpos            - gets the current cursor position in global layout coordinates
animations           - gets the currently configured info about animations and beziers
instances            - lists all running instances of Hyprland with their info
layouts              - lists all layouts available (including from plugins)
configerrors         - lists all current config parsing errors
rollinglog           - prints tail of the log. Also supports -f/--follow option
locked               - prints whether the current session is locked.
descriptions         - returns a JSON with all config options, their descriptions and types.
submap               - prints the current submap the keybinds are in
```

For the `getoption` command, the option name should be written as `section.option`, for example:

```sh
hyprctl getoption general.border_size

# For nested sections:
hyprctl getoption input.touchpad.disable_while_typing
```

See [[config-options]] for sections and options you can use.

## Batch

You can use the `--batch` flag to issue multiple commands separated with a `;`.

> [!NOTE]
> Any semicolons inside of individual commands in the batch (e.g., multi-form Scheme code) must be backslash-escaped, and any literal backslashes must be escaped as well. This is *in addition to* any escaping already required by your shell.

## Flags

You can specify flags for the request like this:

```sh
hyprctl -j monitors
```

Flag list:

- `j` - output in JSON
- `i` - select instance (id or index in hyprctl instances)
- `r` - force state refresh after issuing commands (e.g., layout or rule changes)

---

*Upstream page: [Configuring — using-hyprctl](https://wiki.hypr.land/configuring/core/advanced-configuration/using-hyprctl/)*
