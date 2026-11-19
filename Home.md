# Intave (BlockStorm fork)

Intave is a server-side anticheat for Minecraft servers running Spigot, Paper or Folia, for versions 1.8 to 26.3. It
detects cheats with three methods:

- **Movement simulation:** it replays the client's movement physics and compares the result with what the player sent.
- **Heuristics:** it looks for known cheat patterns in aim, clicking, block placement and inventory actions.
- **Cloud detection (optional):** a paid service from the Intave team that analyses gameplay samples. The other
  checks work without it.

This repository is **BlockStorm's fork of [intave/intave](https://github.com/intave/intave)**. Intave is made by the
Intave team. BlockStorm maintains this fork for its own network and publishes it so that others can use the same
patches. It is upstream `master` (commit [`4f18a06`](https://github.com/intave/intave/commit/4f18a06dce4066fa433d44cdd637472a928a73b0))
with a set of patches on top. It does not replace upstream Intave: upstream is still where Intave is developed.

## What this fork changes

- Four of RobinBr26's upstream pull requests about riding and item use, included before upstream accepts them
  (#278, #279 and #280 are open upstream; #281 was closed upstream, see [Fork Changes](Fork-Changes))
- False-positive fixes: block placement and break speed after lag, flying through water or lava on pre-1.16.4 clients,
  carpets, the sprint food rule, client version detection for 1.21.4–1.21.10 and 26.1.x
- 1.8 servers with ProtocolLib 5: item use in the air (golden apples) works again, and the placement checks run again
- `kickip` and the rejoin delay no longer treat a proxy's local or private address as one player
- Folia: threshold commands now run
- Three new combat heuristics, and reporting for the existing sprint/sneak toggle heuristic. These are new
  detections, not only fixes. See [Configuration](Configuration#heuristics-added-by-this-fork) to tune or turn them off.
- CI: GitHub Actions are pinned to commit SHAs and kept up to date by Dependabot

Every change is described on [Fork Changes](Fork-Changes).

> **There are no prebuilt releases of this fork.** The downloads in upstream's README (Auto Loader, Nightly Build,
> Modrinth) are upstream's builds and **do not include these patches**. To run this fork, build it yourself:
> see [Building from Source](Building-from-Source).

## Pages

| Page | Contents |
|---|---|
| [Installation](Installation) | Requirements, which jar to use, first start, updating |
| [Building from Source](Building-from-Source) | Build commands, output jars, version string |
| [Configuration](Configuration) | `config.yml`, `advanced.yml`, thresholds, placeholders |
| [Commands and Permissions](Commands-and-Permissions) | `/intave` subcommands, permissions, trust factors |
| [Fork Changes](Fork-Changes) | Every change compared to upstream, and why |
| [Original README](Original-README) | Upstream's README, unchanged |

## More documentation

- Upstream's documentation: [docs.intave.ac](https://docs.intave.ac/), with the
  [getting started guide](https://docs.intave.ac/guides/intave-01-getting-started.html) and the
  [list of checks](https://docs.intave.ac/mechanics/checks-01-overview.html). It describes upstream's builds, and
  almost all of it also applies to this fork.
- Developer documentation (code structure, block system, code style) is in the repository's
  [`docs/`](https://github.com/BlockStormHU/mc-intave-fork/tree/master/docs) folder.

## License

Intave is **source-available, not open source**. It is licensed under the
[PolyForm Perimeter License 1.0.0](https://github.com/BlockStormHU/mc-intave-fork/blob/master/LICENSE.md):

- You may use it for any purpose, and change it, also on commercial servers.
- You may not use it to provide others any product that competes with Intave.
- Anyone you give a copy to must also get the license terms (or their URL).

This fork is distributed under the same license. Intave uses third-party libraries that have their own licenses.
