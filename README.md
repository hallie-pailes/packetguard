# PacketGuard

A Fabric **server mod** that validates client packets against the **live game state** (open menu,
player position, game mode, tick timing) before vanilla or other mods act on them, plus a
**network-proxy baseline** (Python) used to measure what a proxy can and cannot catch.

Core idea: every rule is labelled by the information it needs: `PACKET` < `CONNECTION` < `GAME_STATE`. A proxy can implement only the first two levels, so capping the mod at a lower level (`visibilityCeiling`) turns the proxy comparison into an ablation.
 
This README explains how to **recreate our results**. Everything below was run on a private local test server, on Windows with PowerShell. Linux works with path changes.

* What each file does, how this differs from existing tools: **ARCHITECTURE.md**
* How it is tested against the proxy baseline: **TESTING.md**

## Requirements
 
- **JDK 25**, and **Python 3.9 or newer**
- Minecraft Java Edition **26.3** client (the account does not matter as the test server runs in offline mode)
- Versions we used: Fabric Loader 0.20.1, Fabric API 0.166.2+26.3, Fabric Loom 1.19-SNAPSHOT, Gradle with the wrapper. The Fabric server launcher was `fabric-server-mc.26.3-loader.0.20.1-launcher.1.1.2.jar`.
- For the third-party comparison: **Anti-Exploit 2.1.15+26.3** (Fabric, by TreeOfSelf) from https://modrinth.com/mod/antiexploit. It was the only tool we found that lists a 26.3 build.

## Layout
 
```
src/main/java/com/packetguard/   the mod (rules/, core/, mixin/, compat/, config/)
baseline/                        proxy relay, attack builders, attack files, 26.3 protocol profile
baseline/profiles/26.3.json      packet ids and field layouts for 26.3 (read from the game jar)
baseline/attacks.26.3.json       the full attack suite (A5 and A6 target 5000 blocks away)
baseline/attacks.demo.json       three-attack short demo
tools/analyze.py                 joins attack logs with event logs; detection, benign, latency
dev/stubs/                       stub Minecraft classes for the engine simulation
```
 
The rules, in order (cheapest first): `structural` (PACKET), `rate_limit` (CONNECTION), then game-state rules `container_context`, `slot_bounds`, `creative_mode`, `container_range` and `reach`. Custom payloads go through the payload policy and the same rate limiter.

# How to Run
## Step 0: Install everything (Requires Windows, PowerShell)
 
Open PowerShell and run these in order. `winget` ships with current Windows 10 and 11. Close and reopen PowerShell after installing so the new programs are on your PATH.
 
```powershell
# JDK 25, Python, Git
winget install EclipseAdoptium.Temurin.25.JDK
winget install Python.Python.3.12
winget install Git.Git
 
# check them (open a NEW PowerShell window first)
java -version      # should say 25
python --version   # 3.9 or newer
git --version
```
 
Get the project and the Gradle wrapper files (the wrapper is not in the repository). Set `$PROJECT` to the folder of this repository that contains `build.gradle`. **Change the path below to wherever you put it.** Every command in this README that says `cd $PROJECT` assumes you have defined it in that PowerShell window, so run the first line again in each new window.
 
```powershell
$PROJECT = "C:\path\to\packetguard"      # CHANGE THIS to your copy of the repository
git clone https://github.com/FabricMC/fabric-example-mod "$env:TEMP\fabric-example-mod"
Copy-Item "$env:TEMP\fabric-example-mod\gradlew", "$env:TEMP\fabric-example-mod\gradlew.bat" $PROJECT
Copy-Item "$env:TEMP\fabric-example-mod\gradle" $PROJECT -Recurse
```
 
Download the server launcher, Fabric API and Anti-Exploit for Minecraft 26.3 into a new server folder:
 
```powershell
New-Item -ItemType Directory C:\mcserver\mods -Force | Out-Null
cd C:\mcserver
 
# Fabric server launcher (Minecraft 26.3, loader 0.20.1, installer 1.1.2)
Invoke-WebRequest "https://meta.fabricmc.net/v2/versions/loader/26.3/0.20.1/1.1.2/server/jar" -OutFile fabric-server-mc.26.3-loader.0.20.1-launcher.1.1.2.jar
 
# Fabric API 0.166.2+26.3 from Modrinth
$v = Invoke-RestMethod 'https://api.modrinth.com/v2/project/fabric-api/version?game_versions=["26.3"]&loaders=["fabric"]'
$f = ($v | Where-Object { $_.version_number -eq "0.166.2+26.3" } | Select-Object -First 1).files[0]
Invoke-WebRequest $f.url -OutFile "mods\$($f.filename)"
 
# Anti-Exploit 2.1.15+26.3 (put it in C:\mcserver_AE\mods later, see Step 3; download it here for now)
$v = Invoke-RestMethod 'https://api.modrinth.com/v2/project/antiexploit/version?game_versions=["26.3"]&loaders=["fabric"]'
$f = ($v | Where-Object { $_.version_number -like "2.1.15*" } | Select-Object -First 1).files[0]
New-Item -ItemType Directory C:\mcserver_AE\mods -Force | Out-Null
Invoke-WebRequest $f.url -OutFile "C:\mcserver_AE\mods\$($f.filename)"
```
 
