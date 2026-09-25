# Building the plugin

Hyprscheme ships as a loadable plugin (`scheme-plugin.so`) that runs
inside the compositor. This page covers what building it involves, where
it installs, and why the plugin and the compositor have to be a matched
pair.

## What gets built

Three pieces, all built from source, in place:

| Piece | Where | Notes |
|---|---|---|
| Chez Scheme | `../ChezScheme` (sibling of the plugin repo) | built as a **position-independent** kernel — the interpreter is statically linked *into* the plugin `.so` |
| Hyprland | `../Hyprland` (sibling) | a **stock compositor build** (`cmake --build`); the plugin compiles against its headers |
| The plugin | this repo | `scheme-plugin.so`, linked from the plugin's objects + the Chez kernel |

```sh
git clone https://github.com/xpusostomos/Hyprscheme && cd Hyprscheme
make                # builds Chez and Hyprland as needed, then the plugin
```

`make` is incremental after the first run: a Hyprland rebuild
automatically relinks the plugin (the compositor binary is a make
prerequisite). The Chez kernel is only rebuilt when you ask for it —
it changes rarely. The gory details of the Chez PIC build live in
`BUILDCHEZ.md` in the repository; in the common case `make` handles
everything.

## Where it installs

```sh
make install    # PREFIX defaults to ~/.local
```

`make install` puts the plugin next to its boot files:

```
~/.local/lib/hyprscheme/scheme-plugin.so         the plugin
~/.local/lib/hyprscheme/hyprscheme-prelude.scm   the Scheme machinery, loaded at startup
~/.local/lib/hyprscheme/hyprscheme-bootstrap.scm (prelude = error plumbing; bootstrap = the API)
~/.local/lib/hyprscheme/hyprscheme-defun.scm     function metadata (defun / describe-function) — Chez only; on Guile defun is an alias for define and Guile's own introspection (,describe) applies
~/.local/lib/hyprscheme/petite.boot              Chez Scheme boot files
~/.local/lib/hyprscheme/scheme.boot              (must match the built kernel)
```

There is an optional second backend: `make guile` builds
`scheme-plugin-guile.so` (needs the `guile-3.0` dev headers) and a
later `make install` places it next to the default — the two artifacts
coexist, and your config points `hl.plugin.load` at whichever backend
you want. The `.scm` machinery below is shared by both; the plugin
metadata shows which backend a loaded plugin is.

The `.scm` files are real source files (in the repo under
`src/config/scheme/`), not embedded blobs: the plugin locates them next
to the `.so` at startup. Editing one and running `make install` is
enough — no plugin rebuild needed unless the C++ side changed.

The compositor itself is a separate step:

```sh
make install-compositor
```

which installs the just-built compositor **as its own binary**:

```
~/.local/bin/hyprland-scheme                          the compositor
~/.local/share/wayland-sessions/hyprland-scheme.desktop   session entry
```

The plugin is loaded by the compositor from your `hyprland.lua` config:

```lua
hl.plugin.load("/home/YOU/.local/lib/hyprscheme/scheme-plugin.so")
```

## Why you need your own Hyprland

The plugin is not linked against a Hyprland library — its references to
compositor functions stay unresolved until the compositor loads it, at
which point they are matched **by name** against the symbols of the
running binary. The compiled code also carries baked-in assumptions
from the headers it was compiled against: class layouts, member
offsets, inline function bodies.

That has two consequences:

1. **You can only build against a Hyprland you have the source of.**
   Your distribution's `hyprland` package is somebody else's build —
   there is no library to link against and no guarantee which commit
   it was. The plugin needs the source tree of a specific Hyprland
   commit (`../Hyprland` by default).
2. **You can only load it into the compositor built from that same
   tree.** A mismatched pairing either fails at load (a symbol the
   plugin needs was renamed — loud and harmless) or, worse, loads and
   then misinterprets the compositor's memory (a class changed shape —
   the plugin was compiled with different member offsets). The first
   case is an error message; the second is a crash.

## How often does this actually bite?

The Hyprland headers the plugin compiles against are touched a few
times a week, but most of that churn is comments, internal bodies and
additive changes. What breaks a plugin is *declaration* churn — fields
added or removed, virtual functions added, renamed or reshuffled —
because that changes object layout or the symbol set.

From a survey of the Hyprland git history: the ~80 headers the plugin
uses saw genuinely significant declaration churn roughly **every
couple of months**. The pattern is long quiet stretches punctuated by
periodic re-architecting passes (layouts, fullscreen, views, keybinds,
workspaces have all been reworked this way). After each of those, a
plugin compiled against the previous headers is dead — rebuild it and
it's fine again.

Practically: when you update Hyprland, rebuild the plugin. `make`
does this automatically; the rule to remember is that the plugin and
the compositor must **move together**.

## Running the new compositor

`make install-compositor` gives you the compositor as
`hyprland-scheme`, deliberately a *separate binary* — so it can coexist
with your normal Hyprland. How you get into it:

- **Session menu (SDDM, LightDM, GDM):** the installed
  `hyprland-scheme.desktop` appears as "Hyprland (Scheme)" in the
  session picker.
- **uwsm:** `uwsm start -e hyprland-scheme` from a TTY, or a uwsm
  desktop entry pointing at the same command.
- **Nested (testing):** just run `~/.local/bin/hyprland-scheme` from a
  terminal inside your current session — it opens as a window.
- **Making it your main compositor:** point whatever launches your
  compositor today at `hyprland-scheme` instead of `Hyprland`. For
  display managers the honest caveat is that every setup hides the
  session picker differently — some log in automatically to a fixed
  session. The generic mechanism: display managers list session
  entries from `/usr/share/wayland-sessions/*.desktop`, and most can
  be told to auto-select one (for SDDM: a `Session=hyprland-scheme`
  line in `/etc/sddm.conf.d/*.conf` — consult your distribution's
  display-manager configuration for where that lives in your setup).

Remember: whichever compositor you end up running, it must be the one
built from the same Hyprland tree the plugin was compiled against —
which is exactly what `make install-compositor` guarantees.
