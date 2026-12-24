# Installation

## Requirements

| | Requirement |
|---|---|
| **Server** | Spigot, Paper or Folia (and their forks, such as Purpur), Minecraft **1.8.8 to 26.3**. The plugin declares Folia support. |
| **Java** | The Java version your server version needs. Intave is compiled for Java 8, so it runs on Java 8 and newer. |
| **ProtocolLib** | **Required.** If `plugins/ProtocolLib.jar` is missing, Intave downloads it on its first start (see below). |
| **ViaVersion** | Optional. If installed, Intave uses it to read each player's client version. |
| **Floodgate** | Optional. Bedrock players who join through Floodgate get the `BYPASS` trust factor, so they are not checked. |
| **Internet access** | Used at startup: see [Network access](#network-access). |

The repository's CI tests every build on these server versions: 1.8.8 (PandaSpigot), 1.9.4 (Spigot), and Paper
1.12.2, 1.14.4, 1.15.2, 1.16.5, 1.17.1, 1.18.2, 1.19.4, 1.20, 1.20.1, 1.20.2, 1.20.4, 1.21.1, 1.21.3, 1.21.4,
1.21.7, 1.21.11, 26.1.2, 26.2 and 26.3.

### ProtocolLib auto-download

If no ProtocolLib plugin is loaded and there is no `plugins/ProtocolLib.jar`, Intave downloads one on its first
start. Which one depends on the server version:

| Server version | Downloaded ProtocolLib |
|---|---|
| 1.21.10, 1.21.11, 26.1, 26.2, 26.3 | ProtocolLib `dev-build` from GitHub (dmulloy2/ProtocolLib) |
| other 1.19, 1.20 and 1.21 versions | ProtocolLib 5.4.0 from GitHub |
| anything older | ProtocolLib 4.8.0 from the Intave team's download server |

If the download fails (for example, if the server has no internet access), install ProtocolLib into `plugins/`
yourself.

## Getting the plugin

**This fork has no GitHub releases.** You have two options:

1. **Build it yourself (recommended).** See [Building from Source](Building-from-Source). It takes one Gradle command.
2. **Download a CI build.** Every push to `master` runs the *Build and Release* workflow under
   [Actions](https://github.com/BlockStormHU/mc-intave-fork/actions/workflows/release.yml), which attaches both jars to the run.
   GitHub deletes these after 7 days, and you need to be logged in to GitHub to download them.

Do **not** use the downloads from upstream's README (Auto Loader, Nightly Build, Modrinth) if you want this fork.
Those are upstream's builds, and they are not built from this fork (which has no changes of its own at present). They are fine if you want plain upstream
Intave.

### Which jar?

The build produces two jars. Install **only one** of them:

| Jar | Size | What it does |
|---|---|---|
| `Intave.jar` | ~4 MB | Downloads its libraries (fastutil, Byte Buddy, Bouncy Castle, zstd-jni) from Maven Central into a local cache on its first start |
| `Intave-bundled.jar` | ~29 MB | Contains all libraries. Use it if the server cannot reach Maven Central. |

## Installing

1. Stop the server.
2. Copy `Intave.jar` *or* `Intave-bundled.jar` into `plugins/`. Remove any other Intave jar (including upstream's
   loader) first.
3. Optional: put ProtocolLib into `plugins/` yourself. Otherwise Intave downloads it (see above).
4. Start the server. Intave creates `plugins/Intave/config.yml`.
5. Edit the config (see [Configuration](Configuration)), then restart the server. Intave has no reload command.

## Network access

Intave makes these connections:

- **Maven Central**, if you use `Intave.jar`: to download its libraries. The files are cached after the first
  download.
- **GitHub**: to download ProtocolLib if it is missing, and to fetch the Intave team's list of service domains
  (from the `intave/domains` repository).
- **The Intave team's service servers**: for version information and, with a cloud token, the cloud features.

## After the first start

- Players with `intave.command` (operators by default) see a warning on join if `config.yml` or `advanced.yml` has
  errors.
- Builds of this fork have version strings like `dev-snapshot-67ffe915`, which the Intave team's version list does not
  include. Because of this, staff see *"This server is running an unlisted version of Intave"* when they join. This is
  expected. Give `intave.command.noupdate` to hide it.

## Updating

1. Build or download the new jar.
2. Stop the server, replace the jar in `plugins/`, start the server.

With `config: THIS` (the default), new default settings take effect automatically, because the advanced settings come
from the new jar. With `config: ADVANCED`, your `plugins/Intave/advanced.yml` is kept as it is. Compare it with the
[default file](https://github.com/BlockStormHU/mc-intave-fork/blob/master/src/main/resources/advanced.yml) after updates.