If a command prints an empty result, the version string differs: run `$v | Select-Object version_number` to list what Modrinth offers and adjust the filter. You can also download both jars by hand from https://modrinth.com/mod/fabric-api and https://modrinth.com/mod/antiexploit.
 
Only for the Java simulation in Step 1 (not needed for anything else), download its two jars:
 
```powershell
New-Item -ItemType Directory C:\libs -Force | Out-Null
Invoke-WebRequest "https://repo1.maven.org/maven2/com/google/code/gson/gson/2.13.1/gson-2.13.1.jar" -OutFile C:\libs\gson-2.13.1.jar
Invoke-WebRequest "https://repo1.maven.org/maven2/org/slf4j/slf4j-api/1.7.36/slf4j-api-1.7.36.jar" -OutFile C:\libs\slf4j-api-1.7.36.jar
```
 
Then use `$GSON = "C:\libs\gson-2.13.1.jar"` and `$SLF4J = "C:\libs\slf4j-api-1.7.36.jar"` in Step 1.
 
The Python scripts need no installs. Gradle downloads its own dependencies (Fabric Loom, the Minecraft jar and mappings) on the first `.\gradlew.bat build`, so the first build needs internet and takes several minutes.

## Step 1: Run the automated tests (no Minecraft needed)
 
```powershell
cd $PROJECT
python -m unittest baseline.tests.test_baseline -v
```
 
Expected: all tests pass (27 collected by `unittest`; `pytest` collects a couple more). These cover the wire format, the proxy rules, the connection state machine, a TCP end-to-end run and attack injection.
 
The Java rule-engine simulation (47 checks) needs a JDK plus `gson` and `slf4j-api` jars:
 
```powershell
$GSON = "C:\path\to\gson-2.13.1.jar"
$SLF4J = "C:\path\to\slf4j-api-1.7.36.jar"
$OUT = "$env:TEMP\pgout"; Remove-Item $OUT -Recurse -Force -ErrorAction SilentlyContinue; New-Item -ItemType Directory $OUT | Out-Null
$files = Get-ChildItem -Recurse -Filter *.java src\main\java, dev\stubs\src, dev\stubs\test | ForEach-Object FullName
javac -proc:none -d $OUT -cp "$GSON;$SLF4J" $files
java -cp "$OUT;$GSON;$SLF4J" EngineSim
```
 
Expected last line: `47 checks, 0 failures`. This tests the rule logic against stub classes only. It says nothing about the real Minecraft bindings.

## Step 2: Build the mod
 
"Building" turns the Java source into one file, `packetguard-0.1.0.jar`, that the Minecraft server can load. The tool that does this is **Gradle**. You do not install Gradle yourself: the project uses the **Gradle wrapper**, a small launcher (`gradlew.bat` on Windows) that downloads the exact Gradle version the project needs the first time you run it.
 
**2a. Make sure the wrapper files are in the project folder.** The wrapper is three things that should sit next to `build.gradle`:
 
```
gradlew.bat            (the launcher you will run)
gradlew                (the same launcher for Linux and macOS)
gradle\wrapper\       (a folder holding gradle-wrapper.jar and gradle-wrapper.properties)
```
 
If you ran Step 0, these are already copied in. Check with:
 
```powershell
cd $PROJECT
Get-ChildItem build.gradle, gradlew.bat, gradle\wrapper
```
 
All three should be listed. If `gradlew.bat` or the `gradle\wrapper` folder is missing, repeat the `Copy-Item` lines from Step 0. (Alternative: if you already have Gradle installed, `gradle wrapper` run in the project folder creates the same files.)
 
**2b. Check Java.** Gradle uses the Java it finds on your PATH, and this project needs **Java 25**:
 
```powershell
java -version
.\gradlew.bat --version
```
 
Both should report Java 25. If they report an older Java, open a new PowerShell window after installing the JDK (Step 0), or set `JAVA_HOME` to the JDK 25 folder.
 
**2c. Build.**
 
