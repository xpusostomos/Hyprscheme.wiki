# Output selection

To select an output, a portname or a description (but not both) can be used.

Output of `hyprctl monitors` looks like the following:

```
Monitor `portname` (ID `ID`)
        `mode` at `position`
        description: `description`
        [...]
```

Both `portname` and `description` can be used to select an output, with descriptions prefixed by `desc:`.

> [!NOTE]
> **Not yet available in Scheme.** Creating monitor rules from Scheme needs a monitor-management API that does not exist yet (tracked in the project TODO); monitor rules are still set on the Lua side of your config.

**Example**

```
Monitor eDP-1 (ID 0):
        1920x1080@60.00100 at 0x0
        description: Chimei Innolux Corporation 0x150C
        [...]
```

In the example, portname is `eDP-1` and description is `Chimei Innolux Corporation 0x150C`, so the monitor rule can use either `output = "eDP-1"` or `output = "desc:Chimei Innolux Corporation 0x150C"`.
