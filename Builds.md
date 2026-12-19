# Builds

Since 2026-12-18, `main` is the Paper / Purpur 26.4.1 build.
The 1.21.8 build moved to the [`1.21.8`](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/tree/1.21.8) branch.
26.3 is not supported.
The old `+26.3` releases are still there.

| | 26.4.1 (`main`) | 1.21.8 (`1.21.8` branch) |
|---|---|---|
| Version | `0.2.3+26.4.1` | `0.2.1` |
| Server | Paper / Purpur 26.4.1 (`paper-api 26.4.1.build.72-alpha`) | Paper / Purpur 1.21.8 |
| Java | 25 | 21 |
| Required plugin | FiguraFSB `main` (26.4.1) | FiguraFSB `1.21.8` branch |
| Companion client | MCmod_Figura_quadaFork `main` (26.4.1) | Figura fork `0.1.6-but-ai-edited.1` or later (now named like `0.1.6.4`) |
| Release tags | `v<version>+26.4.1`, "Latest" on `main` | `v<version>`, no suffix |

## What differs on 26.4.1

The code and the protocol (`figuracontroller:v1`) are the same as in the 1.21.8 build.
Only the build setup was moved to 26.4.1.

## Building

You need a JDK, not only a JRE.
26.4.1 (`main`) needs Java 25.
1.21.8 (`1.21.8` branch) needs Java 21.

First build FiguraFSB and install its jar into the local Maven repository, because it is a `provided` dependency.
For the 26.4.1 build, use the FiguraFSB 26.4.1 jar.

```bash
# 1) Build FiguraFSB and install its jar into the local Maven repository (provided dependency)
./mvnw install:install-file -Dfile=<FiguraFSB jar> \
    -DgroupId=org.figuramc.figura -DartifactId=figura-fsb-spigot -Dversion=0.1.6 -Dpackaging=jar
# 2) Build and test
./mvnw package          # → target/figuracontroller-<version>.jar
```
