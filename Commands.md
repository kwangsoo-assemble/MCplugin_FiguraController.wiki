# Commands

The command is `/fc`.

```
/fc state set Steve skin "A"
/fc state set Steve buff true --transient --expire 200
/fc state set global mode "race"
/fc signal Steve SCREENSHAKE [1,2,3] --to all
/fc status
```

Tab completion comes from `completions/*.yml`.
See [How it works](How-it-works).

The full command reference is in [`API.md`](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/blob/main/API.md) (Korean).

CommandHelper functions such as `fc_state_set` come from a separate CommandHelper extension.
They are not in this repository.
