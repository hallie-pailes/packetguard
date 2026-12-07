# PacketGuard: architecture, what each file does, and how it differs from existing work

This file describes the design as built and evaluated on Minecraft 26.3. For how to reproduce the results, see `README.md`. For the evaluation design and measured results, see `TESTING.md`.

## 1. The claim (narrowed)

We do **not** claim that "a mod can check packets against game state" is new: community tools already do parts of it (see section 4). What this project contributes is a **systematic, measured treatment**:

1. One rule model covering container, interaction and mod-payload packets.
2. Each rule is labelled by the **information it needs** (the visibility model), so the comparison with a network proxy is an ablation, not an argument.
3. Thread-safe, two-phase validation of custom mod payloads.
4. Measured detection, false positives and per-packet cost, against a protocol-aware proxy that uses the same thresholds, and a run against one third-party mod (Anti-Exploit).

What the measurements do and do not show, in one paragraph: the mod recognizes 8 of the 9 attack classes in our suite that reach the server's packet handlers, the proxy 4 and Anti-Exploit 1 (it logged A6 only). A vanilla control run showed that vanilla already ignores A5, A6 and A7 on its own, so for those attacks the benefit is recognition and logging, not prevention. Our statements about tools other than Anti-Exploit rest on their public pages, and in one case their source, not on running them.

## 2. Visibility model (the core idea)

| Level | Needs | Examples | Proxy can do it? |
|---|---|---|---|
| `PACKET` | only this packet's bytes | slot index in plausible range, container id >= 0, frame size | yes |
| `CONNECTION` | per-connection history | token-bucket rate per packet kind or per channel | yes |
| `GAME_STATE` | live server state | menu open? slot exists in *this* menu? creative mode? distance to block? | **no** |

`visibilityCeiling` in `config.json` hides rules above a level (the ablation). With `shadowEvaluation=true` in MONITOR mode, every rejection records `rejectedBy` (all rules that would reject) and `minVisibility` (the weakest level that suffices). So one run shows how much a proxy could ever have caught.

## 3. How a packet is checked

```
client ──► Netty network thread ──► (decode) ──► server main thread handler
                                       │                    │
                       custom payloads only:        container click, creative slot,
                       phase 1, thread-safe rules   block use, block action:
                       (structural, rate)           hook at the start of the handler
                                       │                    │
                                       └── re-queue ──►  phase 2 / main thread:
                                                         game-state rules read live state
                                                                   │
                                                         allow ► vanilla handler runs
                                                         reject ► MONITOR: log only
                                                                  ENFORCE: cancel + resync
```

- **Hooks.** Five vanilla handlers are patched with Mixin at the start of the method (`@Inject` at `HEAD`, cancellable): `handleContainerClick`, `handleSetCreativeModeSlot`, `handleUseItemOn`, `handlePlayerAction`, and `handleCustomPayload`. A bad hook stops server startup (`defaultRequire: 1`), so a wrong target is noticed at once.
- **Threads.** Vanilla re-queues most packets from the network thread to the main server thread. The container, creative and block hooks act only on the main thread, so the rules read a consistent state in the same tick as the handler. Custom payloads need two phases: the network thread cheaply runs the rules that need no game state, and a passing packet is re-queued with `server.execute` for the state-dependent rules on the main thread.
- **Rejection kinds.** *Hard* rejections count as strikes (a configurable number inside a window can kick the player). *Soft* rejections, such as a click for a menu that was just closed (a normal lag race), are blocked and logged but earn no strike.
- **Resync on reject.** In ENFORCE mode a blocked container packet re-sends the menu and cursor, and a blocked block packet acknowledges the sequence number and re-sends the real block state, so the client does not desync.
- **Modes.** `MONITOR` (log only, the default) and `ENFORCE` (block).

## 4. File-by-file

### Java mod (`src/main/java/com/packetguard`)

| File | Role |
|---|---|
| `PacketGuardMod.java` | Fabric entrypoint. Loads config, creates the engine, ticks it, polls the config file for hot reload (every 20 ticks), flushes metrics. |
| `PacketGuard.java` | Static holder so the mixins can reach the engine. |
| `mixin/ServerGamePacketListenerImplMixin.java` | Hooks the four game handlers (container click, creative slot, block use, block action) on the main thread, asks the engine, cancels the call on rejection. |
| `mixin/ServerCommonPacketListenerImplMixin.java` | Hooks custom (mod) payloads, with the two-phase flow above. The class name is historical: it targets `handleCustomPayload`. Counted once in metrics. |
| `compat/McCompat.java` | The only place that touches version-sensitive Minecraft accessors and the resync helpers. Moving to 26.3 required changes to eight accessors, since several packet classes became records and one moved packages. |
| `config/GuardConfig.java` | JSON config: mode, ceiling, shadow evaluation, disabled rules, structural limits, reach tolerance, rates, payload policies, strikes. A bad file on reload keeps the old config. |
| `core/Visibility.java`, `Phase.java` | The visibility levels, and which levels may run on which thread. |
| `core/Rule.java` | Rule interface: id, visibility, which packet kinds, check. |
| `core/RuleEngine.java` | Runs rules cheapest-first, applies ceiling, shadow and disabled rules, strikes and kick, writes events, records metrics. |
| `core/PlayerState.java`, `TokenBucket.java` | Per-player buckets and strike window (tick based). |
| `core/PacketKind.java`, `PacketInfo.java`, `Verdict.java` | Neutral packet description and result (allow, reject, soft reject). |
| `core/Metrics.java`, `EventLog.java` | `metrics.csv` (counts, per-rule, minimum visibility, latency p50 and p99 from a log2 histogram) and `events.jsonl`. The server keeps the events file open: stop the server before moving or deleting it. |
| `rules/StructuralRule` (PACKET) | Slot range and non-negative container id. |
| `rules/RateLimitRule` (CONNECTION) | Per-kind and per-channel token buckets. |
| `rules/ContainerContextRule` (GAME_STATE) | A click that names a menu that is not the open one is a soft reject; spectators are rejected. |
| `rules/SlotBoundsRule` (GAME_STATE) | The slot must exist in the *actual* open menu (a proxy only knows the global range). |
| `rules/CreativeModeRule` (GAME_STATE) | Creative-slot packets only in creative mode. |
| `rules/ContainerRangeRule` + `MenuGeometry` (GAME_STATE) | The player must still be within range of the backing block, checked per packet and not only when the menu opens. |
| `rules/ReachRule` (GAME_STATE) | Block use or break from the eye position against the server's interaction range plus a tolerance (limit floored at zero). |
| `rules/PayloadPolicyRule` (GAME_STATE) | Per-channel policy: player alive, not spectator, menu open, within a menu distance. |

