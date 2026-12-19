# MCplugin_FiguraController

A server plugin for server-owned states and signals in a custom-forked Figura setup on Paper and Purpur.
The server holds player, mob and global "states" and sends only what changed to the clients that need to see them.
The forked Figura client receives them and gives them to avatar Lua as `server_data`.

Source comments and the full documentation ([`API.md`](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/blob/main/API.md)) are in Korean.
These pages are the English overview.

## Pages

- [How it works](How-it-works): the server and client parts, states, signals, receivers, replays and tab completion.
- [Commands](Commands): examples of the `/fc` command.
- [Java API](Java-API): how another plugin depends on this one, and the main calls and events.
- [Lua API](Lua-API): `server_data` in avatar scripts.
- [Storage and config](Storage-and-config): the files under `plugins/FiguraController/` and the mob data.
- [Protocol](Protocol): the packet `figuracontroller:v1` and the codec shared with the client fork.
- [Builds](Builds): the 26.4.1 build on `main`, the 1.21.8 build on the `1.21.8` branch, and how to build each.
- [History](History): the releases.

The short overview lives in the [README](https://github.com/kwangsoo-assemble/MCplugin_FiguraController#readme).
