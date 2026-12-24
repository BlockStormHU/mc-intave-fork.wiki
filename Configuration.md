# Configuration

Intave's files are in `plugins/Intave/`. There are two ways to configure it:

| Mode | Files you edit | When to use it |
|---|---|---|
| `config: THIS` (default) | `config.yml` only | Most servers. You set the main options, and everything else comes from the defaults built into the jar. |
| `config: ADVANCED` | `advanced.yml` | You need to change thresholds, single checks, logging, filters and so on. |

Restart the server after you change a file. Intave has no reload command. If a file has errors, Intave says so in the
console, and players with `intave.command` get a warning on join.

> The default files are
> [`config.yml`](https://github.com/BlockStormHU/mc-intave-fork/blob/master/src/main/resources/config.yml) and
> [`advanced.yml`](https://github.com/BlockStormHU/mc-intave-fork/blob/master/src/main/resources/advanced.yml).
> Their comments come from upstream and are worth reading.

## `config.yml`

| Key | Default | Meaning |
|---|---|---|
| `config` | `THIS` | Which config to use. `THIS` (or `simple`) uses this file. `ADVANCED` (or `adv`) uses `advanced.yml` and ignores the rest of this file. `ONLINE` is marked as planned and is not implemented. |
| `prefix` | `"&8[&c&lIntave&8]&7 "` | Chat prefix. `&` color codes work. |
| `kick-commands` | `intave internals kickip …`, `kick {player} …` | Commands used wherever the default thresholds say `$kick$` |
| `ban-commands` | `intave internals kickip …`, `ban {player} Cheating / {log-id}` | Commands used wherever the default thresholds say `$ban$` |
| `cloud-token` | `"ct_EXAMPLE-TOKEN"` | Token for the paid cloud features. Leave it as it is if you don't have one. |
| `physics-mm` | `BARELY` | How hard movement violations are set back: `AGGRESSIVE`, `CAREFUL`, `LENIENT`, `BARELY` or `SILENT` |
| `rejoin-delay` | `3600` | After Intave kicks a player, how long they cannot rejoin, **in ticks** (20 ticks = 1 second; the default is 3 minutes). Upstream's comment says seconds, but the code uses ticks; this fork fixes the comment. |
| `privacy` | `BEST_DETECTION` | Cloud privacy: `HIGHEST_PRIVACY` sends only the player UUID and usage data. `BEST_DETECTION` also sends the IP address, for cross-account detection. |
| `verbose` | `"{prefix} &c{player}&7/{trust-color}&7 {message} {details} (+{vladded} -> {vl})"` | Format of violation messages (`/intave verbose`) |
| `notify` | `"{prefix} &c&lInfo&8: &7{text}"` | Format of notifications (`/intave notify`) |

Each key above sets one value in the advanced settings: `physics-mm` sets `check.physics.mitigation`, `rejoin-delay`
sets `rejoin.delay`, `prefix`, `verbose` and `notify` set `layout.*`, `cloud-token` sets `check.cloud.token`, and
`privacy` sets `check.cloud.privacy-mode`.

> If `plugins/Intave/settings.yml` exists, Intave uses its old (legacy) configuration format and ignores `config.yml`.

## `advanced.yml`

When `config: ADVANCED` is set and `plugins/Intave/advanced.yml` does not exist yet, Intave creates the file the
next time it starts or stops. It fills in your `config.yml` values and your `kick-commands` and `ban-commands`. If the
file was created at startup, Intave still runs with the built-in defaults until the next restart, so **restart once
more** after switching. From then on, only `advanced.yml` counts: changes to `config.yml` have no effect, and updating
Intave does not change the file.

The main sections:

| Section | Contents |
|---|---|
| `check.<name>` | One section per check: `physics`, `timer`, `heuristics`, `attackraytrace`, `interactionraytrace`, `clickpatterns`, `clickspeedlimiter`, `breakspeedlimiter`, `protocolscanner`, `placementanalysis`, `inventoryclickanalysis`, `cloud`. Each has `enabled` (except physics and timer), its own options, and `thresholds`. |
| `storage` | `recover-vl` (default `true`): keep violation levels when a player switches servers. |
| `blacklist`, `clientwarning` | The anticheat blacklist and the client warning |
| `compatibility` | Workarounds for specific server software, invisible scoreboards and so on |
| `command` | `hide` (default `true`): only players with `intave.command` can see or use `/intave` and `/iac`. `reroute`: command aliases (the default maps `/alerts` to `/intave verbose` and `/cps` to `/intave cps`). `fix-tab-kicks` (default `false`): a workaround for 1.12 tab-complete kicks, which turns off `hide` and `reroute`. |
| `rejoin` | `delay` (ticks, default `3600`), `refresh` (default `true`), `message` |
| `fault-kicks` | Kicks for protocol faults. Upstream says to turn these off only for serious problems, and only after reporting them. |
| `filter` | Removes some data from packets that cheats could use (`equipmentdata`, `health`, `vanish`) |
| `logging` | File log and console output; `verbose-mode` is `ALL`, `MITIGATED` (default) or `SELECTED` |
| `layout` | `prefix`, `verbose`, `notify` message formats |

For what each check detects, see upstream's [list of checks](https://docs.intave.ac/mechanics/checks-01-overview.html).

### Thresholds

Each check keeps a violation level (VL) per player. Under `thresholds`, you list the commands to run when the VL
reaches a value:

```yaml
thresholds:
  20: "intave internals sendnotify &c{player}&7/{trust-color}&7 is acting computer-like #1"
  50:
    - "intave internals storelog {player} {check} {vl}"
    - $kick$
```

- The value is one command or a list of commands. The console runs them, without a leading `/`.
- `$kick$` and `$ban$` stand for your `kick-commands` and `ban-commands`.
- Upstream's comments mark which checks are safe to ban on (for example `AttackRaytrace` reach) and which are not
  (`DO NOT BAN` on physics, click patterns and inventory checks).
- On Folia, the fork ran threshold commands on the global region thread until 2026-12-17. Upstream runs them on the player's region
  thread, where Folia refuses to run them.

### Heuristics

`check.heuristics` lists how much each heuristic adds to the Heuristics VL. `-1` turns that heuristic off. `0` keeps
it running (combat nerfs still apply), but it adds no VL. By default, the Heuristics VL notifies at 20 and 40 and
kicks at 50.

### Heuristics added by this fork

> **Not current:** `master` has been at upstream's code since 2026-12-17 and does not contain these heuristics.

| Key | Default VL | Detects | Runs for |
|---|---|---|---|
| `multi-target` | `5` | Two different entities attacked in one client tick (multi/switch aura) | 1.8 clients on 1.8 servers, and 1.21.2+ clients on 1.21.2+ servers |
| `attack-while-blocking` | `5` | Attacks while blocking, or in the tick when blocking ends (autoblock) | Sword blocking: 1.8 clients on 1.8 servers. Shield: 1.9+ clients on 1.9+ servers. Never when ViaVersion translates between those groups. |
| `rotation-duplicate` | `3` | The same rotation sent again (silent rotations of aura/scaffold modules) | All clients except 1.17–1.20.6. It pauses after teleports and server-set rotations. |

The existing `sprint-toggles` heuristic (default `2`) now reports violations. In upstream, it calculated them but
never reported them.

These heuristics are on by default, **also when `advanced.yml` is older and does not contain the keys**: a missing key
uses the default VL above. To turn one off, add the key with `-1`. `multi-target`, `attack-while-blocking` and
`sprint-toggles` add VL only when a detection repeats within a minute.

## Placeholders

These placeholders work in threshold commands and message formats, written as `{name}` or `%name%`:

| Placeholder | Value |
|---|---|
| `{player}`, `{playername}`, `{uuid}` | Player name, UUID |
| `{ip}`, `{address}` | Player IP address |
| `{check}`, `{checkname}` | Check name |
| `{message}`, `{details}`, `{details-raw}` | Violation message and details |
| `{vl}`, `{vlbefore}`, `{vladded}` | VL after the violation, before it, and the increase |
| `{trust}`, `{trust-colored}`, `{trust-color}`, `{trust-color-code}` | Player's trust factor (`{trust-color}` is the colored name) |
| `{latency}`, `{jitter}` | Player's latency and jitter |
| `{version}`, `{client}` | Client version and client brand |
| `{world}` | World name |
| `{tps}` | Server TPS |
| `{prefix}` | The configured prefix |
| `{text}` | The notification text (in `notify` only) |
| `{log-id}` | Meant for a log ID. This build always replaces it with `No Log-Id` before running the command. |
