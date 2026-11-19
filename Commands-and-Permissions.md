# Commands and Permissions

Intave has one command, `/intave`, with the alias `/iac`. All features are subcommands.

- `intave.command` is the base permission for staff. With `command.hide: true` (the default), Intave rewrites
  `/intave` and `/iac` typed by players without it, so the command looks unknown, and removes it from their tab
  completion. This works on the chat packet, and it may not catch commands from newer clients (1.19+), which send
  commands in a separate packet. Don't rely on it as an access control.
- `version`, `dump` and `record` have no permission of their own. Any player who can reach `/intave` can run them.
  `record` writes files to the server (see below).
- `/intave` with no arguments lists the subcommands you are allowed to use.
- Each subcommand checks its own permission as well. Permission checks apply only to players: the console can run
  every subcommand that does not need a player.

## Staff commands

| Command | Permission | What it does |
|---|---|---|
| `/intave verbose [players…]` | `intave.command.verbose` | Toggle violation messages (for all players, or only the ones listed) |
| `/intave notify [players…]` (alias `notifications`) | `intave.command.notify` | Toggle notifications (the `sendnotify` messages from thresholds) |
| `/intave alerts` (alias `alert`) | `intave.command.verbose` | Same as `/intave verbose`; hidden from the list |
| `/intave info <player>` | `intave.command.verbose` | Show information about a player |
| `/intave history <player>` (alias `logs`) | `intave.command.history` | Show a player's violation history; also works for offline players |
| `/intave cps [player]` (alias `clicks`) | `intave.command.cps` | Show the click visualizer |
| `/intave combatmodifiers` (alias `cms`) | `intave.command.combatmodifiers` | Toggle combat modifier debug messages |
| `/intave debug <type>` | `intave.command.verbose` | Toggle a type of debug message |
| `/intave check disable <check>` | `intave.command.check` | Turn a check off until the next restart. `physics` and `timer` cannot be turned off. |
| `/intave check enable <check>` | `intave.command.check` | Turn a check back on |
| `/intave cloud status` | `intave.command.cloud` | Show the cloud connection status |
| `/intave cloud transmission` | `intave.command.cloud` | Show the players' transmission status |
| `/intave cloud command <command…>` | `intave.command.cloud` | Send a command to the cloud |
| `/intave version` | none | Show the Intave version |
| `/intave dump` | none | Show the client, server, ProtocolLib and Intave versions, with a button to copy them for a bug report |
| `/intave record` | none | Start or stop recording your own movement to `plugins/Intave/recordings/` (for physics bug reports) |

Check names are the section names in `advanced.yml`: `physics`, `timer`, `heuristics`, `attackraytrace`,
`interactionraytrace`, `clickpatterns`, `clickspeedlimiter`, `breakspeedlimiter`, `protocolscanner`,
`placementanalysis`, `inventoryclickanalysis`, `cloud`. Tab completion lists them.

## Console commands (`internals`)