```powershell
cd $PROJECT
.\gradlew.bat build
```
 
- The **first build takes several minutes and needs internet.** Gradle downloads itself, then Fabric Loom (the Minecraft modding plugin), the Minecraft 26.3 game files, and the mappings. Later builds take seconds.
- Success ends with `BUILD SUCCESSFUL`.
- The versions it uses are in `gradle.properties` (Minecraft 26.3, Fabric Loader 0.20.1, Loom 1.19-SNAPSHOT, Fabric API 0.166.2+26.3). Do not change them unless the build tells you a version no longer exists. If you build much later than December 2026, compare them with https://fabricmc.net/develop.
 
**2d. Find the jar.** It is written to:
 
```
$PROJECT\build\libs\packetguard-0.1.0.jar
```
 
`build\libs` may also contain a file ending in `-sources.jar`. Do **not** use that one. Use `packetguard-0.1.0.jar`. Copy it into the mods folder of the PacketGuard server (Step 3):
 
```powershell
Copy-Item "$PROJECT\build\libs\packetguard-0.1.0.jar" C:\mcserver\mods\
```
## Step 3: Make three test server folders
 
The folder names below (`C:\mcserver`, `C:\mcserver_AE`, and `C:\compare_results` for outputs) are our choice. Any folders work if you change the paths consistently. Create the results folder once: `New-Item -ItemType Directory C:\compare_results -Force`.
 
You need two servers that differ only in their mods, all with the **same world**:
 
| Folder | Mods | Purpose |
|---|---|---|
| `C:\mcserver` | Fabric API + `packetguard-0.1.0.jar` | PacketGuard (PG) |
| `C:\mcserver_AE` | Fabric API + Anti-Exploit 2.1.15 | Anti-Exploit (AE) |
 
1. Make `C:\mcserver` first: download the Fabric server launcher for 26.3, run it once (`java -jar fabric-server-mc.26.3-loader.0.20.1-launcher.1.1.2.jar nogui`), accept the EULA in `eula.txt`, put the jars in `mods\`, start it again, then `stop`.
2. Copy it twice **before any testing**: `Copy-Item C:\mcserver C:\mcserver_AE -Recurse`. In the copy delete `mods\packetguard*.jar` and `config\packetguard`. In `C:\mcserver_AE\mods` add the Anti-Exploit jar.
3. Verify what is loaded: `Get-ChildItem C:\mcserver\mods, C:\mcserver_AE\mods`. There must be no PacketGuard jar in the AE, or the comparison is contaminated.
 
### Server settings (both folders, `server.properties`)
 
```
online-mode=false
network-compression-threshold=-1
white-list=false
server-port=25565
```
 
**Security warning.** `online-mode=false` means the server does not check who joins: anyone who can reach the port can join under any name. Use it only on a private local test server, and set `online-mode=true` and your whitelist back when you are done. The proxy cannot read packets with encryption or compression, which is why these settings are needed for the relay runs.
 
### PacketGuard config
 
The first start writes `C:\mcserver\config\packetguard\config.json`. The settings we use, by experiment:
 
| Setting | Values |
|---|---|
| `mode` | `"MONITOR"` (log only, the default) or `"ENFORCE"` (block) |
| `visibilityCeiling` | `"GAME_STATE"` (default, full), `"CONNECTION"`, `"PACKET"` (ablation) |
| `shadowEvaluation` | `true` to log what the full rule set would reject while a lower ceiling is active |
| `disabledRules` | `[]` for all runs reported here |
| `kickOnStrikeLimit` | `false` for attack runs, so every packet of a flood is evaluated |
| `payloadPolicies` | for A10 only (see Step 7) |
 
The config reloads about one second after you save it. Defaults we did not change: structural slots -999 to 4096, `maxFrameBytes` 32768 (proxy only), `reachTolerance` 1.5, `maxContainerDistance` 8, strike limit 20 in 1200 ticks.

## Step 4: How the attacks are delivered
 
The server listens on **25565**. The relay listens on **25566** and forwards to it. You join the relay at `127.0.0.1:25566` with a normal client, in **survival**, and the relay injects the attack packets after you reach the world.
 
Start the server in one terminal (mcserver_AE for Anti-Exploit test), then the relay in another (run the relay from the project folder). The relay needs `--config` even in passthrough mode: it reads the mod's thresholds from it.
 
```powershell
cd $PROJECT
python -m baseline.relay --mode passthrough `
  --profile baseline\profiles\26.3.json `
  --config C:\mcserver\config\packetguard\config.json `
  --upstream-port 25565 --listen-port 25566 `
  --inject baseline\attacks.26.3.json `
  --out C:\compare_results\RUN_NAME --verbose #Change RUN_NAME to a descriptive name for this run. EX: PG_run1 or AE_run1
```
 
