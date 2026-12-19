# How it works

```
[server]  FiguraController ── state store (players · mobs · global) · persistence · expiry · presets · /fc
            ▲ Java API · Bukkit events
            │  FSB packet "figuracontroller:v1"
            ▼
[client]  Figura fork ── client-wide store (outside avatars) → Lua global `server_data`
```

## States

A state is a persistent value (JSON).
Its subject is a player, a mob (entity UUID) or global.
Writing the same value again does nothing.

- `persist` (on by default): the server saves it.
  Players go to files, mobs to the entity PDC, and global to a file.
- `private`: for a player, only that player's client gets it.
  For a mob, it stays on the server only.
- `expire`: it is removed automatically after N ticks.

## Signals

A signal is a one-shot "do this now".
It can go to these receivers:

- clients tracking the subject (the default)
- the player alone
- everyone
- a list of players

## Receivers

Player and mob states go only to clients that are tracking the subject, plus the player.
Everything is sent the moment a client starts tracking the subject.
The client drops it when tracking ends.

## Avatar to server

A host avatar sends a signal with `server_data:send(name, data)`.
Signals sent by someone else's copy of an avatar are dropped.

## Replays (Flashback)

The client fork writes the whole store into every recording snapshot.
So seeking restores the values of that moment.

## Tab completion

`completions/*.yml` lists value candidates per state and signal.
They can be named lists, online players, values in use, or integer ranges.
Saving the file applies it without a restart.
