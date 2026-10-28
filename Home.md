# Zoosters

**Zoosters** is an open-source native port of *DreamWorks Madagascar* (2005, PC; developed by Toys for Bob, published by Activision, PC conversion by Beenox). It runs on current systems without the old Windows-only exe: Windows, macOS and Linux.

No store sells the game. Zoosters includes **no** game data. You need your own copy of the retail PC game and point Zoosters at its `Game` folder.

## Features

- Widescreen and ultrawide: Hor+ camera, HUD anchored to the screen edges ([Widescreen](Widescreen))
- Bug fixes ([Bug fixes](Bug-fixes))
- 64-bit (x86-64; Apple Silicon on the Mac)
- Native macOS `.app` (SDL3 for window and input, OpenAL Soft for sound). Saves, settings and log: `~/Library/Application Support/Activision/Madagascar`
- Controllers via SDL: Xbox, PlayStation, Switch Pro and most other pads, mapped automatically, rumble included (layout follows the PS2 pad)
- Options screen in the pause menu replaces the launcher: music, effects, vibration, shadows, draw distance. Music, effects, shadows and draw distance apply live. Resolution and window mode in the options too; key bindings planned.
- Mouse look on by default (the original had it off unless the launcher set it)
- Debug overlay in a separate developer build ([Cheats and debug](Cheats-and-debug))
- Game logic is a clean re-implementation checked against the original program: physics, scripts and levels behave like the 2005 game

## Build tiers

Each tier includes the one before.

| Tier | Contents |
|---|---|
| vanilla | Original behaviour plus what is needed to run on a current system (windowed instead of exclusive full screen, mouse input, crash guards). For comparisons and replays. |
| fixes | vanilla plus bug fixes (crashes, hazards, logic errors). |
| qol | fixes plus widescreen/ultrawide, desktop resolution by default, in-game options, mouse look, settings in `settings.ini` instead of the registry. The build for players. |

## Pages

- [Widescreen](Widescreen): Hor+ and ultrawide, with screenshots
- [Widescreen cut-scenes](Widescreen-cut-scenes): every level's intro at 16:9
- [Bug fixes](Bug-fixes): original-game problems found and fixed
- [Cut content](Cut-content): unused and leftover levels, items, scripts, audio, text
- [Cheats and debug](Cheats-and-debug): original cheats and debug code; the port's debug overlay
- [File formats](File-formats): level streams, TFB Script, saves, audio, videos, the map level
- [Versions](Versions): PC vs PS2, GameCube, Xbox

## Background

- Engine: RenderWare 3.6 with the RenderWare Studio game framework (Direct3D 8 on PC)
- Gameplay: "TFB Script", a bytecode language by Toys for Bob; 1,147 scripts in 17 level streams on PC
- PC exe: compiled April 2005 with Visual C++ .NET 2003
- Port rendering: librw, an open-source RenderWare reimplementation

The facts on these pages come from the research behind Zoosters: disassembly, file-format work, comparison with the console versions.
