# Workspace Rules

You can set workspace rules to achieve workspace-specific behaviors. For instance, you can define a workspace where all windows are drawn without borders or gaps.

Some layouts have their own specific rules, which can be found on the corresponding layout page. See [[layouts]].

## Syntax

> [!NOTE]
> **Not yet available in Scheme.** Defining workspace rules from Scheme needs a workspace-rule API that does not exist yet (tracked in the project TODO) — workspace rules are currently defined on the Lua side of your config (`hyprland.lua`).

## Rules

| Rule | Description | Type | Limits |
|---|---|---|---|
| animation | The animation style to use for this workspace | str |  |
| monitor | Binds a workspace to a monitor. See syntax and [[monitors|Monitors]] | str |  |
| default | Whether this workspace should be the default workspace for the given monitor | bool |  |
| float_gaps | Set the gaps for floating windows | css_gaps |  |
| gaps_in | Set the gaps between windows | css_gaps |  |
| gaps_out | Set the gaps between windows and monitor edges | css_gaps |  |
| border_size | Set the border size around windows | int |  |
| no_border | Whether to disable borders | bool |  |
| no_shadow | Whether to disable shadows | bool |  |
| no_rounding | Whether to disable rounded windows | bool |  |
| decorate | Whether to draw window decorations or not | bool |  |
| persistent | Keep this workspace alive even if empty and inactive | bool |  |
| on_created_empty | A command to be executed once a workspace is created empty (i.e. not created by moving a window to it). See the command syntax | str |  |
| default_name | A default name for the workspace | str |  |
| layout | The layout to use for this workspace | str |  |
| layout_opts | A table of layout-specific options for this workspace. Keys and values depend on the layout | table |  |

### Per-workspace layouts

Use workspace rules to set per-workspace layouts, e.g. the scrolling layout on workspace 2.
