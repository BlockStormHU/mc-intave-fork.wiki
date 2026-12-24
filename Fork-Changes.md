# Fork Changes

> **Not current.** `master` was brought back to upstream on 2026-12-17 and carries none of the changes below. The page is
> kept as a record of the patches the fork had before.

This fork is upstream [intave/intave](https://github.com/intave/intave) `master` at commit
[`4f18a06`](https://github.com/intave/intave/commit/4f18a06dce4066fa433d44cdd637472a928a73b0), plus the changes below.
No upstream feature has been removed. To see the full diff:
[`intave:master...BlockStormHU:master`](https://github.com/intave/intave/compare/master...BlockStormHU:Intave:master).

We fix problems we run into on our network. When a fix also makes sense for upstream, the goal is to get it into
upstream, so that fewer changes stay in this fork.

## Upstream pull requests included early

These pull requests by RobinBr26 are open (or were closed) in upstream. This fork includes them now.

| Upstream PR | Status upstream | Change |
|---|---|---|
| [#279](https://github.com/intave/intave/pull/279) | open | **Riding:** collision checks for a mounted player use the vehicle's dimensions. A mounted setback now dismounts the rider and follows the dismount teleport, so the player can move again afterwards. Corrections that arrive after recovery has started are also handled. Fixes [#274](https://github.com/intave/intave/issues/274) (desync after jumping on a horse under a low ceiling). |
| [#278](https://github.com/intave/intave/pull/278) | open | **Item use effects:** reads the item's real use effects from the item stack, including changed and removed components. Items that do not slow the player down are no longer counted as slowdown spam. Fixes [#275](https://github.com/intave/intave/issues/275) (false positives with spears). |
| [#280](https://github.com/intave/intave/pull/280) | open | **Delayed item use flags:** when the server stops an item use late, Intave applies that to the current item use state. A shield raised again under latency is no longer flagged. Merged together with the restriction check from #278. Fixes [#276](https://github.com/intave/intave/issues/276). |
| [#281](https://github.com/intave/intave/pull/281) | closed, not merged | **Block breaking while riding:** skips the strict line-of-sight check when a mounted player breaks a block, the same exception that already exists for mounted right-clicks. Break tracking, break speed checks and block protection stay on. Upstream would rather compute the correct eye position for mounted players, so this fork keeps the simpler fix until upstream has one. Fixes [#277](https://github.com/intave/intave/issues/277). |

## False-positive fixes

- **Block placement after lag.** The placement `Speed` and `Sneak` checks measured the time between placements on the
  server thread. After a TPS dip, the queued placements ran back to back and looked like very fast building. They now
  use the time the placement packets arrived. Each packet is matched to its placement by position, so clicking a
  container with a block in your hand does not count as building.
- **Break speed and jitter.** A network stall could deliver the "start breaking" packet late, together with later
  packets, which made a normal break look too fast. The 100 ms tolerance now also adds twice the player's connection
  jitter, up to 250 ms.
- **Flying through water or lava on clients older than 1.16.4.** These clients get an extra upward push in fluids even
  while flying. Intave now simulates it.
- **Carpets.** Intave always uses the vanilla carpet collision box (1/16 block). Some 1.8 server forks remove the
  server-side carpet box, which made every step onto a carpet look like a fall. 1.7 clients keep their special
  handling, and pale moss carpet keeps its server shape.
- **Sprinting and food.** Same rule as the vanilla client: sprinting needs a food level above 6, unless the player
  can fly.
- **1.21.4 to 1.21.10 clients.** These protocol versions were missing from the built-in version table, so these
  clients were treated as 1.21.11 and got the wrong collision boxes for some blocks on newer servers.
- **26.1.x clients on a 26.1.2 server.** They were treated as outdated, which turned off the checks that only run for
  up-to-date clients. A client on the server's own protocol version is no longer considered outdated.

## Fixes for 1.8 servers with ProtocolLib 5

ProtocolLib 5 registers the 1.8 block-place packet under a different name (`USE_ITEM_ON`). Because of that, in upstream:

- **Using an item in the air was blocked**, for example eating a golden apple. Intave saw an invalid block position
  instead of an item use.
- **Most of the placement checks never ran**, including `Speed`, `Sneak`, `SmartSpeed`, `RotationFlick`, `PacketOrder`,
  `JumpAndPlace`, `Facing`, `Constraint`, `BlockRotation` and `Stability`. The same was true for the blocking heuristic
  and a few internal trackers.

Both are fixed. **Note:** on these servers, placement checks that were silent before now run and can flag players.

## Proxy setups

- `intave internals kickip` and the IP part of the rejoin delay now skip loopback, private, link-local and IPv6
  unique-local addresses. Behind a proxy without IP forwarding, every player has the proxy's address, so in upstream a
  single `kickip` kicked the whole server and the rejoin delay locked everyone out. The rejoin delay for the kicked
  player's own account still applies.
- The default `config.yml` now says that `rejoin-delay` is in ticks. The comment said seconds, but the code has always
  used ticks.

## Folia

- Threshold commands (notifications, kicks, bans) now run on the global region thread. In upstream, they were sent to
  the player's region thread, where Folia refuses to run commands, so none of them ran on Folia.
- The native-scoreboard self-test is skipped on Folia, which does not support the Bukkit scoreboard API.

## New detections

These are additions, not fixes. They add VL to the **Heuristics** check, which by default kicks at VL 50:

| Heuristic | Default VL | Detects |
|---|---|---|
| `multi-target` | 5 | Two different entities attacked in one client tick (multi/switch aura) |
| `attack-while-blocking` | 5 | Attacking while blocking with a sword or shield, or in the tick when blocking ends (autoblock) |
| `rotation-duplicate` | 3 | The same rotation sent again (silent rotations from aura or scaffold modules) |
| `sprint-toggles` (existing) | 2 | Two sprint or sneak changes in one tick (w-tap / extra knockback modules). Upstream calculated this but never reported it. |

How they avoid false positives:

- They only compare the order of the client's own packets, so latency and jitter do not trigger them.
- `multi-target` and `sprint-toggles` need exact client ticks. They run only where tick ends can be seen: 1.8 clients
  on 1.8 servers, and 1.21.2+ clients on 1.21.2+ servers. They are off when ViaVersion translates between versions.
- `attack-while-blocking` runs for sword blocking with 1.8 clients on 1.8 servers, and for shields with 1.9+ clients
  on 1.9+ servers. A block ends when the client confirms a slot change, drops an item, clicks in an inventory, or
  replaces the item in the blocking hand (durability updates of the other hand don't count), so block-hitting at
  normal ping is not flagged.
- `rotation-duplicate` skips 1.17–1.20.6 clients (they repeat their rotation before every item use) and pauses after
  teleports and server-set rotations.
- `multi-target`, `attack-while-blocking` and `sprint-toggles` add VL only if the detection happens again within a
  minute.

They are on by default, also on servers whose `advanced.yml` does not contain the new keys. To turn one off, set it to
`-1`. See [Configuration](Configuration#heuristics-added-by-this-fork).

## CI and repository

- All GitHub Actions in the workflows are pinned to full commit SHAs, and Dependabot keeps them up to date.
- This fork's CI builds and tests every push. Only upstream's repository publishes releases, nightly builds and
  Modrinth/Hangar versions. See [Building from Source](Building-from-Source#what-ci-does).
