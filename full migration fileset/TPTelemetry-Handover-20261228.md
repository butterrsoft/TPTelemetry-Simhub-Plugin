# TP Telemetry: handover, 28 December 2026 (start here)

The working handover: how to work, the files, the pipeline, where each game stands, lessons, and what is open. One thread
works on one game at a time (Alexis, 16 November 2026: `claude/TPTelemetry-Working-in-sections.md` says why and how).
History is not here: `claude/TPTelemetry-History-20261104-20261116.md` has what changed day by day from 4 to 16 November,
`claude/TPTelemetry-History-20261117.md` the 17 November Flycast work, `claude/TPTelemetry-History-20261118.md` the
18 November Supermodel work (Scud Race, Daytona USA 2 Power Edition) and SWDC from its exe (plugin 0.19.0),
`claude/TPTelemetry-History-20261119.md` SWDC checked in her race, Initial D 3 moved to Flycast v2.7-1, plugin 0.20.0's common dashboard values and lamps and 0.21.0's wheel decoders, `claude/TPTelemetry-History-20261123.md` plugin 0.22.0 (common rows ticked, effects through the countdown, no rev limiter in top gear, road texture, drift) and, in the evening, WMMT5DX+ from its exe and 6RR/6RR+ from MasterRaver's trainer (`claude/WMMT5DXP-exe-20261123.md`), `claude/TPTelemetry-History-20261124.md` WMMT5DX+ checked in her race and 6RR's race DLL and race, then her answers and second runs (per-car rev limits, the start, car contacts) and plugin 0.23.0's start fade (`claude/WMMT5DXP-capture-20261124.md`, `claude/WMMT6RR-capture-20261124.md`), and in the evening Initial D The Arcade v2.31 from its exe (`claude/IDTA-exe-20261124.md`; Unreal Engine 4.24, the method in `claude/UE4-ArcadeExe-Breakdown-Notes-20261124.md`), `claude/TPTelemetry-History-20261126.md` IDTA's race from `IndRun.dll` (`claude/IDTA-dll-20261126.md`), her first IDTA races, Irohazaka and car contacts (`claude/IDTA-capture-20261126.md`), `claude/TPTelemetry-History-20261127.md` IDTA's wrong way, time up, pause and Akagi (`claude/IDTA-capture-20261127.md`) and, in the afternoon, Season 5 v3.10 mapped from v2.31 (`claude/IDTAS5-exe-20261127.md`) and five MAME games in her GroovyMAME 0.251 (Chase H.Q. dropped that evening) (`claude/MAME-groovymame0251-20261127.md`), `claude/TPTelemetry-History-20261128.md` her first MAME recordings, `claude/TPTelemetry-History-20261130.md` plugin 0.24.0 (rev limiter strength), F1-3 and OutRunners-3, and in the afternoon ID6's time left, laps, checkpoints and position from its exe (`claude/ID6-exe-20261130.md`) and checked in her captures with her strips question (`claude/ID6-capture-20261130.md`), and in the evening ID6's new rows mapped to Initial D Zero v2.30 from its exe (`claude/ID0V230-exe-20261130.md`), `claude/TPTelemetry-History-20261201.md` her Initial D Zero captures and ID6's strengths for it (`claude/ID0V230-capture-20261201.md`) and, at 11:40, Scud Race's and Daytona 2 PE's verges and off-road from the emulator, checked at 14:10 in her four captures, and at 15:50 her answers (pit lane at 0.2, Daytona's kerbs), settled at 17:05 (`claude/SMSCUD-SMDAYTO2PE-verges-20261201.md`), `claude/TPTelemetry-History-20261206.md` plugin 0.25.0 (every seat effect copied to each pedal; SimHub's channel map as it really shows), `claude/TPTelemetry-History-20261207.md` the seat motors given every effect too, why the drift felt like pops, plugin 0.26.0's smoother drift and 0.27.0 (effects grouped by output, pedal copies at half, no grip loss while drifting), `claude/TPTelemetry-History-20261210.md` plugin 0.27.1 (builds with the .NET 10 SDK) and the Cheat Engine tables taken out of the pack, `claude/TPTelemetry-History-20261219.md` her own notes left out of what is served, and the Model 2 starts (STCC from her RAM log, first guesses for Daytona and Sega Rally), `claude/TPTelemetry-History-20261228.md` Initial D 3 Reimagined 1.00, `claude/TPTelemetry-History-20261227.md` her answers, a whole race and the drift cap, `claude/TPTelemetry-History-20261226.md` Initial D Arcade Stage 3 Reimagined (`PCID3R`, `claude/PCID3R-source-20261226.md`, `claude/PCID3R-capture-20261226.md`) and plugin 0.28.0's code patterns, `claude/TPTelemetry-Effects-changes-20261123.md` every effect setting changed that day with its old value and how to undo it, and the 4 November reference (`claude/TPTelemetry-Reference-20261104.md`, the old handover) the architecture, formula language, design rules,
licensing notes and older history (its version numbers, test counts and file lists are out of date). Open those, and the
other games' notes, only when the work needs them: whatever is read stays in the conversation and costs on every turn.

