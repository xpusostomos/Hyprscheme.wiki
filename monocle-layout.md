# Monocle layout

Monocle is a layout where windows are always taking up the entire unreserved area of the workspace.

## Quirks

Due to how layouts work, `hl.dsp.window.cycle_next()` will not work with Monocle. For cycling monocle windows, either use `hl.dsp.layout("cyclenext")` or `hl.dsp.window.cycle_next({ tiled = true })`.

## Layout messages

Dispatcher `hl.dsp.layout(msg)` params:

| name | description | params |
|---|---|---|
| cyclenext | cycle to the next window | none |
| cycleprev | cycle to the previous window | none |

---

*Upstream page: [Configuring — monocle-layout](https://wiki.hypr.land/configuring/layouts/monocle-layout/)*
