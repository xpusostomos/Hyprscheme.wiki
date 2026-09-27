# Building the plugin

Hyprscheme ships as a loadable plugin (`scheme-plugin-guile.so`) that
runs inside the compositor. This page covers what building it involves,
where it installs, and why the plugin and the compositor have to be a
matched pair.

## What gets built

Two pieces, all built from source, in place:

| Piece | Where | Notes |
|---|---|---|
| Hyprland | `../Hyprland` (sibling of the plugin repo) | a **stock compositor build** (`cmake --build`); the plugin compiles against its headers |
| The plugin | this repo | `scheme-plugin-guile.so`, linked from the plugin's objects + the system Guile |

```sh
git clone https://github.com/xpusostomos/Hyprscheme && cd Hyprscheme
make                # builds Hyprland as needed, then the plugin
```

`make` is incremental after the first run: a Hyprland rebuild
automatically relinks the plugin (the compositor binary is a make
prerequisite). The plugin needs the `guile-3.0` development headers.
The interpreter is the system Guile, loaded at plugin startup — there
is no static kernel to build.

## Where it installs

```sh
make install    # PREFIX defaults to ~/.local
```

`make install` puts the plugin next to its machinery:

```
~/.local/lib/hyprscheme/scheme-plugin-guile.so   the plugin (Guile backend)
~/.local/lib/hyprscheme/hyprscheme.scm          (hyprscheme): the public API list
~/.local/lib/hyprscheme/hyprscheme/            the modules it re-exports from
    kernel.scm    (hyprscheme kernel)   the machinery and the C++ boundary
    core.scm      (hyprscheme core)     shared plumbing (coercion, key specs, …)
    window.scm monitor.scm workspace.scm group.scm layer.scm bind.scm
    event.scm timer.scm rule.scm config.scm notification.scm gesture.scm
    exec.scm query.scm                  one module per object family
    extras.scm    (hyprscheme extras)   conveniences that compose several calls
```

The machinery is a set of Guile **modules**, and the file paths are the
module names — `(hyprscheme kernel)` resolves to `hyprscheme/kernel.scm`.
`(hyprscheme)` is the public API: a curated list of the `hl-*` names meant
for configs, which is also what the reference documentation is generated
from. A config can `(use-modules (hyprscheme))` if it wants that list
only; the environment it is actually evaluated in already has everything.

A **family** module holds the raw API — thin wrappers over what the
compositor can actually do — and imports only the kernel and core. The few
operations that need several calls to compose (for example setting a
special workspace on or off, when the compositor only offers a toggle) live
in `(hyprscheme extras)`.

All of it is re-read on **every config reload**, not just at startup: the
plugin rebuilds the whole Scheme side fresh each time, so a definition or a
setting from the previous config is unreachable afterwards. In a source
tree that also means editing a machinery `.scm` and reloading picks the
change up without restarting the compositor (a dev build reads its own tree
before any installed copy); an installed setup needs `make install` first,
as before.

The backend used to be Chez Scheme: `make` built `scheme-plugin.so`
(Chez), whose defun/describe-function machinery lived in
`hyprscheme-defun.scm`, and the Guile artifact coexisted with it. The
Chez backend is now **deprecated** — it is frozen in the `chez/`
subtree of the plugin repo (see its `README.md` there) and still
builds with `cd chez && make`, but is no longer developed. Function docstrings are plain Guile docstrings: a leading string
literal in a `define` body becomes the procedure's documentation, and
Guile's own introspection (the REPL's `,describe`,
`procedure-documentation`) surfaces it — no defun machinery involved
(that exists only in the frozen `chez/` tree).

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
hl.plugin.load("/home/YOU/.local/lib/hyprscheme/scheme-plugin-guile.so")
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
