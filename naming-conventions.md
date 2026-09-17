# Naming conventions

## Syntax

> [!TIP]
> For ease of understanding, this wiki introduces a special syntax for some elements.

### Optional parameters

Text followed by a question mark (`?`) indicates that the parameter is optional and may be omitted. If the question mark is followed by `= data_type`/`= value`, this means that the parameter can only take the specified data type or defaults to the specified value. In Scheme API signatures, optional parameters are shown in square brackets instead.
**Example**

`(hl-state-ref KEY [DEFAULT])` means that `DEFAULT` is not required — the parameter may simply be omitted. Likewise, `(hl-bind MODS KEY THUNK [OPTIONS...])` may be called with no options at all, or with any subset of the documented option pairs (`'release #t`, `'description "text"`, ...).

### Value ranges

`[value1 - value2]` means a range of values from `value1` to `value2` with respect to the type. If one of the limits is not specified, it is substituted with `...`.
**Examples**

`[0.25 - 5.0]` means all floating numbers from 0.25 to 5.0 are allowed.
`[0 - ...]` means all int values from 0 to your machine’s int limit are allowed.

### Coordinates

Coordinates are in an inverse-Y Cartesian system, so moving to the right is the positive X direction (+x), and moving downward is the positive Y direction (+y).

## Data types

| type | description |
|---|---|
| int | Integer number |
| float | Floating point number |
| bool | Boolean, `#t` or `#f` |
| string | String. Wrapped in `""` (e.g., `"dwindle"`, `"master"`, `"scrolling"`) |
| list | A Scheme list, `'(a b c)`. Keyed values use alists: `'((key . value) ...)` |
| vec2 | Vector with 2 float values, as a pair `(x . y)` (e.g., `(20 . 20)`). This is the form used by e.g. `(hl-cursor-pos)` and `(hl-window-size w)` |
| css_gaps | An integer, or an alist with optional `top`/`left`/`right`/`bottom` keys, e.g. `'((top . 4) (bottom . 8))` |
| color | Color. See below for color info |
| gradient | A gradient, will accept a color, or an alist of the form `'((colors . (color color)) (angle . float))` (angle optional) |
| font_weight | An integer between 100 and 1000, or one of the following presets: thin (100) ultralight (200) light (300) semilight (350) book (380) normal (400) medium (500) semibold (600) bold (700) ultrabold (800) heavy (900) ultraheavy (1000) |

There are implicit conversions between certain types, however, this may lead to undefined behavior later. Since the config is plain Scheme, any Scheme-aware editor can be used for editing it.

### Colors

You have 4 options:

- Web-styled hash in RGB or RGBA form: `"#FAFC32"` or `"#DDD"` or `"#FA3D7BFF"`
- rgba(): `"rgba(57BBFFEE)"`, or decimal equivalent `"rgba(87,187,255,0.933)"`
- rgb(): `"rgb(FF4410)"`, or decimal equivalent `"rgb(255,68,16)"`
- Legacy ARGB format: `"0xeeb3ff1a"`

Note that decimal arguments in `rgb()`/`rgba()` should have no spaces between them.

## Selectors

Any ID can be selected by using either of the following two selectors:

- Relative selection via `+` or `-`
- Absolute selection via the ID itself

### RegEx selector

Hyprland uses Google’s RE2 for parsing RegEx. This means that all operations requiring polynomial time to compute will not work. See the RE2 wiki for supported extensions.

To learn more about supported regex constructs, refer to this cheatsheet.

If you want to *negate* a RegEx, as in pass only when the RegEx *fails*, you can prefix it with `negative:` (e.g., `"negative:kitty"`)

> [!TIP]
> Scheme string literals use backslash escapes as well, so a regex like `\b\w*apple\b` is written `"\\b\\w*apple\\b"`.

### Window selector

Windows can be selected by:

- Window object
- Exact selectors:

  - `pid:...`
  - `stableid:...`
  - `address:0x...`
