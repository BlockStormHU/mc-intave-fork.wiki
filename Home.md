# Intave (BlockStorm fork)

Intave is a server-side anticheat for Minecraft servers running Spigot, Paper or Folia, for versions 1.8 to 26.3. It
detects cheats with three methods:

- **Movement simulation:** it replays the client's movement physics and compares the result with what the player sent.
- **Heuristics:** it looks for known cheat patterns in aim, clicking, block placement and inventory actions.
- **Cloud detection (optional):** a paid service from the Intave team that analyses gameplay samples. The other
  checks work without it.

This repository is **BlockStorm's fork of [intave/intave](https://github.com/intave/intave)**. Intave is made by the
Intave team. BlockStorm maintains this public fork for its own network. Its `master` is at upstream commit [`86ac45e`](https://github.com/intave/intave/commit/86ac45e2f) and carries no changes of its own. It does not replace upstream Intave: upstream is still where Intave is developed.

## What this fork changes

Nothing at present: `master` is the same code as upstream.

> **There are no prebuilt releases of this fork.** The downloads in upstream's README (Auto Loader, Nightly Build,
> Modrinth) are upstream's builds and **are not built from this fork**. To build it yourself,
> see [Building from Source](Building-from-Source).

## Pages

| Page | Contents |
|---|---|
| [Installation](Installation) | Requirements, which jar to use, first start, updating |
| [Building from Source](Building-from-Source) | Build commands, output jars, version string |
| [Configuration](Configuration) | `config.yml`, `advanced.yml`, thresholds, placeholders |
| [Commands and Permissions](Commands-and-Permissions) | `/intave` subcommands, permissions, trust factors |
| [Original README](Original-README) | Upstream's README, unchanged |

## More documentation

- Upstream's documentation: [docs.intave.ac](https://docs.intave.ac/), with the
  [getting started guide](https://docs.intave.ac/guides/intave-01-getting-started.html) and the
  [list of checks](https://docs.intave.ac/mechanics/checks-01-overview.html). It describes upstream's builds.
- Developer documentation (code structure, block system, code style) is in the repository's
  [`docs/`](https://github.com/BlockStormHU/mc-intave-fork/tree/master/docs) folder.

## License

Intave is **source-available, not open source**. It is licensed under the
[PolyForm Perimeter License 1.0.0](https://github.com/BlockStormHU/mc-intave-fork/blob/master/LICENSE.md):

- You may use it for any purpose, and change it, also on commercial servers.
- You may not use it to provide others any product that competes with Intave.
- Anyone you give a copy to must also get the license terms (or their URL).

This fork is distributed under the same license. Intave uses third-party libraries that have their own licenses.
