# Lua API

Avatars read states and signals through the Lua global `server_data`.

```lua
local skin = server_data:get("skin")               -- own value · falls back to the global value
server_data.STATE_CHANGED:register(function(name, new, old, subject, initial) end)
server_data.SIGNAL:register(function(name, data, subject) end)
server_data:send("JUMP_PAD", { power = 3 })         -- host avatar only
```

The full usage is in [`API.md`](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/blob/main/API.md) (Korean).
It covers the Java API, Bukkit events, `/fc`, tab completion, Lua, receivers, the storage format, the config and diagnostics.