Relay modes: `passthrough` (forward only), `monitor` (log and forward), `filter` (drop what the proxy rules reject). Each run writes `attack_log.jsonl` (what was sent), plus `events.jsonl` and `metrics.csv` in filter or monitor mode, into `--out`.
 
**Timing rules for every attack run:**
 
1. Join `127.0.0.1:25566` in **survival** and **stand still**.
2. **Within the first 30 seconds**, open a chest and click one item once. Attacks A2 and A8 reuse that container id. If you skip it, the attack logs can be empty or wrong.
3. Wait about 90 seconds. All attacks run, and the last attack (A11) disconnects you with "found 39999 bytes extra" on `custom_payload`. That is expected.
4. Type `stop` in the server console **before** touching logs, then Ctrl-C the relay.
 
**Never move or delete `events.jsonl` while the server is running.** The server holds the file open and logging then silently breaks. Stop the server first. Before a PacketGuard run, rename the old files with the server stopped.

## Step 5: The proxy vs. mod evaluation (original run)
 
**Which attack file.** The proxy-vs-mod ablation in this step used `attacks.26.3.json` (A5 and A6 aimed at a block 5000 blocks away). The later comparison with Anti-Exploit (Step 6) used `attacks.26.3.compare.json`, and we also ran that file against the proxy and PacketGuard so all three share one table. Do not mix the two files within one table.
 
This is the ablation. Use `attacks.26.3.json` and the relay with `C:\mcserver\config\packetguard\config.json` (line of code from Step 4) for each of these, changing the RUN_NAME for each test (EX: A_run1):
 
| ID | Server config | Relay mode | What it measures |
|---|---|---|---|
| A | `MONITOR`, `shadowEvaluation: true` | `passthrough` | what the mod would reject, and at which level |
| B | `MONITOR` (mod only logs) | `filter` | the proxy baseline |
| C | `ENFORCE`, ceiling `GAME_STATE` | `passthrough` | the full mod |
| C-P | `ENFORCE`, `"visibilityCeiling": "PACKET"` | `passthrough` | mod capped at packet-level information |
| C-C | `ENFORCE`, `"visibilityCeiling": "CONNECTION"` | `passthrough` | mod capped at connection-level information |
 
Analyze each run, changing the RUN_NAME to correspond to that run (after copying the server's `events.jsonl` into the run folder if you want the mod's events):
 
```powershell
python tools\analyze.py attacks --attack-log C:\compare_results\C_run1\attack_log.jsonl `
  --mod-events C:\compare_results\RUN_NAME1\events.jsonl #Change RUN_NAME1 to the run you want to analyze, EX: A_run1 or C_run1
