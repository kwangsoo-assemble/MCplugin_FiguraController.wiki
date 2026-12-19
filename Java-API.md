# Java API

Another plugin uses FiguraController as a `provided` dependency.
There is no remote Maven repository.

```yaml
# plugin.yml
depend: [FiguraController]      # if your plugin must run without it, use softdepend and check isPluginEnabled("FiguraController") first
```

```bash
# install the jar from Releases into your local Maven (or ./mvnw install in this repository — FiguraFSB first, see "Building" below)
mvn install:install-file -Dfile=figuracontroller-0.2.1.jar \
    -DgroupId=kr.asmbl -DartifactId=figuracontroller -Dversion=0.2.1 -Dpackaging=jar
```

To build this repository yourself, see [Builds](Builds).

```xml
<dependency>
  <groupId>kr.asmbl</groupId>
  <artifactId>figuracontroller</artifactId>
  <version>0.2.1</version>
  <scope>provided</scope>
</dependency>
```

```java
FiguraControllerAPI api = FiguraController.api();             // main thread only · IllegalStateException if the plugin is disabled
api.set(player, "skin", new JsonPrimitive("A"));               // true if it changed · sent to clients once at the end of the tick
api.get(player, "skin");                                       // Optional<JsonElement> — the subject's own value only (a copy)
api.sendSignal(player, "SCREENSHAKE", data, Audience.ALL);     // default is Audience.TRACKERS (clients tracking the subject + the player)
api.global().set("mode", new JsonPrimitive("race"));

@EventHandler public void onState(FiguraStateChangeEvent e) { }     // after a state changed (sync) — getSubject · getName · getOldValue · getNewValue · getCause
@EventHandler public void onSignal(FiguraSignalReceiveEvent e) { }  // signal from the player's own (host) avatar — getPlayer · getName · getData
```

All of the Java API (options, receivers, events, threading rules) is in [`API.md` section 3](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/blob/main/API.md#3-java-api-%ED%8C%80%EC%9B%90-%ED%94%8C%EB%9F%AC%EA%B7%B8%EC%9D%B8) (Korean).
