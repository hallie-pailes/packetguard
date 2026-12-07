# Testing and Results

Use a **private test server only**. The attacks are protocol-level checks of our own defense, not new exploits. Commands and setup are in `README.md`. This file explains what was tested, why, what we measured, and what we did not test.

## Systems compared

| ID | What it is |
|---|---|
| A | PacketGuard in MONITOR with `shadowEvaluation`, relay in passthrough: records what the mod would reject and at which visibility level |
| B | Proxy baseline: the relay in `filter` mode (packet and connection rules only) |
| C | PacketGuard in ENFORCE with the full rule set |
| C-P | C with `visibilityCeiling` = `PACKET` |
| C-C | C with `visibilityCeiling` = `CONNECTION` |
| AE | Anti-Exploit 2.1.15 alone (no PacketGuard, no proxy), default checks, `doLogging` on in the runs we report |

Strike-based kicks were off during attack runs (`kickOnStrikeLimit: false`) so every packet of a flood is evaluated. We did not run the combined proxy-plus-mod setup.

## RQ1: effectiveness (attack suite)

Attacks are built from the 26.3 wire formats and injected after login into a live connection by the relay. Each attack is sent 5 times (floods: 500 packets; the oversized payload: 3 times).

| # | Attack | Packet | Information needed |
|---|---|---|---|
| A1 | Click with no menu open (container id 77) | container click | `GAME_STATE` |
| A2 | Slot 200, beyond the open menu | container click | `GAME_STATE` |
| A3 | Absurd slot number (30000) | container click | `PACKET` |
| A4 | Negative container id | container click | `PACKET` |
| A5 | Block use far out of reach | block use | `GAME_STATE` |
| A6 | Block break far out of reach | block action | `GAME_STATE` |
| A7 | Creative-slot packet while in survival | creative slot | `GAME_STATE` |
| A8 | Click flood (500) | container click | `CONNECTION` |
| A9 | Custom-payload flood (500, on `minecraft:brand`) | custom payload | `CONNECTION` |
| A10 | Payload on a channel whose policy needs an open menu (stand-in channel) | custom payload | `GAME_STATE` |
| A11 | 40,000-byte payload | custom payload | `PACKET` |

A5 and A6 targeted a block 5000 blocks away in the first evaluation. In the later comparison run they targeted a lever and a stone block about 27 blocks from the player (outside reach, inside loaded chunks) so the effect is visible in the world. Procedure: `README.md`, Step 6.

### Results: proxy vs. mod (first evaluation, single client, 26.3)

| Attack | Proxy | Mod (ENFORCE) | C-P | C-C |
|---|---|---|---|---|
| A1 | 0/5 | 5/5 | 0/5 | 0/5 |
| A2 | 0/5 | 5/5 | 0/5 | 0/5 |
| A3 | 5/5 | 5/5 | 5/5 | 5/5 |
| A4 | 5/5 | 5/5 | 5/5 | 5/5 |
| A5 | 0/5 | 5/5 | 0/5 | 0/5 |
| A6 | 0/5 | 5/5 | 0/5 | 0/5 |
| A8 | 375/500 | 380/500 | 0 | 380/500 |
| A9 | 398/500 | 400/500 | 0 | 400/500 |
| A10 | not run | 5/5 flagged in MONITOR | n/m | n/m |
| A7 | dropped by vanilla while decoding | same | | |
| A11 | 3/3 | not visible to the mod | | |

This supports the ablation: with the ceiling at `CONNECTION` the mod blocks the same attacks as the proxy (apart from A11), so the extra detections come from the information level and not from a stricter implementation.

### Results: PacketGuard vs. proxy vs. Anti-Exploit (comparison run, near-block file, n = 1 each)

| Attack | PacketGuard | Proxy | Anti-Exploit |
|---|---|---|---|
| A1 | 5/5 | 0/5 | none logged |
| A2 | 5/5 | 0/5 | none logged |
| A3 | 5/5 | 5/5 | none logged |
| A4 | 5/5 | 5/5 | none logged |
| A5 | 5/5 | 0/5 | none logged |
| A6 | 5/5 | 0/5 | 5/5 logged |
| A8 | 380/500 | 374/500 | none logged |
| A9 | 400/500 | 397/500 | none logged |
| A7 | 0/5 | 0/5 | none logged |
| A11 | not visible | 3/3 | not visible |

Of the nine attack classes that reach the server's handlers (A1 to A9), PacketGuard rejected 8, the proxy 4 (A3, A4, A8, A9) and Anti-Exploit logged 1 (A6). The Anti-Exploit column counts log lines, not blocked packets. Its log read "Failed block break action, player cannot see block", so its check appears to be line-of-sight based. The flood counts differ from the first run by a few packets, which is within run-to-run variation of the wall-clock rate buckets.

### How to read an attack run

For PacketGuard and the proxy, `tools/analyze.py attacks` counts an attack as detected when an event of the same packet kind falls inside the attack's time window (plus or minus 1.5 s). `reachedServer` in `attack_log.jsonl` only means the relay forwarded the packet. In passthrough it equals the sent count, so it does not show that a defense blocked anything. For Anti-Exploit and vanilla, which write no event file, judge by console lines, kicks and the world checks (lever, stone, hotbar stack). Report "no observable effect" when nothing shows a rejection, and call an attack "blocked" only if a log line or a kick shows it.

## RQ2: false positives (benign workload)

One person played about 15 minutes through the relay in MONITOR mode: chests, crafting, furnace, anvil, shift-click, drag-distributing, fast clicking, block breaking and placing at the edge of reach, and about one minute in creative mode. The mod and the proxy saw the same session.

| | Packets evaluated | Rejected | Rate |
|---|---|---|---|
| Mod | 896 | 0 | 0 (95% upper bound about 0.33%, rule of three) |
| Proxy | 905 | 0 | 0 |

## RQ3: overhead

Per-packet validation time during the same session (the mod's histogram uses power-of-two bins, so values are bin upper edges):

| | p50 | p99 |
|---|---|---|
| Mod | about 33 µs (32768 ns bin) | about 131 µs |
| Proxy (includes Python decoding) | 30.5 µs | 54.6 µs |

The two columns measure different spans and are not a head-to-head comparison. Both are small against the 50 ms tick budget. **Server tick time (MSPT) with and without the mod was not measured**, so we make no claim about overhead under load.

## Not tested

- Tick time (MSPT) with and without the mod, with many bot clients, and the cost of the single event-log lock under a multi-player flood.
- Multiple simultaneous players, high-latency or jittery clients, and a stricter tolerance trade-off.
- A real vulnerable mod. A10 uses a stand-in channel and a policy we supplied.
- Any third-party tool other than Anti-Exploit (ExploitFixer, SS Anti-Cheat Stack, Firewall, PacketFixer, CheaterDeleter do not list 26.3). Anti-Exploit was run at its default checks only, once, and with logging off its silent behavior was not established.
- A proxy that tracks game state, and the combined proxy-plus-mod setup.

## Threats to validity

- The attack suite may miss classes of exploit.
- One client, one machine, one run per condition.
- Hooks and packet layouts are tied to Minecraft 26.3. Behavior may differ on other versions.

## Automated tests

- `python -m unittest baseline.tests.test_baseline -v` from the repository root: the proxy rules, wire format, state machine, a TCP end-to-end run with a fake upstream, and attack injection.
- `EngineSim` (47 checks against stub Minecraft classes): the rule logic, ceilings, shadow evaluation, hot reload and metrics. Commands: `README.md`, Step 1.

These test the logic. The Minecraft bindings were checked by building against 26.3 and running on a real server.