Defaults used in the evaluation: structural slots -999 to 4096, negative container id rejected, `reachTolerance` 1.5, `maxContainerDistance` 8, rates (capacity / refill per tick) click 120/+20, creative slot 60/+10, block use 30/+4, block action 60/+8, payload 100/+10, strike limit 20 in 1200 ticks.

### Python baseline (`baseline/`)

| File | Role |
|---|---|
| `mcwire.py` | VarInt, framing, positions, field reader and writer (no compression or encryption). |
| `profile.py`, `profiles/26.3.json`, `profiles/template.json` | Version-specific packet ids and layouts as data. The 26.3 profile was read from the game jar. The relay refuses to filter with an unverified profile. |
| `rules.py` | Proxy rules: frame size, structural (PACKET), rate limit (CONNECTION). Same thresholds, read from the mod's `config.json`. Wall-clock buckets, since a proxy has no tick counter. No game-state rule exists here by design. |
| `relay.py` | asyncio TCP relay with a state machine HANDSHAKE, LOGIN, CONFIG, PLAY. Modes `passthrough`, `monitor`, `filter`. `--inject` sends scripted attacks into the live connection and, in filter mode, through the same rules. Fails open on parse errors. Needs `online-mode=false` and compression off. Writes `metrics.csv`, `events.jsonl` and `attack_log.jsonl` to `--out` (`"source":"proxy"`). |
| `attacks.py` | Packet builders for the attack kinds (container click, creative slot, block use, block action, custom payload, raw). A `"snoop"` container id means the id of the last menu the real client clicked in. Injected packets do not update that id. |
| `attacks.26.3.json`, `attacks.demo.json`, `attacks.a10.json` | Attack files: the full suite, the three-attack demo, and the payload-policy test. |
| `tests/test_baseline.py` | Unit and end-to-end tests: wire format, rules, state machine, a TCP run with a fake upstream, attack injection. |
| `tools/analyze.py` | Joins an attack log with mod or proxy events (same packet kind inside the attack's time window, plus or minus 1.5 s); false-positive and latency summaries. |

### Verification aids (`dev/stubs`)

Stub classes for the Minecraft API plus `EngineSim.java` (47 checks of the engine logic). This proves the logic, not the Minecraft bindings. The bindings were checked by building against 26.3 and running on a real server.

## 5. How this differs from existing work

| Work | What it does | Difference |
|---|---|---|
| Anti-Exploit (Fabric) | Checks hit and block-placement distance and angle, dead-player actions, book NBT size, some outgoing packet cleanup | Closest tool, and the only one listing 26.3, so we ran it at default settings. It printed rejections for far block breaks and nothing for the other attacks in our suite. Its documented checks do not cover containers, slots, creative packets or payload policy. |
| ExploitFixer (Spigot, Paper, Folia plugin), SS Anti-Cheat Stack, CheaterDeleter | In-server plugins and mods that block specific exploits (packet size and rate, invalid slots, NBT and book limits, movement and combat checks) | Ad-hoc collections, not run by us. No stated model of why a check needs the server, no ablation, no published detection, false-positive or overhead numbers that we found. |
| Firewall (Fabric) | Allow or reject lists by packet id and custom-payload channel | No game state; does nothing at its default configuration. |
| PacketFixer (Fabric) | Throttles and queues *outgoing* custom payloads and strips server-only NBT | Not an inbound validator. |
| Bethea et al. | Server-side verification of client behavior by symbolic execution | Different technique and games. |
| Joens et al. | External referee that validates game state | An external component, not inside the server process. |
| Hong et al. | A speed check in a different game | One check, no network baseline. |
| Network proxies and firewalls | Size, structure, rate | Cannot see the open menu, game mode or position: the `GAME_STATE` row above. |

All statements about the tools in this table other than Anti-Exploit come from their public pages (and, for CheaterDeleter, its source) as of Nov. 22, 2026, not from running them.

## 6. Limits

- **A11 (oversized payload)** is invisible to the mod: vanilla decodes the packet and disconnects the client before any mod hook runs. The proxy blocks it because it sees the frame first. The network layer has the better position for this attack class.
- **A10 (payload with no menu open)** uses the built-in `minecraft:brand` channel with a policy we supplied, not a real vulnerable mod. It tests the mechanism, not protection of a real mod.
- **Proxy requirements.** It needs `online-mode=false` and compression off, and it decodes more than a generic firewall.
- **Ticks versus wall clock.** Bucket refills differ slightly between the mod and the proxy. Thresholds are shared, timing is not.
- **Scope.** Not handled: movement, flight and combat checks, anti-xray, and specific dupe and crash fixes (books, signs, NBT). One client, one run per condition, attacks written by us.
- **Scaling.** Each rejected packet writes and flushes one line to a single event log under one lock shared by all players. We did not measure this under a multi-player flood.