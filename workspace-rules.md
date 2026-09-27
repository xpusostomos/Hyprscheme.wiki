# Workspace Rules

You can set workspace rules to achieve workspace-specific behaviors. For instance, you can define a workspace where all windows are drawn without borders or gaps.

Some layouts have their own specific rules, which can be found on the corresponding layout page. See [[layouts]].

## Workspace handle getters

Every attribute of a workspace is read through an individual getter taking
the workspace handle (`ws`); a stale or dead workspace returns `#f` from all
of them.

| Getter | Returns |
|---|---|
| `(hl-workspace-name ws)` | string — the workspace's name |
| `(hl-workspace-addressable-name ws)` | string — the config-addressable name |
| `(hl-workspace-number ws)` | int, or `#f` for named (non-numbered) workspaces |
| `(hl-workspace-monitor ws)` | monitor handle |
| `(hl-workspace-window-count ws)` | int |
| `(hl-workspace-group-count ws)` | int |
| `(hl-workspace-windows ws)` | list of window handles |
| `(hl-workspace-last-window ws)` | window handle, or `#f` |
| `(hl-workspace-fullscreen-mode ws)` | int — 0 none / 1 maximized / 2 fullscreen |
| `(hl-workspace-fullscreen-window ws)` | window handle, or `#f` |
| `(hl-workspace-tiled-layout ws)` | string — the tiled layout name, or `#f` |
| `(hl-workspace-special? ws)` / `(hl-workspace-active? ws)` / `(hl-workspace-visible? ws)` / `(hl-workspace-empty? ws)` | bool |
| `(hl-workspace-persistent? ws)` / `(hl-workspace-has-urgent? ws)` / `(hl-workspace-has-fullscreen? ws)` / `(hl-workspace-alive? ws)` | bool |

Actions: `(hl-workspace-focus! ws)`, `(hl-workspace-id-set! ws new-id)`,
`(hl-workspace-name-set! ws name)`, `(hl-workspace-monitor-set! ws mon)`,
`(hl-workspace-special-set! ws [#:on? BOOL])`, `(hl-workspace-rule-add! ws fields)`.

In all of these, `ws` is a workspace **handle**, its **number**, or a workspace
**selector string** (`"+1"`, `"e+1"`, `"previous"`, `"special:name"`, … — the full
grammar is under **Dispatchers → Workspace selectors**). `(hl-workspace-from
SELECTOR)` turns a selector into a handle when you want one.

## Syntax

> [!NOTE]
Workspace rules are defined with `hl-workspace-rule` — the workspace selector first, then the fields from the table below:

```scheme
(hl-workspace-rule-add! "3" #:border_size 2 #:gaps_in '(top 8))
(hl-workspace-rule-add! "special:mine" #:on_created_empty "foot"
  #:default_name "My Scratchpad")
(hl-workspace-rule-add! "2" #:layout "master" #:layout_opts '(orientation "top"))
```

Field names use underscores (`gaps_in`, `on_created_empty`, ...). Gap fields take per-side alists; `layout_opts` takes a string-valued alist. Re-defining a rule for the same workspace replaces it.

## Rules

| Rule | Description | Type | Limits |
|---|---|---|---|
| 'animation | The animation style to use for this workspace | str |  |
| 'monitor | Binds a workspace to a monitor. See syntax and [[monitors|Monitors]] | str |  |
| 'default | Whether this workspace should be the default workspace for the given monitor | bool |  |
| 'float_gaps | Set the gaps for floating windows | css_gaps |  |
| 'gaps_in | Set the gaps between windows | css_gaps |  |
| 'gaps_out | Set the gaps between windows and monitor edges | css_gaps |  |
| 'border_size | Set the border size around windows | int |  |
| 'no_border | Whether to disable borders | bool |  |
| 'no_shadow | Whether to disable shadows | bool |  |
| 'no_rounding | Whether to disable rounded windows | bool |  |
| 'decorate | Whether to draw window decorations or not | bool |  |
| 'persistent | Keep this workspace alive even if empty and inactive | bool |  |
| 'on_created_empty | A command to be executed once a workspace is created empty (i.e. not created by moving a window to it). See the command syntax | str |  |
| 'default_name | A default name for the workspace | str |  |
| 'layout | The layout to use for this workspace | str |  |
| 'layout_opts | A table of layout-specific options for this workspace. Keys and values depend on the layout | table |  |

### Per-workspace layouts

Use workspace rules to set per-workspace layouts, e.g. the scrolling layout on workspace 2.

---

*Upstream page: [Configuring — workspace-rules](https://wiki.hypr.land/configuring/core/rules/workspace-rules/)*