- Regexes:

  - `class:...`
  - `initialclass:...`
  - `title:...`
  - `initialtitle:...`
  - `tag:...`
- `activewindow`
- `floating`
- `tiled`

If no window is provided, the active window is used.

### Workspaces

> [!WARNING]
> Numerical workspaces (e.g., `1`, `2`, `13371337`) are allowed **ONLY** between 1 and 2147483647, inclusive. Neither `0` nor negative numbers are allowed.

Workspaces can by:

- Workspace object
- Workspace ID
- Workspace selectors
- Workspace search:
  - Name: E.g., `name:Web`, `name:Anime`, `name:Better anime`
  - Previous workspace: `previous`, or `previous_per_monitor`
  - Special Workspace: `special` or `special:name` for named special workspaces.

#### Workspace selectors

Workspaces that have already been created can be targeted by workspace selectors (e.g., `r[2-4] w[t1]`)

Props separated by a space. No spaces are allowed inside props themselves.

- `r[A-B]` - ID range from A to B inclusive
- `s[bool]` - Whether the workspace is special or not
- `n[bool]`, `n[s:string]`, `n[e:string]` - named actions. `n[bool]` - whether a workspace is a named workspace. `s` and `e` are ‘starts with’ and ’ends with’, respectively.
- `m[monitor]` - Monitor selector
- `w[(flags)A-B]`, `w[(flags)X]` - Prop for window counts on the workspace. `A-B` is an inclusive range; `X` is a specific number. Flags can be omitted. Available flags are:

  - `t` for tiled-only
  - `f` for floating-only
  - `g` to count groups instead of windows
  - `v` to count only visible windows
  - `p` to count only pinned windows
- `f[-1]`, `f[0]`, `f[1]`, `f[2]` - fullscreen state of the workspace. `-1`: no fullscreen, `0`: fullscreen, `1`: maximized, `2`: fullscreen without sending fullscreen state to the window. Only matches workspaces with covering fullscreen windows.

#### Workspace query

> [!WARNING]
> For `m`, `r`, and `e`, the sign is not optional. `m3` is not a relative match: it falls through to a workspace *name* lookup, and does nothing unless a workspace is literally named `m3`. Write `m+3`, `m-3`, or `m~3`.

A workspace query has two modes, either it’s an exact query:

- `1` - By number
- `previous` - Previous workspace
- `special:name` - Special workspaces (aka. scratchpads)
- `name` - Named workspace, e.g. `documents`.

These are very explicit and self-describing.

The second mode is a parametric query, where it turns into a search:

A workspace search is performed by suffixing a search selector with a signed offset, `+n` or `-n`, for a match relative to the active workspace. To use an absolute, 1-indexed ID instead, `~` is put between selector and ID (e.g., `m~3` is the third workspace on the current monitor).

- `m` - Search for workspace on current monitor
- `r` - Search for workspace on current monitor including empty/non-existant workspaces
- `e` - Search on all monitors
- `empty` - Search for first empty workspace. Suffix with `m` to only search on monitor, and/or `n` to make it the *next* available empty workspace (e.g., `emptynm`)

`m` and `e` only traverse workspaces that already exist, and they wrap around at both ends of that list. They can therefore never select an empty workspace that has not been created yet. `r` walks workspace IDs instead, so it can select an empty workspace, and it clamps at 1 rather than wrapping.

Assuming workspaces 1 through 4 exist and 5 does not:

| Selector | Active workspace | Result |
|---|---|---|
| e+1 | 4 | 1, wrapping around; never 5 |
| r+1 | 4 | 5, which is created |
| e-1 | 1 | 4, wrapping around |
| r-1 | 1 | 1, clamped |

### Direction

A direction.

- `l`/`left` - left
- `r`/`right` - right
- `u`/`up` - up
- `d`/`down` - down

### Monitor

Monitors can be selected by:

- Monitor object
- Monitor ID
- Output selector
- Direction
- `current`

---

*Upstream page: [Configuring — naming-conventions](https://wiki.hypr.land/configuring/naming-conventions/)*