**Working with Alexis:** Australian English, no em dashes, first person, business-like but approachable, concise.
**Per-game tuning stays per-game** (Alexis, 11 November): when she asks to change a common value's curve for one game,
change only that game's clause in `commonrows.py` and check the pack diff shows no other profile changed.
**Times on screen:** she calls the time left RT and the race clock TT (total time); give both with the recording time.
**Give TT as minutes:seconds.hundredths** (1:02.35, not 62.35 s) (Alexis, 16 November 2026).
**Every bit of telemetry is valuable** (Alexis, 10 November): especially in arcade games, which are less realistic and
more showy, so record and map anything the game shows or does (warnings, boosts, spins, wheelspin, checkpoints, corner
markers), not only the physics.
**Effects only while racing; lamps always** (Alexis, 11 November): effects run from the start to the finish line, so each
game's `car_in_race` must end at the line (many games drive the car after it); lamps light in the attract mode and menus
as on a cabinet, so never tie a lamp row to racing. **The start includes the countdown** (Alexis, 23 November: "all games
need telemetry during the countdown to the start, if revs are on you should feel it"): `START` in `commonrows.py`. **Rolling starts keep their effects** (Alexis, 19 December
2026), even where the game drives the car: Car_in_race from the rolling start, as from a grid's countdown.
**Common rows are ticked** in every profile (23 November): `add()` and `lamp()` in `commonrows.py` write Enabled true.
**Effects fade in at the start** (Alexis, 24 November, plugin 0.23.0): over 0.5 s as Car_in_race comes on, every game, in
`CommonValues` (`StartFadeSeconds`, `FadedOutputs`); a start should still be where the game's countdown moves, not a still screen.
**Rev limiter, top gear** (Alexis, 23 November): never in top gear; where unknown, take 5 as top until 6th is seen in the
race, for every game; the four-speed games (M2 Daytona and Sega Rally, Scud Race, Daytona 2 PE) give `car_top_gear` 4.
The pack README's Common values section lists which games' finish is set and which still need a recording through the
finish, and each game's countdown.
**Keep the current date on the handover** (Alexis, 30 November): rename it to the day it is updated.
**Update the claude.ai project when serving** (Alexis, 1 December): write the handover, the day's history and every new or
changed note to the project (`claude/...`) each time the archives are served.
**Questions by lap and lap time** (Alexis, 1 December): "Lap 1, 1:06.98" (lap, then minutes:seconds.hundredths of the lap
clock); TT only where a game has no lap clock. **For PCID3R** (26 December): the course, the car and TT as minutes:seconds.thousandths (0:04.133); she films the races.
**No effect twice, no source removed** (Alexis, 30 November): effects come from the game first, then the FFB plugin, then the
wheel capture, and a value isn't played twice; but no possible source is ever removed, only held back, so there is a fallback
if an emulator build moves things (plugin 0.24.0: a profile row reading blank falls back to the wheel force).
"Just advise" means change nothing. Serve every deliverable each time, in sensibly named archives, each file once
(no loose copies of anything inside a zip; READMEs only inside the zips), always the complete archives (see Files). If something in a request is unclear, or a
file she says she'll attach isn't there, stop and ask before doing the rest; and a question to her should say what to do,
not only ask. When asking about a recording, number the events yourself and give the recording time and the race time
(RT) she can see on screen; don't refer to her marks by number.
**Her own notes stay out of what is served** (Alexis, 19 December 2026: "specifically for my own use, and are clutter to other
people"): her launcher scripts and AutoHotkey (`claude/ManualGate-AHK-20261208.md`), her wheel's FFB
(`claude/G25-FFB-ID0V230-*.md`), `claude/BG4JP-SpecialK-FFB-20261216.md`, and her lamp boards (the Pin6Led and ArduinoLamps
sketches, archives and their history: `claude/TPTelemetry-History-20261205.md`, `-20261208.md`, `-20261209.md`, and parts of
`-20261207.md` and `-20261210.md`). Leave them, and anything like them, out of the archives, this handover and the history
written from now on; the ProjectFiles archive carries the trimmed copies of 7 and 10 December.

## Files (28 December 2026)

Four archives plus this handover, always served complete and together (the handover also inside the ProjectFiles archive):

* `TPTelemetry.zip`: plugin source **0.28.1** (helper **0.19.1**; 26 December, 0.28.1: only `.exe` is dropped from a process name, for `InitialDUnity.bin`; 0.28.0: a row's Base offset can be a pattern in the game's code, `Core/CodePattern.cs`, for PCID3R; plugin and helper replaced together; 10 December, 0.27.1: builds with the .NET 10 SDK (`Enumerable.Reverse` in
  `PidDecoder`); 7 December, 0.27.0: the effects listed by group (seat, each pedal's own
  then its copies, fans), pedal copies at half strength (`CopyGainShare`), no grip loss while drifting (`DriftGripShare` 0); 0.26.0: Car_drift swells in (0.3 s) and out (0.6 s) on a
  rounded curve, holds through hits (no lower than before the hit for 0.6 s; Car_grip_loss too), grip loss a quarter while drifting;
  6 and 7 December, 0.25.0: each ticked pedal gets a Mono copy of every seat effect it
  doesn't already play, the seat motors get the bass seat's Engine, Road, Braking and acceleration, Cornering and Boost (every
  category has every effect), `Car_wall` and `Car_corner` for them, SimHub_Effects.md's channel map section rewritten; 30 November: `car_rev_limit_level`, how strongly the rev limiter stutter plays, F1 Super Lap's grid at half; the 64-bit helper moves to a newer copy of the game, and `<main>` is the module named like the process (the blank MAME recordings); `car_off_road_side` -> Car_off_road_left/right, TP - Off-road Left/Right; no wheel-force road bumps for a game with its own `car_vibration`; 24 November: the effects fade in over 0.5 s as a race starts; 23 November: no rev limiter in top gear (`car_top_gear`),
  Road (speed) with half its white noise, Car_drift fading in and out, TP - Drift 36 Hz rear only, grip loss halved while
  drifting, the main-volume check in SimHub_Effects.md; 19 November, 15:00 (0.21.0): USB capture decoders for Thrustmaster,
  Fanatec, Logitech HID++ and USB PID wheels (Moza and others), `TPTelemetryFfbTest.exe` and Record Test Pattern;
  14:10 (0.20.0): common dashboard values and common lamps, `Common_Properties.md`, `Common_Dashboard.md`, `Common_Lamps.md` help files; 18 November, evening: `[rel]*size` offsets index an array of records by a number the game keeps beside its pointer, for SWDC; 17 November: `@` offsets follow a game's 32-bit pointers inside an emulator's memory, for Flycast), the tests with every game's
  recording fixtures (28 December: a Legend battle on PCID3R's 1.00 DLL; 26 December: her four PCID3R recordings, five runs of Initial D 3 Reimagined's own DLL, `PcId3rTests.cs`; 19 December: her STCC RAM log of 6 November and her eight Model 2 recordings of that afternoon, `M2StartTests.cs`; 1 December, 14:10: her four Supermodel captures, SMSCUD-21/-22 and SMDAYTO2PE-21/-22, in `SmVergeTests`; 11:40: five Supermodel emulator runs on verges, `SmVergeTests.cs`; 1 December: her six Initial D Zero captures, `Id0Tests.Dec1`; 30 November, 20:45: `Id0Tests` runs Initial D Zero's new race and surface rows in its made-up race; 27 November, afternoon: five MAME runs of her GroovyMAME under wine, `MameTests.cs`; 26 and 27 November: eight IDTA recordings (races on Akina Lake and Akagi, Irohazaka time trials, the wrong way, time up, a pause), `IdtaReplayTests.cs`; 27 November, afternoon: `IdtaS5Tests.cs`, the Season 5 port against them; 24 November: her four WMMT5DX+ and 6RR recordings, `WmmtNov24ReplayTests.cs`; since 18 November Scud Race and Daytona 2 PE logs from the emulator, four Scud and three Daytona 2 PE recordings of hers; 19 November her SWDC-11 race), README and help files
  (`Formula_Reference.md` is the formula language).
* `TPTelemetry-GameProfiles.zip`: the pack, **109 profiles** in emulator folders (no Cheat Engine tables since 10 December, her wish;
  don't put `.CT` files back), README (hand-edited), Game_Setup.md and
  Game_Formulas.md (generated over every profile).
* `TPTelemetry-Tools.zip`: every script: the pack generators, `pcid3r_rows.py` and `pcid3r/` (26 December: address finder for a new `Idas3Unity.dll`, a host that races it without Unity, scripts, fixture maker), `mame/` (27 November: Windows MAME under wine, Lua logger, route walker, fixture maker, big-exe helpers), `idta/` (26 November: `capfixture.py`), `wmmt/` (23 November, evening: `mrtable.py`, MasterRaver's WMMT trainer's address tables; 24 November: `capfixture.py`, recording to replay fixture), `i960.py`, `tptram.lua`, `m2ramscan.py`, `exe/` (Windows exe
  helpers), `elf/` (`elfsyms.py`, for Linux game programs), `sh4/` (Flycast save states and SH-4 code, 17 November) and
  `supermodel/` (18 November: a logger patch for Supermodel's source, headless run and key scripts, a RAM log reader, value
  finders, an autopilot, a fixture writer, PowerPC ROM tools; 1 December: the autopilot's sideways `offset.txt`, `menu_scud.sh`,
  `shots.sh`, `surfaces.py`, `ramdis.py`, `fixture.py` `DRIVE=1`) and `tram_trace.py` (19 December: a `tptram.lua` RAM log's chosen words as they change) and `ue4/` (18 November, evening: Unreal Engine 4 exes:
  reflected class properties, native function tables, RIP-relative xrefs; 24 November, evening: `ue424.py` for UE 4.22 to 4.24) and `swdc/` (19 November: `capfixture.py`) and `id0/` (30 November: `capfixture.py`, first run 1 December). Its README lists each script and its last change.
* `TPTelemetry-ProjectFiles.zip`: every note in the project (`claude/*.md`) except her own notes (above), with the 7 and 10
  December histories trimmed of them. **This handover goes in it too**, as well as served on its own whenever it changes
  (Alexis, 19 December 2026).
* `TPTelemetry-Handover-20261228.md`: this file.

**Archive sizes:** write them with plain `zip -r` (keeps the per-file timestamp and owner fields her copies carry); the 18 November
delivery used `zip -X` and came out a few KB smaller with files added, which looked like a loss (19 November). Compare file lists and
contents, not zip sizes.
**Why complete:** the generator rebuilds every generated profile and both generated docs on each run, and the tests read
the whole pack, so a pack with one game in it would come back with other games missing or rebuilt from scratch. The
archives cost nothing until a file is opened; read only what the game in hand needs.

The claude.ai project holds the same notes (`claude/`) and older copies of the scripts (`claude/tools/`, which lag: take
scripts from the Tools archive). Alexis keeps her recordings, Cheat Engine tables, the sample `.siprofile` files,
`TP-Telemetry-game-values.csv`, and the game programs she has attached (MD5s in each game's exe note: WMMT3DX+ `main`,
OutRun 2 `jennifer`, `GRID.exe`, Sega Rally 3 `Rally.exe`, and the GTI Club, ID6 (`InitialD6_GLW_RE_SBUU_dump.exe` v1.2, MD5 dcdad011..., again 30 November), BG4, Mario Kart exes; Initial D Zero's `InitialD0_DX11_Nu.exe` v2.30 (16 November MD5 2e506fe5...; 30 November MD5 0f2ca3c0..., the same build stamp and code); `flycast.exe` v2.5-219-g27a913fc0
and (19 November) v2.7-1-g44e4c7b50, MD5 d8db8f69..., and `initdv3e.zip`, BIOS and keys only;
`supermodel.exe` 0.4-dev git 0b82a98, MD5 440c8330..., `scud.zip`, Supermodel's `scudau`; `dayto2pe.zip`, `daytona2.zip` and her `dayto2pe.nv`; again 1 December: `supermodel.exe`, `scud.zip`, `dayto2pe.zip` (loads without `daytona2.zip`), `scudau.nv` MD5 c2d70eb5..., `dayto2pe.nv` MD5 263b4d0e...;
SWDC's `Todoroki-Win64-Shipping.exe` v2.30, MD5 94ed0ba0...; WMMT5DX+ `wmn5r.exe`, MD5 3478d291...; MasterRaver's WMMT trainer 0.9.5 BETA,
MD5 327d5585...; WMMT6RR `wmn6r.exe`, MD5 8cb22855...; 6RR's race DLL `Wg6Enma_Release_IDL0.dll`, MD5 cb7b740c...; IDTA v2.31's `GameProject-Win64-Shipping.exe`, MD5 ad12161c..., and its `IndRun.dll`, MD5 e4022619...; IDTA Season 5 v3.10's exe, MD5 20b990e2..., and `IndRun.dll`, MD5 6176c0de..., 27 November; `mame.exe`, GroovyMAME 0.251 (named as 0.194), MD5 3c13ea10..., with `outrun.zip`, `chasehq.zip`, `orunners.zip`, `vr.zip`, `f1lap.zip`, `m1comm.zip`, 27 November;
Initial D 3 Reimagined's `Idas3Unity.dll` .72, English ROM, MD5 4274f1be... (1.00's, MD5 4b461cbe..., is in the game's repository), and its launcher, MD5 428587ca..., 26 December).

**Pack generator:** `python3 -I tools/memgames.py <pack copy>` (needs `../ffbsrc/repo` and `../refsrc/ob`: clones of
Boomslangnz/FFBArcadePlugin and Boomslangnz/OutputBlaster beside the tools folder). The pipeline is memgames, moregames,
oblamps, `moregames.fix_m2_lamps`, `moregames.fix_mk118_lamps`, `moregames.fix_mkusa_lamps`, commonrows, tidytable,
gameformulas, gamesetup. A second run changes nothing; run it on the unchanged scripts first and check the pack comes out
identical. The pack README is hand-edited; everything else is generated (hand edits go in the scripts, never the JSON).
A single-use memory read gets merged into the row that uses it (tidytable): to keep a raw read as its own row, don't give
it exactly one user. After a change, diff the pack: only the game in hand (and the generated docs) should differ.
**Tests:** in `tests/CoreTests`, `dotnet restore --source <empty folder>` then `TPT_PROFILE_DIRS=<pack> dotnet run
--no-restore`: **3720 pass with the pack, 1635 without** (28 December: PCID3R on update 1.00, Story and Four Passes; 27 December: GRID's start, gravel, a whole PCID3R race, FLYINITD3's walls; 26 December, 21:06: her PCID3R recordings; evening: FLYINITD3's sides with the road turned and mirrored, process names; `PcId3rTests`, code patterns and PCID3R on runs of its DLL; 19 December: `M2StartTests`, the Model 2 starts on her recordings and Mario Kart's attract demo; 10 December: the same on the .NET 10 SDK, 0.27.1; 7 December, 0.27.0: the effects' order, copies at half; 0.26.0: the drift's fade and hold, grip loss a quarter; the motor seat's five new effects and the motor pedals' copies; 6 December: 0.25.0's pedal copies, each checked like every effect; 1 December, 15:50: her answers on the Supermodel captures; 14:10: her four Supermodel captures, verges 0 in a pit stop; 11:40: `SmVergeTests`, Scud Race's and Daytona 2 PE's verges, walls by side and a first Medium race in the emulator; 10:45: Lamp_leader for SWDC, WMMT5DX+ and 6RR on her recordings; 10:30: IDTA's leader lamp on her places; 10:14: painted strips back to 0.5; 10:05: ID0V230's painted strips by course and airborne; 09:05: her six ID0V230 captures and ID6's strengths for ID0V230; 30 November, 20:45: ID0V230's laps, lines, line times, goal clock, surfaces, strips, top gear and off-road side in the made-up race; 20:10: ID6-20's steering against USB; 20:00: ID6 steering and top gear in the made-up race; 19:30: ID6 grass in the made-up race; 18:30: ID6-17 to -19, `Id6Tests.Nov30Evening`; 16:20: her five ID6 captures, `Id6Tests.Nov30`; 15:30: ID6's race rows in the made-up race; 14:15: VR verge sides, blank rows fall back to the wheel force; 12:29: F1 hits and gas pedal, no repeated effects, 1st/2nd positions; 11:29: off-road by side, checkpoint lamps for Scud and Daytona 2 PE, top gears for VR and F1; 10:48: F1's verge side; 10:35: OutRunners hit sides and flips; 10:10: F1 verges, OutRun-4's brake lamp, OutRunners-5's hits, the helper's move to a newer process). In the cloud workspace `apt-get update` then
`apt-get install dotnet-sdk-8.0` works (Ubuntu 24.04; `dotnet-sdk-10.0` too, 10 December: then restore and build CoreTests
with `-p:UseAppHost=false` and run `dotnet bin/Release/net8.0/CoreTests.dll`, or pin 8.0 with a global.json), pip has pefile and capstone, and the two FFB repos clone from
GitHub. `apt-get install wine64 xvfb` runs Windows emulators here (MAME, 27 November): create `/run/user/0` and set `XDG_RUNTIME_DIR` first, or wine 9.0 aborts with `free(): invalid pointer`. `sh tests/CompileCheck/compile-check.sh` (plugin, helper and test target build) also needs mono-devel (`apt-get install
mono-devel` works; passed 24 November with plugin 0.23.0, helper 0.18.0 and the test pattern tool).
**Exe reading:** copy the exe to `bin.exe` in a folder; `exe/dis.py` writes `ins.pkl`, `rtti.py` `vt.pkl`, `vtables.py`
`vts.pkl`; then `fn.py`, `around.py`, `field.py`, `xref.py`, `sref.py`, `callers.py`, `fstart.py`, `calls.py`, `rawref.py`
(`python3 -I`). **32-bit and 64-bit** since 16 November: `dis.py` writes `base.txt` (image base, bits) for the others,
and in 64-bit code RIP-relative operands are absolute addresses, so `xref.py` works the same (Initial D Zero, IDTA, SWDC).
**Unreal Engine 4 exes** (SWDC 4.17; IDTA 4.24): `ue4/` works without a full disassembly (SWDC's 49 MB of code): `uprops.py`
names a class's properties and offsets (4.17), `ue424.py` the same for 4.22 to 4.24 (properties as data), `natives.py` its native
functions, `ripref.py` finds code using a global. Check the version first (`strings -a bin.exe | grep -m3 "Release-4\."`).
**Linux game programs** (BudgieLoader games): `python3 -I elf/elfsyms.py <program> <regex | 0xaddress>`; `objdump -d -C -M
intel` for the code. Absolute addresses, Module blank.

## Common values, dashboard and lamps (all games; 19 November, plugin 0.20.0; 23 November, 0.22.0; 24 November, 0.23.0)

* Three common sets, each from rows `commonrows.py` adds to every profile (ticked since 23 November), published from whichever game is selected:
  * **Effects** (`car_<name>` -> `TPTelemetry.Car_...`, 0 outside a race): what the "TP -" effect profiles read.
    Reference: the plugin's `Common_Properties.md`.
  * **Dashboard** (`car_speed_kmh`, `car_position`, `car_lap`, `car_time_left`...; plugin adds `Car_speed_mph`,
    `Car_max_speed`, `Car_max_revs`, `Car_rpm_dial`, `Car_gear_text`, `Car_final_lap`): not gated by the plugin, but
    added before each game's own race gating, so games she asked to read 0 outside a race do. `car_speed_kmh` only where
    the units are known (`KMH`/`MPH` in `commonrows.py`). Reference: `Common_Dashboard.md`.
  * **Lamps** (`lamp_<name>` -> `TPTelemetry.Lamp_...`, 23 names, never gated; stand-ins for view, leader, shift, boost,
    brake). One `Lamp_warning` for every on-screen warning (her choice). Reference: `Common_Lamps.md`.
* **Countdown (23 November):** `START` in `commonrows.py` adds a clause to `car_in_race` per game, and the race-gating loops
  (SR3, GRID, FLYINITD3, SWDC, ID0V230, OR2's speed/revs/gear) gate on `car_in_race` itself (rows reference it; the
  engine orders rows by dependency). Added: FLYINITD3, SR3, GRID, OUTRUN2SP, ID0V230, MKGPDX118/USA, GTICLUB3 (unchecked),
  SWDC (new `countdown` row in `moregames.py`; revs, gear2 and shift read there), WMMT5DXP and WMMT6RR (race state 1 once the
  countdown moves, checked 24 November), WMMT6RRP (the same, guessed). Already: ID6, BG4JP, WMMT3DXP,
  SMSCUD, SMDAYTO2PE, PCID3R (26 December; the driver's view, 3 s before GO, not the camera shots: her choice, 27 December). **19 December (her report: the Model 2 games started at GO):** checked in her recordings that afternoon:
  M2STCC host state 9, race clock 0, revs over 500 for 0.15 s (the grid once she revs, and the race's rolling start);
  M2DAYTONA game states 20 and 21 (the grid countdown; Beginner's rolling start is state 22 already); M2SRALLY race state 0
  with `state_cb` 3 and `message` 3 (6 s before GO; the attract mode is `state_cb` 2). MKGPDX118/USA's start count needs
  `real_race` (the fly-over ran) since the same day. Still GO only, no recording of a start (checked over every profile, 19
  December): Daytona 3 and 3 NSE (likely game states 20 and 21, as Model 2 Daytona), WMMT5, WMMT5DX, WMMT6, WMMT6R, MK 1.10,
  OutRunners (MAME), Crazy Taxi, Cruis'n Blast, RF3D, SRG. Profiles with no Car_in_race play effects whenever attached. The pack README's table gives each game's clause and what checked it.
* **Top gear (0.22.0):** `CommonValues` suppresses `Car_rev_limit` at gear >= top gear: `car_top_gear` if the profile has it
  (`TOP_GEAR` in `commonrows.py`, kept out of race gating), else max(5, highest gear seen in race), forgotten after 15 s
  out of a race (`TopGearForgetSeconds`; a pause is shorter).
* `lamp_` is reserved for the common lamps: Supermodel's own lamp rows are `lampstart`, `lampview1`... since 19 November.
* A new game: give it `car_speed_kmh` once its speed units are confirmed, and `lamp_` rows for any lamps it has
  (the generic names `lampstart`, `lampview1`, `lampleader`... map on their own). Game_Setup.md lists each game's.
* Docs: the three files above live in the plugin folder (TPTelemetry.zip) and in the claude.ai project under `docs/`
  (not `claude/`, so the ProjectFiles archive doesn't carry a second copy); a test checks they name every property.
  Update both copies together.

## USB capture wheels (19 November, plugin 0.21.0)

* Decoders: Logitech classic (G25 checked; G27, G29, G923 PS...), Logitech HID++ (G920, G923 Xbox, G PRO, RS50),
  Thrustmaster (T300RS family), Fanatec (CSL, DD, ClubSport, Podium), USB PID (Moza, Simucube, VRS, Cammus, Asetek,
  PXN, OpenFFBoard), Xbox pads. All but the G25 written from protocol descriptions (Linux drivers, USB PID spec) and
  **not yet checked**: the first capture from an owner settles each, including which way + is.
* USB PID layout: Windows' hid.dll on the PC (`WindowsHidPid.cs`), else the report descriptor if a capture sees the
  wheel plugged in (USBPcap's injected descriptors don't include it), else the shared layout guessed (status line says
  which).
* **Record Test Pattern** (`TPTelemetryFfbTest.exe`, DirectInput, its own process): known forces at known times, with a
  `.txt` log beside the capture. Ask owners for that capture plus the log, make, model, firmware and mode
  (USB_Capture.md, "Capturing a racing wheel"). The tool hasn't run on a real wheel yet: its first run is a check too.
* No checked game needs USB capture; on a wheel it adds road bumps and cornering to Battle Gear 4 Tuned, and road bumps
  and missing wall-hit sides to OutRun 2 SP. The hook games (CARS, FNF, Cruis'n Blast, Hummers) rely on it most.

## Where each game stands (28 December)

* **PCID3R** (Initial D Arcade Stage 3 Reimagined, the PC fan remake; 26 December, **checked in her four recordings that evening and a whole race and Akina's checkpoint on 27 December**; two earlier ones are blank, attached to the launcher): `claude/PCID3R-source-20261226.md`, `claude/PCID3R-capture-20261226.md`.
  Process `InitialDUnity.bin` (64-bit; `InitialDUnity.exe` and the long-named exe are both launchers, and stay open); every row starts from a code pattern in `Idas3Unity.dll` (plugin 0.28.0 on), then the `UnityRuntime`, its status block
  (+150) and the game object `App` (+1C0). Built from the source and her .72 English DLL, and checked by racing that DLL here: Time Attack on all nine
  courses both ways, a Legend battle, a linked race from each seat, pause, time up, attract mode. Speed, revs, gear, own limiter, pedals, steering, RT, TT, splits,
  laps, ADVANTAGE, place, drift, walls and the other car by side, each wheel's surface, oil, airborne, backfire. Drift is FLYINITD3's curve (both: 0.6 at 20 degrees, 0.65 from 38 to 45, more only in a spin; 27 December); surfaces take ID6's
  strengths. Lamps (leader, checkpoint, final lap) are made from the race: the game has no lamp outputs. Max speed 205, Max revs 9000.
  **Now for update 1.00** (28 December; checked in her Myogi battle that afternoon): every App field had moved. The Japanese ROM's DLL has the same addresses. Story mode's running start comes on at 3, 2, 1 (checked in her recordings).
  **The next game update** may move them again: `layout_ok` 0 leaves speed, revs, race and engine effects only. Take the new `Idas3Unity.dll` from the game's repository, then `tools/pcid3r/offsets.py --save`
  and the rest of that note's list.
* **BG4JP** (Battle Gear 4 Tuned): checked in nine recordings (`claude/BG4JP-capture-20261110.md`). Speed, revs, gear,
  position, leader, race phase (6 countdown, 7 racing, 8/9 finish, 11 time up), `live` (race clock moving; 0 when paused),
  time left, checkpoint, lap, nitro and boost, wall hits and scrapes by side, car contact on four sides, wheelspin,
  drift angle and drift (heading vs travel), Brake! and the curve markers (car navigation: `brake_warning`,
  `corner_ahead`, `corner_side`, `corner_sharpness`). Max speed 200, Max revs 8000.
* **ID6** (Initial D 6 AA v1.2): checked in five recordings (`claude/ID6-exe-20261108.md`, `claude/ID6-capture-20261109.md`);
  drift angle from the physics, Car_drift with Alexis's weighting: `(1 - (1 - x)^2) x sqrt(s)`, x = (|angle| - 5) / 45,
  s = (km/h - 20) / 80, both clamped 0 to 1 (5 degree dead zone, full at 50, eased; nothing under 20 km/h, full from 100).
  **Start every other Initial D game's drift from this curve** (Alexis, 10 November).
  **30 November, afternoon, from the exe (`claude/ID6-exe-20261130.md`; not yet checked):** cRace (session +20C) +18 race
  clock ms (negative in the countdown), +14 gap to the rival, +38 the goal time (not the winner's slot), +A0 time left ms,
  +A4 extension still to add; progress blocks at +B0 + 0xB4 x slot (+8 laps, +18 lines this lap, +34 distance); course
  data [race +24] +8 (+8 type 3 = laps, +73C lines + 1, +9E4 laps). Rows `time_left`, `race_clock`, `lap`, `laps_total`,
  `final_lap`, `checkpoints`, `checkpoint_passed`, `checkpoint`, `gap`, `position`/`leader` (as ID0), `game_mode`,
  `lampleader`, `lampcheckpoint`; Car_race_time and Car_gap as ID0.
  **Checked 30 November, 16:20, in her ID6-11 to -15** (`claude/ID6-capture-20261130.md`: Akina Lake story, NSX automatic;
  Myogi time trial, RX-7 manual): every line at her marks; mode 3 story, 2 time attack (one car); race clock now held at the
  goal time (`clock_ms`). **Strips:** surface 0x15 ("gensokutai", event bit 0x200, `decel_strip`) is where the game stops its
  own vibration; 0x14 (`strip`, the game's vibration level 10) borders it on Myogi; both feed Car_rumble_strip. Surface
  codes under the car (status +384) and wheels (+3CC/+414/+45C/+4A4; 0 and 2 left) and the sound area (car +1AC9) added for
  the verges; `glass_area` (codes 0x19/0x39); `lap_time`, `split_time` (race +218/+228 + 4 x slot, unchecked);
  Car_off_road_side from the gutter bits. **18:30 (her answers, ID6-17 to -19, Myogi dry and wet):** ripple strips (surface 20,
  painted, own road noise) Car_rumble_strip 0.5, grooved road (21) 0.3; the verges she drove read the gutter code 32, so a verge
  is Car_off_road with its side like a gutter (the game makes no difference); the wet changes no code; wheels 0 FL, 1 FR, 2 RL,
  3 RR; `live` (clock moving) gates `in_race` (a pause ran every effect). `split_time` checked. 177 rows. **19:30:** Car_off_road 0.8 on gravel (codes 0x19/0x39, 1 as grass until 27 December), in gutters, on verges,
  leaves and drain covers (her wish: grass a little stronger). **20:00:** no per-car rev limit (car table 0xDDB4B0: every car
  6500 + 1540 = 8040, bouncing 7940 to 8140; Max revs 8140 right for all); `top_gear` (P+980, 5 or 6) -> Car_top_gear; `steer`
  (P+248, turned round; **checked in ID6-20 against her USB steering, correlation 0.997**) -> Car_steer, Car_cornering from steering
  and speed (wheel force the fallback). 185 rows.
* **MKGPDX118** (Mario Kart GP DX 1.18): checked in two races and the attract demo (`claude/MKGPDX118-capture-20261111.md`):
  race state, speed, revs, steering, drifts (side, angle, strength), hops, boosts, glides, landings, ripple strips, water,
  hits and their side, spins and item flips, coins, the item lamp, surfaces on two courses (her names), place, laps, race
  time; no effects in the attract demo or after the line. Max speed 160, Max revs 10000. Still missing: drift meter stage,
  LED colours.
* **MKGPDXUSA** (Mario Kart GP DX USA): checked in two races (`claude/MKGPDXUSA-capture-20261111.md`), same rows as v1.18
  at its own addresses, plus bomb blasts and metal grilles. Alexis's USA exe is a modified build that uses more RAM (her note).
* **Mario Kart attract demo (19 December, her report on USA):** the demo races run race state 1, 4, 5, 6, 9 (no fly-over,
  v1.18's attract recording); `real_race` (the last of states 1 and 3 was 3) now gates `racing` and the start count in both
  versions. Waiting: a USA attract recording to confirm.
* **Surface codes in both Mario Karts are the game's surface kinds**, not looks (13 is jungle floor and striped glass): the
  full list with her names is in the `terrain` row note and Game_Setup.md.
* **WMMT3DXP** (WMMT3DX+): the force rows (joints, hits, walls, slides) checked in the 29 October and 1 November recordings.
  Since 11 November (evening) every memory row reads the game's own variables, found in its `main` with their names
  (`claude/WMMT3DXP-exe-20261111.md`): speed, revs, gear, per-car limiter, turbo and full boost, blow-off, backfire, slip
  angle, wheel slip, wall and car contact, odometer and rival gap, race state (in race = 2, ends at the line), time left,
  race clock, sections, wrong way, throttle, brake, steering, tyre load and airborne. **Checked in her 18:36 recording**
  (`claude/WMMT3DXP-capture-20261111.md`) and her answers, plus a traffic recording (20:15): speed, gear, effects from the
  countdown (driver's view) to the line (not the story movie, not paused), time left, race clock, rival gap, slide and
  steering signs, jump and crests (Car_airborne 1 / 0.3), car and traffic hits (`hit_car` into Car_impact). `rpm` = engine
  (Max revs 10000), `tacho` = the dial (needle's travel ends at the 8k mark of a 9k dial). Car hit side from slot 9's
  sign on car hits (59, opposite to walls), checked against her answers.
* **OUTRUN2SP**: checked in four recordings (2 and 3 November). Since 11 November (evening) also rows from the game's own
  variables (`claude/OUTRUN2SP-exe-20261111.md`; `jennifer` is not stripped): speedo km/h, drift state and rear slip angle
  (Car_drift), slipstream, SHIFT UP, crash motions, main sequence (Car_in_race = `racing`: GAME, no goal or time up),
  stage, race and stage clocks. **Checked in her 19:06 recording** (`claude/OUTRUN2SP-capture-20261111.md`): GO to the
  finish line, the speedo (now Car_speed, km/h, Max speed 280), stage gates, crash motions (kind 7 rear-end with the rear
  lifting, kind 1 flip: Car_airborne), drift sign (+ right), slipstream, the fork's easy arrow (`fork_sign`, 3 s), OutRun
  mode = game_mode 1, the dash's redline light (`shift_light`, 8,380 RPM). Car_drift full at 75 degrees for this game only.
  12 November (`claude/OUTRUN2SP-capture-20261112.md`): car hits and their side from the game (`car_hit`, `car_side`,
  no USB needed), `game_mode` 0 Time Attack / 1 OutRun / 2 Heart Attack, time up, attract mode (Car_speed/rpm/gear/G 0
  outside a race, this game only), redline light 8,270 on four cars, Heart Attack hearts and `challenge_won`. Open:
  Car_drift by feel, SHIFT UP (never shown), observer bit 64.
* **GRID** (parked by Alexis, 16 November; 27 December: Car_in_race from the driver's view, 4 s before GO, not the loading): speed, revs, per-car limiter, gear, throttle, brake, steering, shift lights,
  hits and wall side checked in recordings of 3, 4 and 12 November (`claude/GRID-capture-20261103.md`,
  `claude/GRID-capture-20261112.md`). From `GRID.exe` (`claude/GRID-exe-20261112.md`, `-20261116.md`): the race clock
  object, so `racing` → Car_in_race (GO to the line, off paused and at TIME OVER), `race_clock` = the TT on screen, laps
  and lap lines; every Car_ value 0 outside a race. **Open, flagged for when she comes back to it:** (1) time left and
  checkpoints: only in the `StateRaceCountdown` state (+3C float seconds, +E8 checkpoints), no fixed chain: a Cheat
  Engine pointer scan (plan at the end of the 16 November exe note); (2) `position`/`leader` and `game_mode` (7
  Championship, 8 Quick Race) from the exe, not yet read in a recording; (3) the side of car hits (`car_contact` counts
  every car's contacts, not only hers; `wall_side` gave five of eight car-hit sides).
* **SR3** (Sega Rally 3): speed (mph), revs, gear, force, hits and side, airborne checked on 2 and 12 November; the rows
  from `Rally.exe` (`claude/SR3-exe-20261112.md`) checked in her Quick Race of 16 November (`claude/SR3-capture-20261116.md`):
  player state (0 menus, 1 intro, 3 racing, 5 from the line) → `racing` → Car_in_race; checkpoints and lap lines; lap;
  position (held 0.1 s); WRONG WAY (gated by racing); `race_time` (TT) and `rt` (RT as the screen shows it: time given
  less TT in Quick Race, game mode 5; the screen shows an extension about 2 s after the game adds it). Every Car_ value 0
  outside a race. `hit` tuned from her answers (a slide and post-landing jitter no longer count). Front hits read
  whichever side the game gives (Alexis: fine). Open: mode 6 (time_left counts itself down; not yet seen), surfaces and
  water (the physics `CVehicle` path), the motion-seat driver.
* **ID0V230** (Initial D Arcade Stage Zero v2.30, `InitialD0_DX11_Nu.exe`, 64-bit, MD5 2e506fe5...): rows from the game's
  own code (`claude/ID0V230-exe-20261116.md`; `moregames.id0_rows`), the ID6 engine (cGameSession `<main>+18B4E50` → cRace
  +290 → cars +38/+40 → cMoriCar), both slots and yours. **Checked in two recordings, 16 November**
  (`claude/ID0V230-capture-20261116.md`): the tutorial intro race (Trueno, manual) and an Irohazaka time attack (RX-7,
  automatic) and a story race (Silvia, automatic, rev counter readings): speed (the speedo), revs (the counter: manual
  P+B08, automatic P+B04 x 0.885), gear,
  steering (game + left, turned round), drift angle sign, race clock, time left, checkpoints, places (`gap`, rival races
  only), contacts and wall sides, gutter, leaves, landings, ripple strips (vibration level 5), in_race off in the tutorial's
  how-to demos. Max speed 220, Max revs 8140. She runs it under segatools v5; TeknoParrot the same (same exe, game memory
  only). FFB feels kicky and weak (the game's own force); effects don't depend on it: Car_cornering comes from steering and
  speed. Lamps made from race values (`lampleader`, `lampcheckpoint`; no OutputBlaster entry). Open: grass, drains, oil.
  **30 November, 20:45, from the exe again (`claude/ID0V230-exe-20261130.md`; not yet checked):** ID6's rows of that day mapped
  across (cRace +30 the course: C+8 flags pick one of two line counts, C+10 data: +8 type 3 or 4 = laps, +BDC/+BE0 lines + 1,
  +E88 laps; +50 goal time; progress blocks +1A0 + 0xC0 x slot (+8 laps, +18 lines this lap, +34 distance); +320/+338 + 4 x slot
  line times; status block +3AC/+3F4/+43C/+484/+4CC surface codes, ID6's + 0x28): `lap`, `laps_total`, `final_lap`, `lap_time`,
  `split_time`, `checkpoints`, `checkpoint_passed`, race clock held at the goal, `surface`, `surface_w0` to `_w3`, `strip`,
  `decel_strip`, `glass_area` (was `grass`), `top_gear` (P+AD0) -> Car_top_gear, Car_off_road_side. One limiter for every car
  (the table at exe +103E3B0, in .rdata: 6500 + 1540). The physics shakes for the grooved road (0x15) too, unlike ID6.
  178 rows. **Checked 1 December in her six captures** (`claude/ID0V230-capture-20261201.md`: Irohazaka time attack, 86 GT
  manual; Hakone story, GT-R; Myogi's start, RX-7; Akina Lake two laps, NSX): lap lines, checkpoints, goal times held, top gear,
  surface codes (16 road, 20 ripple, 21 grooved, 32 gutter/verge, 18/50 leaves, 48 drain covers, 27 joints), wheel sides. Myogi's
  grooved road shakes here; Irohazaka's painted strips (20) don't. **ID6's strengths (her wish, 1 December):** Car_rumble_strip 0.5
  on code 20 (Irohazaka's painted strips included), 0.3 on 21; Car_off_road 0.8 gutters/verges/leaves/drains, gravel (0x19/0x39; 1 as grass until 27 December).
  **10:05 (her answers):** sides and results times confirmed; Irohazaka's and Hakone's painted strips tried at 0.3 (Myogi's ripple
  strips 0.5), then **all back to 0.5 at 10:14** (her wish); they are told apart by the course number (`course` = low byte of the course word: 0 Akina Lake, 1 Myogi, 4 Irohazaka, 13 Hakone;
  `strip_painted`); `airborne` from the landing bit (off at take-off; only once it has been on in the race) -> Car_airborne,
  Car_landed, and no road bump for those landings. 182 rows.
* **FLYINITD3** (Initial D Arcade Stage Ver. 3 in Flycast; **wrapped up 17 November**): notes
  `claude/FLYINITD3-flycast-20261117.md` (Flycast's RAM), `-states-` (save states), `-capture-` (eleven recordings, her
  answers, every row's evidence). **Since 19 November for Flycast v2.7-1-g44e4c7b50** (64-bit, MD5 d8db8f69...): emulated
  RAM is `<main>+29D0C10` -> + (game address & 0x1FFFFFF) (`moregames.fly_ram`, `FLY_RAM`; v2.5-219-g27a913fc0, where all
  the checking was done, was `<main>+2840C90`; how to find it in a new build: end of the `-flycast-` note); the game's own pointers are followed with `@` offsets (plugin
  0.18.2, helper 0.17.1; `moregames.fly_ptr`). Process `flycast.exe`; Max speed 205, Max revs 9000. **All checked in
  recordings** (Civic, GT-R, RX-7, Trueno and an 8000-rev car; Akina Lake, Irohazaka, Akagi, Myogi; story and time trial;
  manual and automatic; through the line and time up; `Fly3Tests.cs`, two fixtures):
  * Player's car (static, 0x0C9008A4 to 0x0C9017F8): `speed` C2C (m/s x 3.6), `rpm` EA4, `gear` E88 (0 on the grid),
    `gap` 1650 (ADVANTAGE), `thr_revs` E9C and `rpm_top` EA8 -> `rev_limit`, `rpm_frac`, `throttle`; `steer` BB8 (turned
    round, + right); `contact` B40 with `kick_x` C48 and `kick_y` C4C (the push along the world's axes, turned by the heading into `kick_lat`, 26 December) -> `wall_contact`, `hit`; surfaces
    A74 to A80 -> `rumble_strip` (code 20), `gutter` (18, 32, 48, 49), `grooved_road` (21); `yaw` 8C0 against the travel
    `move_x`/`move_z` 8B0/8B8 -> `drift_angle` (+ right-hand drift) and `drift` (ID6's curve full at 45 degrees: her
    hardest drifts 0.62, as she asked; not raised during a contact).
  * Race object [0x0C8FF174]: `rt` +418 -> +8, `race_clock` +588, `lap` +590 (1/6000 s); `race_ok` (it holds rubbish for
    0.6 s as a race is cleared); `racing` = live, gear > 0, race_ok, clock moving -> Car_in_race (GO to the line or time
    up); `lampleader` (from GO, gap >= 0, held until the race is cleared, as ID0) and `lampcheckpoint` (time left jumping
    up, 2 s): made from memory.
  * Common: Car_in_race, speed, rpm, gear, accel_g, throttle, rpm_frac, impact(+side), wall_contact, rumble_strip,
    off_road (gutter), drift, drift_angle, grip_loss, cornering (from steering and speed, as ID0), all 0 outside a race;
    Car_road_bump and Car_vibration from Flycast's `midiffb` output (read 0 with outputs off).
  * Outputs are optional: with the FFB Arcade Plugin's files in Flycast's folder the game froze in the menus (removed).
    Lamp bit 3 blinks through the race; nothing follows the lead. `ram_probe` (removed 17 November, back 18 November
    at her request): a steady 3509307139 means the RAM pointer is right for that Flycast build.
  * **Open if she returns to it:** hits from the rival from behind show in nothing; other courses' surface codes; how
    Car_drift and Car_cornering feel on the rig with shakers; her FFB result (Flycast's haptic power, or the FFB plugin
    alone). The rom zip has no program: code is read from a save state's RAM (`sh4/flystate.py`, `sh4/sh4dis.py`).
    Other Flycast profiles untouched (outputs only).
* **SMSCUD** (Scud Race in Supermodel; started 18 November, **checked in four recordings** the same day): notes
  `claude/SMSCUD-supermodel-20261118.md` (the RAM pointer, the emulator method, every address) and
  `claude/SMSCUD-capture-20261118.md` (her recordings, changes, questions). Supermodel 0.4-dev git 0b82a98 (64-bit, MD5
  440c8330...): RAM is `[[<main>+AE6280] + 8] + game address` (`moregames.sm_ram`; bytes at A ^ 3, 16-bit at A ^ 2).
  Process `supermodel.exe`; Max speed 350, Max revs 9500. Race sequence 0x10525C (phase, Beginner's rolling-start
  countdown, top byte = finishing place less 1) -> `racing` (GO or the 3-2-1 to the line or time up), `final_position`,
  `finished`; time left 0x104010 and race clock 0x10400C (frames, 57 a second); `pit_stop`; car record 0x181000 (0x300
  each, 40 cars): car +105 (4 Porsche, 5 Viper, 6 F40, 7 McLaren) -> `rev_limit`, speed +118, revs +244, gear +23C, pedals
  +1E7/+1BF, steering +1C0, laps +198, position +1D4, lap times +1CC/+1D0/+1D2, crash timer +1B7 (big crashes only), road
  strips +288 to +298 (`wall_contact`), car contact +2F7 and near car +101 bit 4 (from the emulator), movement +178 to
  +180 (`airborne` from free fall, `light` over crests) and heading -> `drift_angle` (Car_drift straight 14 to 58
  degrees, from her F40 points). Car contact sides and wall sides confirmed in her F40 recording; REVERSE! matches
  `wrong_way`. Car_in_race also on the grid on Medium and Expert (revs and gear, and Car_throttle 1 so the engine follows
  the revs: her answer). F40 limiter 9040 (her fifth recording).
  **1 December, 11:40, from the emulator (`claude/SMSCUD-SMDAYTO2PE-verges-20261201.md`; not yet in her recordings):** each
  wheel's ground kind at car +0x29E/+2A0/+2A2/+2A4 (`surf_fl` to `surf_rr`; 2 road, 4 grass, 1024 rough ground: dirt, gravel,
  cobbles, boardwalk; 256, 32, 64 walls) -> `verge` (0 road, 1 grass, 2 rough), `verge_side`, `off_road` (grass 1 a wheel, rough
  0.8) -> Car_off_road and its side; `wall_left`/`wall_right` from the wall kinds (road strips in older recordings) feed
  `wall_contact` and `hit_side`, so the verge no longer reads as the far wall; Car_vibration (the game's, on grass) held back
  while Car_off_road plays. **A first Medium or Expert race since Supermodel started keeps the race phase at 0** (hers had 4
  from a Beginner race first): `racing`, `grid`, `finished` take 0 too, or Car_in_race stayed 0 in such a race.
  **14:10, checked in her SMSCUD-21 (Medium, F40, first race: grid and race read) and SMSCUD-22 (Beginner night, Porsche):** grass
  1, dirt and flat verges 0.8, the game's vibration held back. **15:50:** the pit lane is the rough kind too; kind 512 is the pit's
  speed line; `pit_lane` (from the line or the stop until back on the road) plays 0.2 (her wish), `verge` 4.
  NVRAM: LINK ID SINGLE.
* **SMDAYTO2PE** (Daytona USA 2 Power Edition in Supermodel; new 18 November, 15:00; she works on the Power Edition
  only, `SMDAYTONA2` stays force and lamps): values found in the emulator from her ROMs and NVRAM
  (`claude/SMDAYTO2PE-supermodel-20261118.md`): in-game byte 0x1065E7, time left 0x105010, race clock 0x10500C, car
  record 0x501000 (0x1000 each). **Checked in three recordings** (17:10, `claude/SMDAYTO2PE-capture-20261118.md`):
  `racing` GO to the line or time up; Car_in_race from the start (rolling start kept, her wish; the grid on Advanced and
  Expert, with Car_throttle 1 there); car class 1 NORMAL, 2 HARD, 3 SPECIAL; car contact +0x3C0, its side from the
  game's roll command (`force`: roll right for left hits; front-corner hits send 175, no side); `pit_stop` (time left
  still; effects stay on); Max revs 8500 (8.2k on the dial), and `rev_limit` by class from two limiter recordings
  (EASY and SPECIAL 7650, NORMAL and HARD 8500) for Car_rpm_frac; Car_drift fitted to her three points (her answers
  17:35). One player record whatever the car. **`rpm` is the rev counter, +0x1E0** (19:10, from her SPECIAL standing start:
  it shows wheelspin and clutch slip; +0x1DC, the wheels' revs, is `rpm_wheels`). **Open:** front-corner car-hit side; whether speed should weigh
  more in Car_drift (all her drifts were at 260 to 295 km/h); the other courses.
  **1 December, 11:40, from the emulator (verges note; not yet in her recordings):** ground kinds at car +0x236 to +0x23C
  (2 road, 4 grass, 16 gutter, 1024 the oval's apron and run-off, 256 and 32 walls, 128 Advanced's purple band unused; top bit
  32768 dropped) -> `verge` (3 gutter too), `verge_side`, `off_road` (grass and gutters 1, apron 0.8), walls as Scud.
  **14:10, checked in her SMDAYTO2PE-21 (Beginner, NORMAL) and -22 (Advanced, HARD):** grass and apron or rough ground read.
  **15:50 (her answers):** kind 256 is a kerb's slope -> `rumble_strip` (Car_rumble_strip, a quarter a wheel), not a wall; a kerb's
  flat top is 1024 (verge 0.8); walls only kind 32; wall hits and their side from the game's roll command (0.5 or more counts,
  the strongest in 0.3 s gives the side); `pit_lane` 0.2 as Scud.
* **SWDC** (Sega World Drivers Championship v2.30; from its exe, 18 November; **checked in her GT300 and GT500 races of
  19 November, SWDC-11 and SWDC-12; wrapped up 19 November, 12:30**): `claude/SWDC-exe-20261118.md`, `claude/SWDC-capture-20261119.md`. UE 4.17; the player's physics are blueprint
  variables (the cheat table's speed2/gear2 go through UE's name-hash map). The exe's `UCarLibrary` keeps native per-car
  records: data model Q = `[[[<main>+4B07438] + 278] + 10]`, your car number Q+16D0 (from 1; 0 in the menus), records
  `[Q+2550]` 0x578 each, lap time limit Q+2C18 (300, then 180 at each lap line). Your record (plugin 0.19.0's
  `278, 10, 2550, [-E80]*578, F - 578`): race state +2E0 (1 loading and countdown, 2 from the rolling start, 3 from the
  line, 4 to 6 retired) -> **`in_race` = state 2; every game value and every Car_ value but Car_in_race is 0 outside it**
  (Alexis: from the rolling start to the line or time up). Lamp_leader since 1 December (`lampleader`, from the class place, held
  past the line). Since 23 November `countdown` (state 1) adds revs, gear and
  Car_in_race before the rolling start. km/h +460 (the speedo: Car_speed, Max speed 230), gear +490
  (= gear2), brake +480, place +410, class place +420, lap +1E8, sector +1D8, clock +4B8 (TT), position +2F8, yaw +314
  (drift angle against travel, + right-hand: checked). Car_rpm = the table's `revs` (the record's +470 isn't the engine).
  `position` = class place +420 (what the screen and results show), `overall` +410. **From her answers (11:00):** car
  contacts and walls from the sideways shove (`jolt` from position and heading, `car_contact` over 4 G while not
  sliding: all twelve found, sides right) -> Car_impact/side; head-on hits from the speed (`hit`, 5 G while braking);
  verge and solid kerbs from the game's vibration command (strength and period) -> Car_off_road, Car_rumble_strip;
  Car_drift = 0.072 x (|angle| - 10)^0.6 x sqrt(min(km/h, 150) / 100), fitted to her seven slides; the contact side is
  the first shove's (12/12 GT300, 8/10 GT500). Sparks come on downshifts under
  braking (unused). `checkpoint` (sector and lap lines, three a lap) ticked: no time extensions in this game. Her GT500
  race (SWDC-12, 11:30): class place = overall at the front. Attract mode reads 0. **Open** (end of
  `claude/SWDC-capture-20261119.md`): solid kerbs on the GT500 course send no vibration (Car_rumble_strip 0 there); a car
  pushing from the inside of a corner read the wrong side; Car_drift over 0.1 about 11% of a race.
* **WMMT5DXP** (WMMT5DX+): force rows, speed, revs, gear, race clock, `in_race`, pedals, turbo checked in recordings of 29 October,
  1 and 3 November (notes per recording). **23 November, evening:** `wmn5r.exe` and MasterRaver's WMMT trainer 0.9.5
  (`claude/WMMT5DXP-exe-20261123.md`): `race_state` (+1FD178C: 1 countdown, 2 racing, 6 time up, 8 goal...), `time_left`
  (+1FD175C), `countdown` (+1FD17C4, 4 s), `afterfire` ([[+1F55348]+8]+58, a static object: no scan), `rival_gap`s, `race_mode`;
  Car_in_race also in state 1, Car_time_left, Car_gap. **Checked in her race of 24 November** (`claude/WMMT5DXP-capture-20261124.md`):
  all of them; `afterfire_time` is a counter. **Afternoon (her answers, 15:03 run):** START is state 1 with the countdown moving
  (state 1 can hold 5 s on a still screen first); Car_rpm = `rpm_engine` (+354), Car_rpm_frac = `rpm_engine` / (0.97 x
  `rev_limit`) so the limiter starts at 94% of the car's top revs (the cars top out there in 2nd/3rd; fuel cut 99%), Max revs
  10000 (was 8900 for `rpm2`, now the fallback); `afterfire` 0 outside a race; `rival_near` (rival within 5 m) turns hit and
  scrape sides round for car contact (from 6RR; not yet seen on 5DX+). **Satisfied (Alexis moved to a new chat).** Lamp_leader since
  1 December (`lampleader` from `place`, race states 2 to 9; 6RR and 6RR+ too).
* **WMMT6RR**, **WMMT6RRP** (23 November, evening, from the trainer's tables; 6RR checked 24 November, 6RR+ not yet): race root in
  `Wg6Enma_Release_IDL0.dll` (6RR +29B3E0, 6RR+ +29F540): speed, revs, gear, pedals, turbo, frames, distance, place, time left
  (the cheat tables' GTimer1), race clock by pattern ([root ptr + 0x18]+18), rival gaps (6RR). `in_race` follows the race
  clock: the first thing to check. 6RR+ still has no force rows and no afterfire (needs its exe).
  **6RR's `wmn6r.exe` (23 November, night; `claude/WMMT6RR-exe-20261123.md`):** the trainer's 3.05.03 exactly; `afterfire`
  `[[+1ED8AA8]+8]+58`; `gear` and `race_time` now the trainer's (the FFB plugin's 6R addresses are in its `.reloc`); the race
  code is in the DLL, so the DLL would settle the clock, time left and state.
  **24 November (`claude/WMMT6RR-capture-20261124.md`):** the DLL gave `race_state` (+29B538), `countdown` (+29B540), time left
  and race clock confirmed, `rpm_engine`, `rev_limit`; START is race state 1. Her race checked Car_in_race (GO to TT 0:37.22,
  then everything held: her pause), speed, gear, turbo, time left, afterfire, place and gap. **Afternoon (her answers, 15:08 run):**
  as 5DX+ (START with the countdown moving, `rpm_engine`/`rev_limit`, Max revs 10000 and Max speed 230, which were blank, so 6RR
  had no engine or limiter effects before; menu flame left out); her two left-side contacts with the rival read + (right) in the
  game's force: `rival_near` turns them round (to confirm: TT 0:04.75 and 0:10.25 of the 14:10 race should be right-side).
  **Satisfied.** 6RR+: `race_state`/`countdown` at +0x4160, `rpm_engine`/`rev_limit` at 6RR's root offsets, all guesses; she has no
  copy yet (exe and DLL wanted for force and afterfire rows).
* **IDTA** (Initial D The Arcade v2.31, Season 3; **from its exe, 24 November, and IndRun.dll, 26 November; checked in her first race, 26 November** (`claude/IDTA-capture-20261126.md`; fixture and `IdtaReplayTests.cs`): race state, start and restart, meter, gear, limiter, place, steering, wall hits and side, drift sign):
  `claude/IDTA-exe-20261124.md`. `GameProject-Win64-Shipping.exe` (64-bit, MD5 ad12161c...), **UE 4.24** (`ue4/ue424.py`). The
  race runs in Sega's `IndRun.dll`; the game keeps each car's state as FCarState (0x1F0) in its `UCarStateComponent` (+B0).
  Your car: GWorld `<main>+3EBFF10` -> 170 -> 38 -> 0 -> 30 -> 248 (your PlayerController's pawn: the car's tick shows it is
  possessed) -> 280 (component); `car_ok` = the component's class is UCarStateComponent's (`<main>+3D28070`). Rows
  (`moregames.idta_rows`): meter km/h (`kmh`) and revs, gear (Operation.GearRate, to check), pedals, steering, place, drift gauge
  and lamp, wall and car depths against the exe's hit depths (`wall_hit_min`, `car_hit_min`), gutter and jump bytes, tyre ground
  codes (`ground_0` to `3`), position and heading (quaternion), drift angle and contact side as SWDC. **The race from IndRun.dll**
  (26 November, `claude/IDTA-dll-20261126.md`): race R = `IndRun.dll+1D16D0` -> 8 -> 0 -> 8; `race_state` R+660 (2/3 start =
  `countdown`, 4 racing = `in_race`, 5 over), `race_ms` R+AD4, `left_ms` R+530 (ms), `extend_flag` R+65C, `ir_local` R+C; your
  car's meter speed and revs through the actor map R+5B8 (`ir_side`, `ir_kmh`, `ir_revs`: must equal `kmh`/`revs`), the
  fallback for Car_speed and Car_rpm. For the first capture the game rows read whenever
  `car_ok` (not only in a race), so a wrong `in_race` can't blank it; Car_ values are gated on `car_in_race` as SWDC. Max speed
  260, Max revs 9000 guessed; Car_drift ID6's curve. The cheat table's `speed`, `rpm` (an engine container, not fixed) and
  `timer` (GWorld -> game mode +128 -> blueprint actor +348 -> +22C) kept to compare.
  **Since her race (26 November, afternoon):** game rows and Car_ values 0 outside `in_race` and `countdown` (the last 5 s
  before GO, race clock from -5 s, and the rolling restart, state 13); yaw + 90 (nose = body Y); hits = wall depth rising
  (0.5 s lock-out), side from the tyres on ground 32 (FL, FR, RL, RR); `car_depth` isn't a depth and no car contact is
  found yet; `position` = Rank + 1; `steer` is the wheel angle in radians (+ left), `steer_n` -1..1; Car_rpm_frac 1 on
  `over_rev`; `shift_light` = `meter_lamp` / 6; Car_cornering from steering and speed (the game's force peaks at 0.23: her
  "weak FFB"); checkpoint = the extension flag; Max revs 10000.
  **Evening (her answers):** start and wall sides confirmed; Car_drift x 0.684 (her hardest drift 0.65); **car contacts**
  from IndRun.dll's 59-frame contact cooldown on your car's controller (actor +118 -> car +40 -> +3A4: `car_touch`, into `hit`),
  side from the nearest car (`car_side`); **every car's distance** from the state blocks' +D0/+F0 (`car0_dist` to `car3_dist`,
  `nearest`): give her these distances with capture times. The dial's limiter mark = `over_rev`.
  **Night (IDTA-2 to -4):** car contacts checked (IDTA-4: the cooldown at every contact; actor 1 = the main opponent);
  `car_new` starts a hit, `car_rub` (the game's repeats while touching) is a scrape, `car_side` 0 straight ahead or behind;
  raw contact-slot rows to match her on-screen characters. Irohazaka: drops caught (`jumping`), no wall code 32, gutters
  waiting on her names for ground codes 18, 28, 48, 50, 58. 911 and GT-R limiter 8,058.
  **Late evening (her answers):** codes named (18 leaves, 28 apex dirt verge, 48 painted stripes, 50 leaves or a gutter of
  them, 58 the verge's edge; 20 unnamed) -> `verge` (Car_off_road) and `rumble_strip` (half strength); the game sends no
  surface vibration. Wall side = tyres on 32, else the sideways speed's change 0.1 s in (`wall_side`: 8/8 on Irohazaka).
  On-screen contact characters ザシ and ドン not decoded yet (not the side: ドン with car 1 ahead, ザシ once she was ahead).
  Wall touches under 0.015 deep ignored (`wall_firm`, her wish).
  **27 November (`claude/IDTA-capture-20261127.md`):** checkpoints feed Lamp_checkpoint everywhere; `in_race` needs the race
  clock moving (a pause keeps state 4); time up = state 6; `wrong_way` (Meter.IsReverse) -> Lamp_warning; raw contact-slot
  rows removed (cleared within the frame: the characters stay undecoded). Akagi: three cars, codes 16, 32 (once), 48.
  **10:50 (her answers):** code 20 (stripes across the road) and 48 -> Car_rumble_strip; 32 off a wall (Akagi gutter) ->
  Car_off_road. A hidden car in her Akagi story race (car 2: drives her line 16 s behind, not drawn) is counted in the
  game's place; raw per-car rows (`ri*_`, `ir_prog_*`, `ir_bits_*`, unpublished) recorded to find what marks it.
  **11:10 (IDTA-9):** car 2 scripted (same path each run); race info +10 = Rank, +14 = distance from her along the road
  (float, negative ahead; place = 1 + cars below 0); status bit 2 set for her car and car 2, not the opponent (to check on
  Akina's visible computer cars before leaving such cars out). Akagi code 21 unnamed.
  **11:35 (IDTA-10, -11, her answers):** bit 2 is the car model's, not a mark; Car_position = `place` (race info: 1 + cars
  ahead on the road, leaving out a car whose progress reads past the finish); Akagi code 21 (grooved road) -> rumble 0.3.
  **1 December, 10:30:** `lampleader` (Lamp_leader) from `place`: first place, from the countdown's last 5 s, held through pauses,
  story breaks and past the line until the race ends (states 4 to 13); alone in time trial. Checked on IDTA-8 to -11. IDTAS5 gets
  it through the port, unchecked.
* **IDTAS5** (Initial D The Arcade Season 5 v3.10; **27 November, afternoon, from its exe and IndRun.dll; she can't run it, so
  nothing is checked**: `claude/IDTAS5-exe-20261127.md`): v2.31's profile row for row and formula for formula with each address
  mapped (`moregames.idtas5_port`, built from the finished `IDTA`, so v2.31 changes carry over; it stops the build on a read it
  can't map). Still UE 4.24, every class and structure the rows read unchanged. Exe: GWorld +3F3EB90, UCarStateComponent's class
  +3DA5670, drive board packet +3DB3094 (FSciImpl's COM1 send buffer). IndRun.dll: race static +21C720; race fields from +4D0 up
  +8 (state +668, time left +538, clock +ADC, map +5C0, count +5C8, extension +664, race info +AD8); +C, the session mode and
  every car-side offset unchanged. The cheat table's own `speed`, `rpm`, `timer` kept. `commonrows.PORTS` gives it IDTA's
  clauses; every row's note says it's mapped and unchecked. `IdtaS5Tests.cs` replays v2.31's eight recordings through both.
  `IDTAS5V321` (v3.21) still timer only: the same method would map it from its exe and DLL.
* **MAME, GroovyMAME 0.251** (27 November, afternoon; `claude/MAME-groovymame0251-20261127.md`; **nothing in her recordings yet**):
  her `mame.exe` says "0.194" but is MAME 0.251 with switchres (MD5 3c13ea10...). Game addresses are MAME's drivers'; the route is
  the exe's: `<main>+12649CA0` (s_manager) -> 18 (machine) -> 250 (RAM block list) -> 8 x block -> game offset; `ram_probe` = the
  block count (OutRun 8, OutRunners 6, VR 11, F1 Super Lap 7). 68000 bytes at offset ^ 1. Found by running her exe
  under wine with a Lua logger driving each game. Process `mame.exe`. **She runs `output windows`** (the FFB Arcade Plugin needs it;
  MAME has one output provider, TP Telemetry hears only network), so since the evening the lamps and motors come from memory too:
  OutRun port byte 0x60B6E (shaker, Start, brake lamp) and bank motor `<main>+12649CA0, 18, 8, 10, C28` (segaorun_state);
  OutRunners 0x20E0C0/C8/D0 (checkpoint, leader, shaker); VR's output finders in model1_state (`18, 8, 10, A00..A28, 2C`, drive
  board `9B0, 2C`). F1's lamps not readable (Lamp_leader from position instead). Row names can't start `out_`.
  * **MAMEOUTRUN**: speed (km/h, sub CPU 0x6079C), rev bar 0x60782 (0 to 255, Max revs 255), gear (0x60051 bit 4: low/high),
    game state 0x6080D (9 to 11 start line = countdown, 12 racing), time 0x60861 BCD, wheels off 0x60B1B (1 L, 2 R, 3 all),
    crash state 0x60B77, squeal 0x60B90. She wants the shaker and the bank motor both: the bank motor needs the Moving cabinet,
    whose game never runs the shaker, so `vibration` is also made from the wheels leaving the road. Open: traffic hits, stage.
  * **MAMECHASEHQ: dropped from the pack** (her wish, 27 November, evening, "for now"): the rows are kept in
    `moregames.mame_chasehq_rows` and the MAME note, for when she picks it up again.
  * **MAMEORUNNERS**: player 1's speed 0x208F50, time 0x201284 BCD; in_race = clock moving and the car moved (stand-in).
    30 November: surface under each side 0x209141 (right) / 0x209142 (left), 7 = verge (Car_off_road 0.5 a side); scrape 0x209065
    (255 touching the scenery or the poles: Car_wall_contact, side from the verge, else right; 0.5 Car_impact). All seven of her
    ORN-3 verges and the poles matched. 10:35 (her OutRunners-5 answers): `edge` 0x209140 (bit 0 right, bit 1 left off the road)
    gives scenery hits their side (Car_impact_side; 0 for trams and tankers, which she treats alike); `flip` 0x209137 -> Car_airborne.
    Open: race state, gear, revs (so no rev limiter effect), position.
  * **MAMEVR**: state 0x501138 (18 pit start, 20 racing), speed 0x400D14, place 0x400E23 + 1, timer 0x50116C / 32, checkpoints
    0x501188. Open: gear, revs.
  * **MAMEF1LAP** (new): speed 0x20040C, RPM 0x2004E4 (Max revs 14000), gear 0x2004F0 + 1, timer 0x20EE86 / 30, position
    0x200412 + 1 (Lamp_leader made from position 1, her wish: the cabinet lamps aren't readable); in_race = clock moving
    (stand-in). 30 November (her F1-3): grid = timer 2400 with the car still (countdown); shift light and limiter from 13,900 revs
    racing, 11,800 on the grid (`rev_limit` row), the limiter at half on the grid (`car_rev_limit_level`, plugin 0.24.0), all five of
    her light times within 0.05 s; bottoming 0x20054E (3 to 6 = sparks, a 0.35 Car_road_bump burp; 1 = quick runs, kerbs?).
    10:10: surface 0x200528 (106 road, 108 off the road, 112 kerb strip) -> Car_off_road, Car_rumble_strip, matched to her F1-3
    verge times. 10:48: `verge_side` from 0x205790 (50 left-hand verge, 113 right; checked on all 13 of F1-5's); grass and sand
    stay alike (her choice). 12:29: gas pedal 0x200416; car hits made from the speed (`contact`; no contact value in RAM found),
    three of her four F1-6 hits. Open: race state; a linked game.
* **GTICLUB3**, **M2STCC**, **M2DAYTONA**, **M2SRALLY**:
  checked in earlier recordings (notes per game). The Model 2 starts: 19 December (Common values, Countdown, and
  `claude/TPTelemetry-History-20261219.md`); new rows: Daytona's `state_timer` (0x5010A8, the grid's countdown in frames), Sega
  Rally's `message` (0x20A760: 1 time extension, 2 finish, 3 from the start line) and `state_cb` (0x202098: 2 attract mode, 3 in
  a game). STCC's `in_race` ends at time over (time left 0). No wrong-way row in any of the three yet.

## Lessons learned (4 November to 26 December)

* **A native DLL with exported functions can be raced without its game** (PCID3R, 26 December): a small MinGW host under wine calls its initialise and step
  functions with scripted keys, so rows are checked on whole races before the first recording. A missing Windows function can be filled in the host's import table.
* **A module that is rebuilt often needs a pattern, not an address** (PCID3R): choose code that repeats all over the DLL and check every match gives the same pointer; then
  check the structure too (`layout_ok`), as the pointer can still be right when the fields behind it have moved.
* **Never assume which way a world turns** (PCID3R): its axes are mirrored, so drift and push sides came out backwards until checked by steering right into a wall.
* **A push in world axes isn't a side** until it is turned by the car's heading (PCID3R, then FLYINITD3, whose side had been right in six of seven contacts by luck of the road).
* **A push can alternate frame by frame** (PCID3R, 26 December): an effect set off by a jump in it never ends. Compare with its highest over the effect's own length.
* **Check which process holds the module before naming it** (PCID3R): the exe with the right name was a launcher; the game was a `.bin` beside it. Read the launcher's source or ask for a Task Manager name.

* **The same surface code needn't shake the same** (ID0, 1 December): Myogi's and Irohazaka's strips both read code 20 under
  every wheel with no other bits, but the game shakes only on Myogi's. Decide strip effects from the code and her words, and
  check the game's own vibration per course before calling a strip silent.
* **A note's "filled at run time" can be wrong: check which section an address is in** (ID0, 30 November): the car table at
  exe +103E3B0 was called run-time data on 16 November, but it is in .rdata with every car's values; a dump of it settled
  the limiter and the gear count in a minute.
* **The same engine can treat a surface differently** (ID0 against ID6, 30 November): ID0's physics sets its strip flag for
  0x14 and 0x15 alike, where ID6 stops its vibration on 0x15. Map structures across, but re-read the decisions.
* **A game can silence its own force on a surface** (ID6, 30 November): on its "gensokutai" strips it sends vibration 0, so
  the wheel feels nothing there; the event flags and surface codes still show them. Check the vibration command on each surface.
* **An engine's later game is a map for its earlier one** (ID6, 30 November): Initial D Zero's checked cRace fields (clock, gap,
  time left, extension) were in ID6's cRace in the same order at 32-bit offsets, and its debug strings (`cRace::checkTimeExtension`)
  confirmed them in minutes. Re-read a guessed field when the code is open again: ID6's race +38 was the goal time, not a slot.
* **Check an emulator's version string before trusting its file name** (MAME, 27 November): "GroovyMAME 0.194" was 0.251.
* **MAME allocates every RAM area at start-up; its list of RAM blocks is the fixed route** (running_machine's memory_manager
  `m_datablocks`, in driver order), reached from `mame_machine_manager::s_manager`. One route serves every game in that build.
* **A Windows emulator can run here under wine** (headless with Xvfb), so the exact exe she uses can be driven by its own Lua
  and its process memory read through `/proc/<pid>/mem`: the route is checked, not guessed. wine 9.0 needs `XDG_RUNTIME_DIR`.
* **A big stripped GCC exe gives up its classes through typeinfo names** (`20mame_machine_manager` -> typeinfo -> vtable ->
  constructor and destructor), and compiling the same source's headers with MinGW (`-fno-access-control`) prints member offsets.
* **MAME's runs aren't repeatable frame for frame:** take the screenshots and the RAM from the same run.

* **A new build of a known game ports by mapping, not by redoing** (IDTA Season 5, 27 November): check the engine version and
  each reflected class and struct the rows read, then find each global by the same route the old note used (a getter, the
  string beside the code, `StaticClass()`), and each DLL field from the export that reads it. A race object grew 8 bytes
  in one place, so every field above it moved together: confirm each used field anyway. Build the port from the finished
  profile and replay the old recordings through both: identical outputs prove only the addresses changed.
* **Check the UE version before the tools** (IDTA, 24 November): 4.22 and later keep the reflection as data (property params
  structs, in IDTA's .data), so `uprops.py` finds nothing; `ue424.py` reads them. Names are linker-merged string tails: follow
  pointers, don't search for names.
* **Check a rotation's axes against the travel before using it** (IDTA, 26 November): the car body's nose was its Y axis,
  so the heading was 90 degrees out until compared with the direction of travel driving straight.
* **A field named like a depth can be a counter** (IDTA's CarHitDepth: 100, down 2 at each wall contact): check new fields
  against events in the first recording before building on them.
* **A race DLL's exported getters lead to its statics** (IndRun.dll, 26 November): every `cUE4Interface` getter starts from
  one static, and the callback binders show which object holds what they send; the race info sent to the game matched the
  game's FRaceState field for field. Its `.pdata` was junk: disassemble the whole `.text` (capstone, 0.5 MB in seconds).
* **An arcade UE4 game may run its race in a DLL of its own** (IDTA's `IndRun.dll`, delay-loaded: pefile's delay imports name
  every export). The Unreal side keeps copies in reflected structs, which a profile can read; the DLL gives fixed addresses.
* **When blueprints build the race, C++ has no path to it**: go through the engine (GWorld -> game instance -> player
  controller -> pawn), after checking the car is possessed (IDTA's car tick gates on `IsPlayerControlled`), and check the pawn
  by its component's class pointer against the cached `UClass*` (Int64 compare in a formula).
* **For a first capture, don't gate game rows on an unchecked `in_race`**: gate them on "the object is the right one"
  (`car_ok`) so the recording shows everything; gate the Car_ values as usual.

* **A trainer's per-edition table is a map of the game** (MasterRaver's WMMT trainer, 23 November): one set-up function per
  edition writes every address into a structure; its readers and help text say what each field is. Read it with the
  game's exe beside it: an object the trainer finds by scanning memory may be a static singleton in the exe (WMMT5DX+'s
  afterfire). Take telemetry only; don't touch a licence check.
* **Debug displays name state machines** (WMMT5DX+'s race states and time left, from a `[%s]` print and its name table).
* **The HUD's info functions are the cleanest map** (6RR's DLL, 24 November): `Get2DInfoMeter`/`Get2DInfoRace` fill what the
  screen shows (speed, revs over the car's own limiter, gear, TT), so their reads give rows that match the screen, units and all.
* **Name a 'time' row only once it moves like time** (24 November): `afterfire_time` ran 1 to about 13 in a 0.2 s flame.
* **A race state can hold on a still screen before its countdown** (WMMT, 24 November): state 1 held 2.8 to 5.3 s with every value
  frozen before the countdown moved. Gate a start on the countdown moving, not on the state alone.
* **"The limiter" to a player is where the car stops pulling** (WMMT, 24 November): she marked the top of 2nd and 3rd (94 to 96%
  of the car's top revs, smooth) as well as the true fuel cut (99%, bouncing, 1st only). Fit the rev limiter effect to her marks.
* **Car contacts can push the other way to walls** in the same force channel (WMMT3DX+, then WMMT6RR): when a rival's position is
  known, use it to tell the two apart.

* **USBPcap's injected descriptors stop at the configuration descriptor** (19 November, from its source): a HID device's
  report descriptor is only in a capture when the device is plugged in during it. Windows' hid.dll knows the layout
  (HidP_* functions), which is the way to read USB PID wheels on the PC.

* **A game that shoves the car at contacts gives their side:** SWDC moves the car sideways 4 to 10 G at every car contact and
  wall hit (from position and heading on the game clock), always away from the side hit; gate out slides, whose own swing
  does the same. Its vibration command's strength and period told verge, solid kerb and braking judder apart.
* **A getter's name doesn't prove the blueprints feed it** (SWDC, 19 November): `GetRevsPerMinute`'s field held 0, 8000 and odd
  values while the engine ran 7,000 to 12,000; `GetKilosPerHour` and `GetShiftPosition` were exact. Check each record field
  against a known value in her first recording.

* **Unreal Engine 4 games name themselves through reflection** (SWDC, 18 November): each class's `Z_Construct_UClass_*`
  builds its properties with the name and offset side by side, and the native functions sit in (name, exec) tables. Read
  those before disassembling 49 MB of code. Blueprint-only classes aren't in the exe: a cheat-table chain into one can go
  through the engine's name-hash map (SWDC's speed2), so look for the C++ library the blueprints write their values to.
* **An array indexed by the game's own number needs an indexed offset** (plugin 0.19.0, `[rel]*size`): check whether the
  record has a field that should equal the number (SWDC's car number at +8) and gate on it (`player_ok`).

* **An open-source emulator can be run here to find a game's values without recordings** (Scud Race, 18 November):
  build the exact source of her exe (its version string names the commit), add a per-frame RAM logger, run it headless
  (Xvfb, Mesa software OpenGL, `xdotool` for keys) and read the HUD off screenshots. An autopilot that steers along the
  computer cars' recorded paths gives clean laps; poke extra time to reach the finish. Ask her for the ROM set, not save
  states, when the emulator is open source.
* **Big-endian guests in a little-endian emulator:** Supermodel keeps PowerPC RAM as host-order 32-bit words, so bytes
  sit at A ^ 3 and halfwords at A ^ 2 (Flycast's SH-4 is little-endian and needs none of this).
* **Arcade clocks can count at a rounded rate:** Scud Race's clocks are frames, divided by 57 on screen though the
  machine runs at 57.524 Hz; check a result screen's time against the frame count before choosing the divisor.
* **Free fall is a clean airborne test:** in the air a game's vertical movement per frame changes by exactly its gravity
  each frame (Scud: 0.00287 m), which a slope over 0.15 s picks out; a game's own "air" flags may be timers.
* **A value that follows the keys can still be something else:** Scud's +2C4 tracked key steering in the emulator but not
  her wheel. Check every input-like row against USB in her first recording.
* **Per-wheel "which piece of road" numbers make a wall-contact side** when nothing flags contact: a wheel against a
  wall is on another strip of the course than the car's middle.
* **A contact can swing a heading-against-travel drift angle** (Initial D 3: 32 degrees against a rail where her real
  drifts peak at 21): cap the drift during a contact at its value just before.
* **Ask the target value of an effect, not only its shape:** Alexis gave Car_drift's top (0.6 to 0.65, to match the other
  Initial D games); fitting the curve's full angle to her hardest drifts took one recording.
* **An object being freed can pass a sanity check for a sample** (Initial D 3's race object read lap 8, clock 0.05 once
  while being cleared): gate on several fields at once, on the size of the clock's step, and test on a recording that
  runs back into the menus.
* **Check which way a steering value turns the car before trusting a description of one moment:** the heading's turn in a
  known left hairpin fixed Initial D 3's sign when her memory of one corner pointed the other way.
* **Values found in save states of one race can sit in memory that moves** (Initial D 3's clocks read rubbish in the
  next two races). An emulated game's pointers are guest addresses (32-bit), so a host pointer chain can't follow them.
* **Don't print whole event tables into the conversation:** summarise in the script and print only what a question needs.
* **A Flycast save state carries a screenshot** (a PNG after its header), so the HUD at the moment of saving needn't be
  written down; and values found in two states of one race can still be heap addresses (the clocks): check where the
  code refers to an address before calling it fixed.
* **A GD-ROM game's rom zip has no game in it** (Initial D 3: BIOS, EEPROMs and the security PIC; the program is on the
  CHD, encrypted). Ask for an emulator save state made in a race instead: it is far smaller and holds the decrypted
  program and the live values together.
* **An emulator update moves its RAM pointer but not the game:** Flycast v2.5 to v2.7 changed only the base offset (one
  global); `ram_probe` showed it at once (empty while the outputs still arrived), and the same instruction pattern
  found the new one in minutes. Keep a plumbing row like it in every emulator profile.
* **An emulator's RAM pointer can be found from the memory map's constants** (Flycast: the one place that adds 0x0C000000,
  0x04000000 and 0x20000000 to the same base), even in a stripped exe with its log strings removed.

* **Replay tests catch edge pulses:** SR3's `checkpoint` fired at GO (the time set from 0) and at the start line (the
  line count -1 to 0); a new fixture with its own checks found both. Give each derived pulse a check on a real recording.
* **A game's own vibration levels can name surfaces:** Initial D Zero shakes at level 5 for ripple strips, 4 for wall
  scrapes, 2 for car contact; a surface sound shared by painted and ripple strips couldn't tell them apart.
* **Check a "limit" field against two cars before using it:** ID0's P+B18 read 10000 for both (the gauge's top).
* **A 64-bit exe of a known engine maps across by class name:** Initial D Zero's RTTI named ID6's classes, and the
  vtable constructors gave every structure; constants (3.6, 0.175) and sound-name strings found the same functions.
  Uninitialised .data (the file's tail) reads 0 from the exe: read it in a recording instead.
* **A state machine's states have no fixed chain** (GRID's StateRaceCountdown sits in a tree keyed by state id): when the
  only home of a value is such an object, ask for a Cheat Engine pointer scan, with the instruction addresses that write
  it so she can confirm the value first.

* **Check a recording's columns before analysing it.** Import never overwrites a game, so a new pack's rows only arrive
  after Delete Game and Import; all three 12 November Sega Rally 3 recordings were made with the old SR3 profile.
* **USB steering settles a steering row's sign** without asking (GRID's `steer_in` against `FFB_steer`, -1 left).
* **"Lap time" fields can be race times:** GRID's car record +30 is the car's own race clock, held at its finish, which
  makes a clean "this car has finished" signal.

* **An exe with RTTI only for its libraries can still name its own classes through log strings** (Sega Rally 3's
  `CSR_PlayerState::Execute - changed to PLAYER_STATE_RACING`): find the code that prints them and the state field is
  beside it. Static arrays of per-car records (SR3's 0x9DBAC8, 0x1F18 each) show up as `imul reg, 0x1F18; add reg, base`.

* **Several processes can share the game's name** (an old game.exe hung on after closing; game.exe is a common name):
  two BG4 recordings read the wrong one (all zeros; frozen). Plugin 0.18.1 opens the newest. If every row reads 0 or
  never changes while the game runs, suspect this first.
* **Pauses and attract modes:** a paused game holds every value (BG4: 26 s and 14 s), and a race flag can stay on in the
  menus after the attract demo is interrupted (BG4 in_race), or the demo can run the real race code (Mario Kart). Gate
  racing on something that moves (the race clock) and on the camera or state, not only the game's own flag.
* **A plausible name can be wrong:** BG4's wall bit 2 looked like rough ground in one recording (she described rougher
  road) but matched the game's nitro timer exactly in another. Two independent sources settle it.
* **HUD warnings may come from course data, not the car:** Brake! wasn't the car's brake-assist flag the HUD code
  pointed to; her description of where it appears (under Extended Time!, above the curve markers) led to the car
  navigation task. Ask her what a warning looks like and where.
* **Ask which course and cup with every recording.** Mario Kart's surface codes are kinds shared by different-looking
  surfaces, and she once named the wrong course; the code timeline per lap shows quickly whether two recordings are the
  same course.
* **A latch taken on the trigger sample can already hold the change:** Mario Kart's hit side compared the slide with
  its value as the shake started, but the knock lands on the same samples; take the baseline from before (an `avg` over
  the window before the trigger), and leave out cases where the baseline itself is moving (drifts unwinding).
* **Check what an FFB plugin "force" really is:** Mario Kart USA's is the sine of the slide angle, so it doubles as a
  drift angle. Versions of one game keep the same structures at moved addresses; find a shared function (the engine-sound
  feed) and the rest maps across quickly.
* **One-frame triggers** (the navigation's sign flags) need holding with `maxw`, and fixtures for them keep every sample.
* **A drift angle where the game has no slip value:** the car's heading vector against the slope of its position
  (BG4: position +100/+108, heading +D0/+D8). Check the vector is a unit vector that lines up with travel when driving
  straight before trusting it.

* **BudgieLoader games are Linux programs and may keep their names.** WMMT3DX+'s `main` had 61,106 symbols; read the
  game's own variables at their fixed addresses (Module blank) before trusting cheat-table chains into BudgieLoader.exe,
  which can be copies (WMMT3's was the HUD meter's) and move with TeknoParrot updates. Worth trying on OutRun 2, Initial D
  4 and 5, R-Tuned, Sega Race TV and Cruis'n Blast (`elf/elfsyms.py`).
* **Some BudgieLoader games aren't stripped at all** (OutRun 2's `jennifer`): full names, so cheat-table addresses can be
  named in seconds, and they often turn out to be HUD flags or other cars' fields rather than what their names suggest.
* **A freed object's pointer may stay set** (WMMT3's `CSeq::End`): gate reads on a flag the game clears, not the pointer.
* **MasterRaver's "GTimer1" was the time left in WMMT3DX+** (`yt::CState::fTDec_Rest`), not a race clock. WMMT6RR's and
  6RR+'s GTimer1 sit where his trainer keeps 5DX+'s time left, so since 23 November they are `time_left` (6RR's confirmed
  from its race DLL and her race, 24 November).

* **A game's own race state can flick on outside a race** (WMMT3's story movie sets state 1 for 0.2 s with the countdown
  held at 4): gate on the state and on a clock that moves.
* **TeknoParrot's slot values can mean different things by event**: WMMT3's slot 9 gives walls 63 (+ right) and car hits
  59 with the opposite sign. A threshold set on walls missed every car hit live; the game's own contact flag caught them.
* **A dial can be scaled away from the engine**: WMMT3's needle tops out at the 8k mark of a 9k dial, with the engine at
  10k. Ask for dial readings at given moments before choosing which revs to use.
* **USB capture is ground truth for hit sides**: with it on, the FFB plugin's push gives each hit's side, so raw game
  values recorded alongside (OutRun 2's contact words and side code) can be matched in one recording. Read new raw rows
  through `valid()` in formulas, or older fixtures without them read NaN as true.
* **Fixtures in the game's units** let new rows be tested on recordings made with older formulas: convert each recorded
  row back through its formula (see `Wmmt3GameTests`, `Or2GameTests`).

* **A "static" Cheat Engine base can be heap.** GRID's `B1B100` and friends are in memory no code refers to (the game's
  own arenas, laid out the same each run), so the exe can't confirm them; read the code from the object outwards
  instead (the dial's own update named every field). Codemasters' commentary facts (name strings with getters) are a
  quick map of where a game keeps race values.

* **Look at the recorded outputs, not just a replay.** The stuck windows only showed in what the plugin recorded live
  (hit 1 with no events, accel_g flat); replaying the raw reads looked fine. Compare the two when something reads odd.
* **Names from sound tables are guesses.** ID6's "drain" bits were the gutter; a recording settles it.

* **Check a port's other uses before patching it.** The old `TPT_LAMP_PATCH` moved the byte instructions at
  0x01C0001E, which in STCC and Sega Rally were the controls read (write 0, then read 8 bytes), not lamps. Sega
  Rally's controls froze; the real lamp write was a 16-bit store the patch never touched. Disassemble the code around
  any port access first (`claude/tools/i960.py <program.bin> <from>-<to>` decodes i960 code).
* **The program ROM:** 16-bit interleave of the two maincpu ROMs (offsets 0 and 2). Absolute addresses show up as
  MEMB instructions with mode 0xC and the address in the next word; a scan for those finds every fixed variable.
* **The RAM logger's samples are end-of-frame; TP Telemetry reads mid-frame.** A timer that read cleanly in the log
  (Sega Rally's checkpoint countdown) was caught at a stray value by the plugin and stuck on. Check new rows in a TP
  Telemetry recording before trusting them, and prefer values that don't change mid-frame (the time left).
* **A value that "goes to 0" may only hold.** Sega Rally's hit strength keeps its last value; detect the change.
* **Game clocks:** Daytona counts 64 frames to the second, Sega Rally 60, STCC uses float seconds.
* **Her marks land just after the event**, and she can read values off video to the frame. When a value can't be
  pinned, give her a timestamp from her recording and ask what's on screen (the tunnel surface was found that way).
* **Old claims get disproved; say so plainly** (the STCC lamp-instruction claim was wrong).
* **Ask for her working files first.** Her STCC leader lamp came from a special OutputBlaster build; disassembling it
  (`push 0x174cf0` in its loop) found the lamp source in minutes, after a day of searching game RAM. Emulator-side
  latches (exe+174CF0, exe+174CF4, exe+17285B) are often simpler than the game's own variables.

## Waiting on Alexis / next likely asks

**Initial D 3 Reimagined (PCID3R, 26 December):** nothing asked. GRID's new start (the driver's view, 27 December): she'll test it later. No more recordings needed; not seen by her: Shomaru's surface 57 (taken as gravel, 0.8), Tsuchisaka's oil, linked play. **Update 1.00 (28 December):** Story's start (the view changes at the 3, her video), its walls and after its finish checked (15:49 to 15:55); not seen: a mission with a rival, Four Passes' change of road.

**Model 2 starts (19 December; `claude/TPTelemetry-History-20261219.md`):** done from her recordings (14:17 to 14:28); rolling
starts keep their effects (STCC's and Daytona's, her answer 14:55). Waiting: how the grid revs feel. **Wrong way:** she turned
round in all three to show the warning, but no row reads it; asked for a `tptram.lua` RAM log of each (`m2ramscan.py` /
`tram_trace.py`), marking when the warning comes up and goes, to find it and feed Lamp_warning. **GO-only games** (list under
Common values, Countdown): a recording of a start from each when she gets to them. **Mario Kart USA attract demo:** a
recording of the attract mode with a demo race, to confirm `real_race`.

**Drift too rough (7 December; `claude/TPTelemetry-History-20261207.md`):** "still too rough... like a series of staccato
hits/pops". Found in her IDTA-1 drifts: contacts zero the drift for 0.5 s (IDTA, IDTAS5, FLYINITD3, SWDC), the grip loss noise
plays at half in every drift where a game's grip loss is its drift, and the fade's 0.1 s time constant turns any jump into a
thump. **Done in 0.26.0 (10:28, her choice):** the hold through hits, a rounded fade (0.3 s in, not the 0.4 s offered: 0.4
lowered two of her rated SWDC slides; 0.6 s out), grip loss a quarter while drifting. Her IDTA drifts now smooth, peaks unchanged.
Waiting: how it feels; next if needed, the hum (30 Hz or a slow swell, in `SimHubProfiles`). **12:33, still lumpy:**
0.27.0 takes the grip loss out while drifting (`DriftGripShare` 0). Waiting again; the hum is next.

**Pedal shakers (6 December, plugin 0.25.0; `claude/TPTelemetry-History-20261206.md`):** her rig is three bass shakers (seat,
gas pedal, brake pedal) on two sound outputs. SimHub's channel map groups effects (every seat effect in one Custom Effect group,
rows by position; one group per pedal output) and its per-effect gain is per group, so she asked for every effect on the pedals:
each pedal now has its own effects plus Mono copies of the seat's, at seat strengths, all on; strengths per effect on the
Effects Profile tab. Waiting: how they feel; which to switch off or lower by default. 7 December: every category has every effect (the seat motors got
the five they lacked); her wish. Her shaker output was the Windows default.

**Leader lamps (1 December, 10:30 and 10:45; her request):** every capture-tested game with a race position now has Lamp_leader:
19 had it; added IDTA (and IDTAS5, unchecked), SWDC, WMMT5DXP, WMMT6RR (and WMMT6RRP, a guess), each made from the place,
lit in first and held past the line until the race ends, lit alone in a solo run. **MAMEOUTRUN** has no race position (a run
against the clock): no leader lamp to make. How each game's leader lamp behaves after the line differs between the older ones
(many follow `in_race` and go off at the line); not looked at.

**Initial D Zero v2.30 (ID0V230): answered and done for now** (1 December 2026, 10:05; `claude/ID0V230-capture-20261201.md`).
If she returns: grass, oil, a versus race, how the 0.5/0.3 strips, Car_airborne and Car_landed feel. Captures become fixtures with
`tools/id0/capfixture.py`.

**To do (Alexis, 30 November 2026, 12:29):**
1. ~~Initial D 6's exe~~: done 30 November, afternoon (`claude/ID6-exe-20261130.md`); waiting on her captures (below, ID6).
2. ~~Off-road and verges for Scud Race and Daytona 2 PE~~: done 1 December, 11:40, from the emulator; checked 14:10 in her four
   captures; her answers in at 15:50 (verges note). **Settled 17:05:** Daytona's kerb top, apron and run-off stay at 0.8; grass
   not felt yet (no shakers on her test set-up), left as it is until she comes back to tune (how Car_off_road, the pit lane's
   0.2 and Daytona's kerbs feel on shakers). Earlier notes on this item:
   **Not wanted:** Sega Rally 3 (rally, hard track sides: wall impacts and car hits are enough; change nothing) and the three WMMTs
   (hard sides; WMMT5DX+'s banked and grass verges already come through as the game's rumble strip force, the gentle ones in
   nothing). VR's verges done (14:15, from her VR-4 and VR-5). Scud's grass verge reads as the wall on the other side: `wall_contact` compares each wheel's road-strip
   number with the car's middle, and on the verge the middle sits in the verge's own strip lane (strip + about 716 on Beginner
   night), so the wheels on the road read as off the strip. The lane numbers could give the verge once each course's layout is
   known: ask for a recording per course noting verges by side and TT. Also the unchecked wheel orders for the off-road side
   (Flycast Initial D 3, GTI Club, Model 2 STCC, Daytona, Sega Rally; ID6's was checked 30 November, ID0's agreed with the wall flags in her captures of 1 December).


* **MAME games (30 November, 10:10: F1-3's verges, OutRun-4's brake lamp and OutRunners-5's five tram hits all matched; the blank recordings put down to the helper staying on an old process, fixed in 0.24.0). VR surfaces: 4 grass, 8 sand (her call, 14:28). Done 12:29: no repeated effects, positions in the 1-on-1 games, F1 hits from the speed. F1-6 TT 0:50.27 was a real hit (her answer, 13:02): four of five caught; the right-side hit at TT 0:07.40 is missed (she lifted off); whether OutRunners-5 had any hit beyond the five; how the F1 verges and grid limiter feel.** 28 November: her recordings and answers in; see the MAME note's 28 and 30 November sections. 13:01: VR revs and gear and OutRunners hits found; candidate rows (`cand_`) recorded for F1 verges and sparks and OutRunners verges: match them against her next captures' times. Still: OutRun hit side, the brake lamp (she'll brake), F1's shift light revs (ask her). Then as before: a first recording of each with these profiles (attract mode, a race from the start
  to the finish or time up; say the course, car and gearbox). `ram_probe` first (OutRun 8, OutRunners 6, VR 11, F1 7): blank means her mame.exe
  differs from the one sent (MD5 3c13ea10...). Then: OutRun traffic hits and how Car_off_road, the squeal and the made-up shaker feel
  (Moving cabinet); the race states for OutRunners and F1 Super Lap, OutRunners' position, F1's Lamp_leader in a race she leads; gear and revs for VR and OutRunners in a manual car.

* **IDTA (27 November, 11:35, nothing asked):** if she runs more: other courses' ground codes; whether the place on screen
  ever disagrees with Car_position; how contacts, rubs, surfaces, drops and drift feel. Then: the characters (ザシ/ドン) from `ir_hitflags`/`ir_hitdir_*`
  in her next race with contacts; how contacts, rubs, the verge, the stripes, drops and drift feel. Give opponents' distances (`car1_dist` to `car3_dist`) with each capture time in a race.
* **IDTAS5 (27 November, afternoon):** she can't run it; if she or anyone gets it running, a first recording (attract mode, menus,
  a race from the countdown to the results; car, course, mode) settles `car_ok`, `race_state`, `ir_side`, `kmh` and the force
  first. Open: possession by the PlayerController, the force packet's half of the pair, the cheat-table chains, new courses'
  ground codes, and everything tuned on v2.31.
* **WMMT5DX+ and 6RR (24 November, settled):** if she returns: how the start fade and the 94% limiter feel; a contact with a rival
  on her right (should read right after the turn-round); a 5DX+ race with contact; a car with another `rev_limit`. 6RR+: a
  first recording (`in_race`, the guessed `race_state`, `rpm_engine`, `rev_limit`), and its exe and DLL.
* **Start fade (plugin 0.23.0, 24 November):** her wish for every game; waiting: how it feels (0.5 s; `StartFadeSeconds`).

* **Drift (23 November, done from her answers at 13:10):** "buttery smooth, like sliding": Car_drift fades in and out
  (`DriftFadeSeconds` 0.3), TP - Drift 36 Hz rear only (shakers and motors), Car_grip_loss halved while drifting in
  every game (`DriftGripShare`, `DriftGripFullAt`; her 14:52 answer extended it to the games whose grip loss is their
  drift). Waiting: how it feels.
* **Road (speed):** her 13:10 answer: some texture, half as rough as the first version: 45 Hz, 30%, white noise 5 (was
  10). SimHub's white noise number isn't documented; if it feels wrong, try that number in SimHub by hand.
* **GTI Club start (done 15:30):** Car_in_race only the last 4 s before GO (her wish: the in-car view), timed from the
  Start lamp's first blink in race state 0 (6.7 s before GO in both recordings); Car_rpm = `rpm_tacho`. Waiting: how it
  feels; if a course or mode times the lamps differently, a recording of that start.
* **Main volume (23 November):** our profile matches SimHub's own export field for field, so the likely cause is the sound
  card in volume-control mode. She was asked to try one of SimHub's own effects and the card's sound gain mode
  (SimHub_Effects.md, "If the main volume does nothing"); if it still fails, her exported profile and a screenshot.
* **Countdown (23 November):** revs on
  the grid in Initial D 3 and the others; recordings of a start for the games still GO-only.
* **Docs column (19 November):** my offer of a "from a row / made by the plugin" column in the three Common docs; no answer.

* Wheel captures (0.21.0, 19 November): a test pattern capture and log from any Thrustmaster, Fanatec, Moza or newer
  Logitech owner, to check each decoder and its sign; her own G25 can also try Record Test Pattern once, to check the
  tool against the decoder that is known to be right.

* Common dashboard and lamps (plugin 0.20.0, 19 November): her first dashboard or LED set-up on them. Likely asks: units
  for Crazy Taxi, D1GP, Storm Racer G and the Flycast driving simulator (a run to top speed with the speedo noted);
  Mario Kart USA's steering sign; which Battle Gear lamp is Hazard; Initial D 3's `lamp0` to `lamp7`.

* SWDC: wrapped up 19 November (no more recordings planned). If she comes back to it: how contacts, drift and the verge
  feel on the rig; kerbs on other courses (the GT500 course's send no vibration). Ask by TT (m:ss.hh, `race_secs`).
* Daytona USA 2 Power Edition (SMDAYTO2PE): the rev counter is found (19:10). Her answers are in; she is moving to a
  new chat. Next: how the
  profile feels on the rig (Car_drift, hits); a slower drift if speed seems to matter. Questions by recording, lap and lap
  time (she prefers "lap 3, 0:41.25"), else TT.
* Scud Race: the verge done 1 December from the emulator; waiting on her captures (above).

* Initial D 3 (Flycast): moved to Flycast v2.7-1 on 19 November (`FLY_RAM` 29D0C10, from her new exe; her 12:39 recording
  with the old pointer read nothing). Waiting: a recording with the new profile, to see `ram_probe` steady at 3509307139.
  For any later build: the pointer to mem_b.data next to the set-up code (end of `claude/FLYINITD3-flycast-20261117.md`),
  then `FLY_RAM` in `moregames.py`; the other rows follow. Other open items under Where each game stands.
* GTI Club: a second recording to check `time_left` and `checkpoint` (the race display copy). 198.84 s stays a
  wall (she wasn't sure: LHS wall or LHS kerb ride; no wheel read kerb, 11 km/h lost).
* ID6: strips, verges, pause, steering settled (30 November, 20:10); she moved on to Initial D Zero. If she returns: how the
  50%/30% strips, grass 1 and verges 0.8, and the steering-made Car_cornering feel; other courses'
  surface codes (grass, 0x19/0x39, not seen on Myogi); `lap_time` on a lap course with checkpoints; a versus race (`game_mode`
  4 to 6). Ask by RT and lap time (TT on a run to the goal). Also: her
  answer on 15:43 mark 7; how the speed-weighted drift feels; the 26.87 s car hit in the
  first recording (nothing in any value). Still unchecked: other cars' limiters, time attack and VS (slot 1), landings, joints and
  rumble strips (none on the prologue course).
* BG4JP: how long Brake! stays on screen (held 1.5 s); the curve codes not yet seen (a slight right, other snakes);
  wall bit 4; car_flags bits; other cars' limiters (Max revs 8000 suits the Citroen; the Golf's is 7500, tuned cars 9000).
* Mario Karts: drift meter stage and LED colour digits still need finding in the exe (or a recording with the meter's
  stages and lamp colours noted). New courses: ask her to name any new surface codes (the `terrain` note lists the known
  ones); `off_road` is set per code.
* Finish line: a recording through the finish to the results for Model 2 Daytona, to end Car_in_race at the line
  (WMMT3DX+'s and OutRun 2's were confirmed on 11 November; Sega Rally 3's is now from its exe, to confirm).
* Initial D Zero v2.30: checked in three recordings (16 November) and six captures (1 December); see the top of this section. Also, when she has time: grass, drains or oil if a course has them; how Car_cornering and
  the made-up lamps feel.
* Sega Rally 3: nothing asked and unanswered. A race in game mode 6 (if it exists in her setup) would check `rt` there.
* GRID: parked (see Where each game stands for the three open items).
* OutRun 2: nothing asked and unanswered. Open (end of `claude/OUTRUN2SP-capture-20261112.md`): Car_drift targets by
  feel; SHIFT UP; observer 64; per-car redline light only if 8,270 feels off on a car.
* WMMT3DX+: a recording with the new profile when convenient (countdown gate, crests, car hits live); the crest level
  and Car_drift by feel. Still to see: checkpoints in a mode with extra time; zebra strips.
* Older open items from the 4 November reference still stand (GRID in-race value, per-car limiters, SWDC speed1/gear1,
  licence before release). MasterRaver's WMMT6RR outputs came as his trainer (23 November).
