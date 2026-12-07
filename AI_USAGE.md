# AI Usage

## Tool/model and date

- **Tool:** Claude (Anthropic)
- **Model:** (Claude Sonnet 5.5)
- **Dates:** November 2026 through December 6, 2026.

## Purpose

Our project: PacketGuard, a server-side Fabric mod for Minecraft 26.3 that validates client packets against live game state, evaluated against a protocol-aware proxy baseline and one third-party mod (Anti-Exploit). AI was used for:

- Writing and debugging the mod (Java, Mixin), the Python proxy relay, the attack builders and the analysis scripts.
- Designing the evaluation: the attack suite, the visibility ceiling, the comparison protocol and the controls.
- Testing instructions and a code walkthrough.

## AI Conversation Log files

The AI conversation log files are in the `ai_conversation_log.md` file. They contain the full transcript of our interactions with the AI, including questions, answers, and code snippets.

## What I used

- Initial versions of the mod source, the proxy relay (`baseline/relay.py`), the attack builders (`baseline/attacks.py`), the wire-format code, the analysis tool (`tools/analyze.py`), the unit and simulation tests, and the attack JSON files.
- The code walkthrough and testing instructions.

## What I changed

- We ran every experiment ourselves on our own machine: starting the servers, joining through the relay, placing the lever and stone block at our chosen coordinates, opening chests, and checking the world and hotbar afterward.
- We chose the final comparison framing (PacketGuard vs. Anti-Exploit vs. the proxy baseline) and decided to leave out the optional C1/C2 attacks that were suggested because of time.
- We adjusted the code to fit our own testing environment, and to fix bugs that the AI suggested or that we found ourselves.

## How I tested it

- **Unit and simulation tests:** a 47-check simulation of the rule engine against stub classes, and 29 Python tests for the proxy and attack builders, which ran and passed at the time of writing.
- **Real-server run on Minecraft 26.3:** the attack suite injected into a live connection, with the mod in MONITOR and ENFORCE modes, the proxy in filter mode, and runs with the visibility ceiling at PACKET and CONNECTION.
- **False positives:** about 15 minutes of normal play through the relay (0 of 896 packets rejected by the mod, 0 of 905 by the proxy).
- **Per-packet latency:** from the mod's histogram and the relay's timing (the two measure different spans).
- **Third-party tool:** Anti-Exploit 2.1.15 run alone at default checks, judged from its console log.

## One error, limitation, or rejected suggestion

**Error: a wrong assumption in an attack file.** The first comparison attack file assumed the player stands at world spawn (0, 64, 0). Our player actually spawns near (60, 79, 283), so the "22 blocks away" targets would have been in the wrong place. We caught it and rebuilt the file with the coordinates of our own lever and stone block.

**Other limitations** the proxy beats the mod on the oversized payload (A11), because vanilla decodes that packet and disconnects before the mod runs and the payload-policy test (A10) uses a stand-in channel, not a real vulnerable mod.