```
 
`analyze.py` counts an attack as detected when an event of the same packet kind falls inside the attack's time window (plus or minus 1.5 s), so the events and the attack log must come from the same run.
 
Expected pattern: the proxy and the mod at ceiling `CONNECTION` block the same attacks (A3, A4, A8 and A9, plus A11 for the proxy); the full mod also blocks A1, A2, A5 and A6; the mod at ceiling `PACKET` blocks only A3 and A4. A7 is dropped by vanilla while decoding, and A11 never reaches the mod.

## Step 6: The comparison with Anti-Exploit and the vanilla control
 
This is the later run, with A5 and A6 moved to a visible target about 27 blocks away (outside reach, inside loaded chunks).
 
**6a. Make the comparison attack file, `attacks.26.3.compare.json`.** It is a copy of `attacks.26.3.json` in which only the positions of A5 and A6 change. Pick your standing spot (press F3 for coordinates; ours was about 60, 79, 283), pick one lever and one stone position about 27 blocks away in a straight line, and write them into a copy of the suite:
 
```powershell
python -c "import json; d=json.load(open('baseline/attacks.26.3.json')); P={'A5_far_block_use':[33,79,281],'A6_far_block_break':[33,79,283]}; [a['fields'].update(pos=P[a['name']]) for a in d['attacks'] if a['name'] in P]; json.dump(d,open('baseline/attacks.26.3.compare.json','w'),indent=1)" # Change the coordinates to match yours
```
 
Replace the two position lists with your own coordinates. Our run used the lever at 33, 79, 281 and the stone at 33, 79, 283.
 
**6b. Before every run**, in the server console (creative to place blocks, then survival to play):
 
```
gamemode creative YOURGAMENAME
setblock 33 79 281 minecraft:lever
setblock 33 79 283 minecraft:stone
gamemode survival YOURGAMENAME
```
 
The lever must be **off**. Put a stack of items in the **first hotbar slot** for the A7 check.
 
**6c. Run the same comparison file against each condition.** Run `attacks.26.3.compare.json` against PacketGuard, the proxy, and Anti-Exploit. For PacketGuard and the proxy this is a second run of those defenses, separate from the Step 5 runs that used `attacks.26.3.json`.
 
| Condition | Folder | Relay mode | Notes |
|---|---|---|---|
| PG | `C:\mcserver` | `passthrough` | `ENFORCE`, ceiling `GAME_STATE` |
| Proxy | `C:\mcserver` | `filter` | mod in `MONITOR` |
| AE | `C:\mcserver_AE` | `passthrough` | `config\PandaAntiExploit.json`: first run with `"doLogging": false`, later runs with `true` |
 
Use `--inject baseline\attacks.26.3.compare.json` in all of them. Anti-Exploit writes no event file, so judge it from the server's `logs\latest.log`: search it for `PandaAntiExploit` lines (we saw `Failed block break action, player cannot see block`). Copy `latest.log` into the run folder after stopping the server.
 
**6d. Record the effects after each run (before stopping the server):**
 
| Check | What it tells you |
|---|---|
| Is the stone block still there? | A6 effect |
| Did the lever flip? | A5 effect |
| Is the stack in the first hotbar slot still there? | A7: the attack sends an empty item into slot 36 (the first hotbar slot), so a vanished stack would mean the server accepted it |
| Did you get disconnected? | A11 always disconnects you via the decoder |
 
For AE the relay always forwards, so `reachedServer` is always yes and says nothing about blocking. Use the console lines, kicks and the world checks. Report an attack as "no observable effect" if nothing shows the server rejected it. Do not call it "blocked" unless a log line or a kick shows the rejection.
 
Our observed result: in AE the stone and lever were unchanged and the hotbar stack was unchanged. PacketGuard rejected all five packets of each; the proxy let A5 and A6 through; Anti-Exploit logged five A6 rejections and nothing for A5.

## Step 7: False positives, latency and the payload test
 
**False positives (15 minutes).** Run the relay in `monitor` mode with the mod in `MONITOR`, join, and play normally for about 15 minutes: chests, crafting, furnace, anvil, shift-click, drag-distributing, fast clicking, block breaking and placing at the edge of reach, and about one minute in creative. Then:
 
```powershell
python tools\analyze.py benign --metrics C:\mcserver\config\packetguard\metrics.csv --label mod-normal-play
python tools\analyze.py benign --metrics C:\compare_results\RUN_NAME\metrics.csv --label proxy-normal-play # Change the RUN_NAME to the run that has your results
```
 
Our run gave 0 of 896 (mod) and 0 of 905 (proxy) rejected. With zero rejections the 95% upper bound on the rate is about 0.33% (rule of three).

**Latency.**
 
```powershell
python tools\analyze.py latency --metrics C:\mcserver\config\packetguard\metrics.csv --label mod
python tools\analyze.py latency --metrics C:\compare_results\RUN_NAME\metrics.csv --label proxy # Change the RUN_NAME to the run that has your results
```
 
The mod's histogram uses power-of-two bins, so its percentiles are bin upper edges. The relay's time includes Python decoding, so the two numbers measure different spans and are not a head-to-head comparison.
 
**A10 (payload with no menu open).** Run this for PacketGuard only. It needs a payload policy on a channel, using the built-in `minecraft:brand` as a stand-in (the server disconnects on channels it cannot decode before any mod sees them). Use `baseline\attacks.a10.json`, a `payloadPolicies` entry for `minecraft:brand` with `"requireOpenMenu": true`, `MONITOR` mode, and the relay in `passthrough`. We saw 5 of 5 flagged at the `GAME_STATE` level. This tests the two-phase payload validation mechanism, not a real vulnerable mod.

## Reading the output files
 
| File | Content |
|---|---|
| `attack_log.jsonl` | one line per attack: name, kind, start and end time, `sent`, `reachedServer` (always the sent count in passthrough) |
| `events.jsonl` | one line per rejection: kind, rule, `minVisibility`, `blocked`, time |
| `metrics.csv` | per-rule counters and the latency histogram, flushed every `metricsFlushIntervalTicks` (default 6000) and at shutdown |
 
A run's `attack_log.jsonl` has no line for A11: the relay writes an attack's line when it finishes, and the client disconnect happens during A11.

## Safe defaults
MONITOR mode (log only, never blocks) until you set `"mode": "ENFORCE"` in
`config/packetguard/config.json`. Hot-reloaded; an invalid file keeps the previous config.