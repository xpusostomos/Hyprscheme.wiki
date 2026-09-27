# Core

> [!WARNING]
> The default config is not complete and does not include every Hyprland option or feature. For every configuration option, see the pages linked from this wiki section.

The Scheme config is loaded by the Hyprscheme plugin from
`$XDG_CONFIG_HOME/hypr/hyprland.scm`. In most cases, that maps to
`~/.config/hypr/hyprland.scm`.

> [!NOTE]
> Config options (general, decoration, input, ...) are set from Scheme with
> `(hl-config-add! KEY VALUE)` — see [[config-options]]. Scheme owns scripting:
> binds, timers, layouts, events, queries and state.

You can pass arguments while starting Hyprland (`start-hyprland`), but you must pass your arguments after `--`. For instance, to use `--config` (or `-c`) to make Hyprland load a non-default config, you might use `start-hyprland -- --config ~/myRices/medium_rare/hyprland.scm`.

If the scheme config file does not exist, the plugin simply loads nothing — copy `examples/hyprland.scm` from the project repository as a starting point.

Configuration is reloaded when changes to `hyprland.scm` are detected. To reload manually, use `hyprctl reload`.

To get information (class, size, tags, etc.), use:

- `hyprctl clients` to show all windows
- `hyprctl activewindow` to show only the active window

## Language style and syntax

Hyprland uses Guile Scheme for its configuration file. Guile is the GNU project's Scheme implementation — a mature, widely-deployed interpreter that is equally at home as an interactive system and as an embeddable scripting engine.

### General Hyprland Scheme tips

#### Example config

The example config file can be found in the project repository (`examples/hyprland.scm`) — a tour of the whole API.

#### Using Multiple Configuration Files

Configuration can be split across several files. To load other files from your config, use Scheme's `load`:

```scheme
;; refers to $XDG_CONFIG_HOME/hypr/keybinds.scm
(load (string-append (getenv "XDG_CONFIG_HOME") "/hypr/keybinds.scm"))
```

Paths are resolved relative to the compositor's working directory, so prefer building them from `$XDG_CONFIG_HOME` (or use `get-environment-variable`).

#### Errors

Hyprland attempts, as much as it can, to make errors as non-destructive as possible:

- Errors in your config file or in a callback are caught by the plugin's guarded loader and written to the compositor log — **they never take the compositor down**.
- A callback that errors does not unregister anything else; a repeating timer stops itself if its callback errors.
- Config (re)loads are atomic from the compositor's point of view: binds, timers and event handlers are cleared and re-registered from the file on each load.

For fine-grained error handling inside your own code, use `guard`:

```scheme
(guard (ex (#t (format #t "failed: ~a~%" ex)))
  (risky-call))
```

#### Infinite loops, reentrant events

> [!WARNING]
> A callback hangs are bounded by the watchdog: a Scheme callback that runs
> too long (e.g. an infinite loop in a bind or a layout recalculate) is
> aborted from the compositor event loop and reported. `hl--watchdog-ms`
> tunes the budget per generation. Keep callbacks short and non-blocking
> regardless — the watchdog aborts the callback, it cannot fix a wedged
> call, and recovery is log-only by design.

#### Standard library

The full Guile standard library is available — including file I/O, string handling and `system`. Your config can **execute arbitrary code on your machine**; make sure you trust your config source.

#### Testing with REPL

The API and Scheme state can be easily explored from a terminal:

```sh
hyprctl scheme '(+ 1 2)'
hyprctl scheme '(hl-active-title)'
```

evaluates forms in the running compositor and prints the last value.

---

*Upstream page: [Configuring — core](https://wiki.hypr.land/configuring/core/)*
