# Rules

Rules can be used to enforce specific options for matched windows/workspaces/layers.

> [!NOTE]
All three rule kinds are defined with `hl-window-rule-add!` / `hl-workspace-rule-add!` / `hl-layer-rule-add!`. Window and layer rules return **`hl-rule` records** (fields: `kind`, `name`) — the handle, holding the rule's identity. Enable and disable them at runtime with `hl-rule-enabled-set!` / `hl-rule-enabled?` (upstream `hl.rule.set_enabled`-equivalent; absent argument toggles).

```scheme
;; window rule: match properties + effects
(hl-window-rule-add! "term" 'match '(class "^foot$") 'float #t)

;; anonymous rule (no name; re-created on each config reload)
(hl-window-rule-add! #f 'match '(class "(?i)games") 'monitor "DP-1")

;; toggle a rule at runtime
(define r (hl-window-rule-add! "gamerules" 'match '(class "^games$") 'workspace "game"))
(hl-bind-add! (hl-kbd "s-G") (lambda ()
    (hl-rule-enabled-set! r (not (hl-rule-enabled? r)))))
```

A rule spec is a **plist** (key value key value ...): the `match` key holds a plist of match properties (see [[window-rules]] for the full property and effect lists), `enabled` is optional, and every other key is an **effect** with its config value form (numbers, booleans and strings are accepted — strings give you the full config syntax like `"opacity 0.5 0.3"` style values where the effect takes multiple values).

> [!NOTE]
> Match patterns are **anchored regexes**, exactly like the config's window rules: `"^foot$"` matches the class `foot` exactly, `"foot"` would not match `footclient`. Scheme rules re-register on every config reload; rules defined from `hyprctl scheme` at runtime die with the next reload, like everything else runtime.

Rules can be either named or anonymous.

Rules are split into two categories of parameters: *props* and *effects*. Props are the fields inside the `match` table, which are used to determine if a window should get the rule. Effects are the other fields outside of `match`, and change the behavior of the targeted window.

Rules are evaluated top to bottom, but all named rules are evaluated first, then all anonymous ones.

*All* props must match for a rule to be applied. You can have as many props and effects per rule as you want, and in any order. Note that the `match` table cannot be empty, however.

In the output of the `hyprctl clients` command, `fullscreen` refers to `fullscreen_state_internal`, and `fullscreenClient` refers to `fullscreen_state_client`.

Read more about rules in the following pages:

- [[window-rules|Window Rules]]
- [[workspace-rules|Workspace Rules]]
- [[layer-rules|Layer rules]]

---

*Upstream page: [Configuring — rules](https://wiki.hypr.land/configuring/core/rules/)*