These commands are meant for threshold commands, which the console runs. `sendnotify` and `kickip` are off for all
players by default. `storelog` uses a permission that is not declared, so operators can run it too (see
[Permissions](#permissions)).

| Command | Permission | What it does |
|---|---|---|
| `intave internals sendnotify <message…>` | `intave.command.internals.sendnotify` | Send a notification to everyone who has notifications on |
| `intave internals storelog <player> <check> <vl>` | `intave.command.internals.storelog` | Save a violation to the player's history |
| `intave internals kickip <player> <message>` (alias `collectivekick`) | `intave.command.internals.collectivekick` | Kick every *other* player who has the same IP address as `<player>` |

**Fork change:** `kickip` does nothing when the player's address is a loopback, private, link-local or IPv6
unique-local address. Behind a proxy without IP forwarding, all players have the proxy's address, so in upstream one
`kickip` kicked the whole server.

## Diagnostics and performance

`/intave diagnostics …` and `/intave performance …` (alias `timings`) are tools for testing and debugging Intave.
Both need `intave.command.diagnostics.*`. Each `diagnostics` subcommand also needs
`intave.command.diagnostics.performance` or `intave.command.diagnostics.statistics`, and each `performance` subcommand
needs `intave.command.diagnostics`. Operators have all of these by default.

Some of these subcommands change the game for other players: one gives everyone resistance, others spawn fireballs or
spam teleports and velocity. **Don't give these permissions to normal staff on a live server.** To see the full list,
look at
[`DiagnosticsStage.java`](https://github.com/BlockStormHU/mc-intave-fork/blob/master/src/main/java/de/jpx3/intave/command/stages/DiagnosticsStage.java)
and
[`PerformanceStage.java`](https://github.com/BlockStormHU/mc-intave-fork/blob/master/src/main/java/de/jpx3/intave/command/stages/PerformanceStage.java).

## Permissions

These are declared in `plugin.yml`:

| Permission | Default | Meaning |
|---|---|---|
| `intave.command` | op | Use `/intave` at all, see the version, get config error warnings on join |
| `intave.command.verbose` | op | `verbose`, `alerts`, `info`, `debug` |
| `intave.command.notify` | op | `notify` |
| `intave.command.cps` | op | `cps` |
| `intave.command.combatmodifiers` | op | `combatmodifiers` |
| `intave.command.check` | op | `check enable` / `check disable` |
| `intave.command.cloud` | op | `cloud status`, `cloud transmission`, `cloud command` |
| `intave.command.diagnostics` | op | `performance …` subcommands; includes `…diagnostics.performance` and `…diagnostics.statistics` |
| `intave.command.diagnostics.performance` | op | Most diagnostics subcommands |
| `intave.command.diagnostics.statistics` | op | `diagnostics statistics`, `resync`, `threaddump`, `packetlog` |
| `intave.command.noupdate` | false | Don't show version or update notices on join |
| `intave.command.internals` | false | Includes the `internals` permissions below |
| `intave.command.internals.sendnotify` | false | `internals sendnotify` |
| `intave.command.internals.collectivekick` | false | `internals kickip` |
| `intave.command.internals.delay`, `.rejoinblock`, `.bot` | false | Declared, but no command in this version uses them |
| `intave.command.proxy` | false | Declared, but the `proxy` command is disabled in the code |
| `intave.bypass` | false | **Trust factor BYPASS: the player is not checked at all** |
| `intave.trust.green` | op | Trust factor GREEN |
| `intave.trust.yellow` | false | Trust factor YELLOW |
| `intave.trust.orange` | false | Trust factor ORANGE (also the default when no trust permission is set) |
| `intave.trust.red` | false | Trust factor RED |
| `intave.trust.darkred` | false | Trust factor DARK_RED |

The code also checks some permissions that are **not** declared in `plugin.yml`: `intave.command.history`,
`intave.command.internals.storelog`, and the gate permissions `intave.command.diagnostics.*` and
`intave.command.internals.*`. Bukkit treats permissions that are not declared as operator-only. To give one to a
player who is not an operator, grant that exact name with your permission plugin.

## Trust factors

Every player has a trust factor. It changes how much tolerance the checks allow before Intave steps in:

`BYPASS` > `GREEN` > `YELLOW` > `ORANGE` > `RED` > `DARK_RED`

- Intave gives the first trust factor in that order whose permission the player has. A player without any of them
  gets `ORANGE`.
- Operators have `intave.trust.green` by default, so they are `GREEN`.
- `BYPASS` turns Intave off for that player. Bedrock players who join through Floodgate get `BYPASS` automatically.
- **Be careful with wildcard permissions** (`*`, `intave.*`) in your permission plugin: they include `intave.bypass`.

The amount of tolerance at each trust level is built into the jar
([`trustfactor.yml`](https://github.com/BlockStormHU/mc-intave-fork/blob/master/src/main/resources/trustfactor.yml)), and you
cannot change it in the config.
