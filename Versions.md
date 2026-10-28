# Versions: PC, PS2, GameCube, Xbox

Madagascar (2005) came out on PC, PS2, GameCube and Xbox. The PC version was compared with copies of the other three.

## Summary

- **The PC game is the Xbox game with a new program.** All 17 Xbox level files are byte-identical to the PC ones: models, textures, scripts, per-level sound dictionaries. Beenox kept the Xbox content and replaced the code.
- The PS2 and GameCube levels are the same data: same entities, models and animations, small differences (checked in detail for Banquet only).
- Nothing important is missing from the PC program. Every script operation, member, type and behaviour class of the Xbox build exists on PC, and so does every one of the PS2 build.
- One real PC difference: the consoles have an attract mode (a long idle video at the title screen); the PC does not play it.

## Versions studied

| Platform | Details |
|---|---|
| PC | retail install ("v2"), exe built April 2005 with Visual C++ .NET 2003 |
| PS2 | two US discs (`SLUS_210.15`, version 1.01, dated March and May 2005; programs differ in a few bytes of Sony library code); Japanese disc (`SLPS_204.26`, version 1.03); European and UK demo discs |
| GameCube | US (Revision 1), UK, European (French/German), Japanese |
| Xbox | one US disc |

## PC and Xbox

- Same level files, same text dictionaries. The PC text is the Xbox text and still contains the Xbox authoring path, "Dashboard" and "Xbox" messages.
- Audio: Xbox keeps 16-bit PCM, PC uses IMA ADPCM; decoded, they match closely. Xbox speech has 412 segments in the Banquet file, PC has 417; the PC-only extras are five Gloria "Pepper" lines. (checked for Banquet only)
- **The Xbox executable is an unoptimised build** that kept diagnostic text the PC build dropped: camera, model and animation dumps, "ACTOR fell out of the level!", "Collision overflow", "max voices exceeded", and a build stamp of March 21, 2005. PC was built April 11, 2005, three weeks later. Debug aids, no gameplay difference.
- Xbox script "sentence labels" ("until within", "allow script") exist only on Xbox. Probably editor metadata the PC build left out; the level files carry no such words, so no behaviour is missing.
- **Attract mode.** Xbox plays a long demo video (about 91 seconds) after the logos and shows an "Attract Mode Indicator" sprite. PC plays a fixed set of short clips and has no demo video; the title level still has the indicator sprite and a script line "If in Demo mode, remove myself", unused on PC.
- Videos: the consoles' six videos are identical on Xbox and GameCube. PC has the same logos and intro, a different credits video (208 s against 227 s) and one short clip with no console equivalent.

## PC and PS2

- PS2 level files are gzip-compressed streams in the same format. PS2 Banquet has 2,843 chunks against 2,841 on PC; script data differs slightly (King of New York scripts: 826,968 vs 828,607 bytes).
- Platform code is chosen by the script value `Hardware Target` (0 PS2, 1 Xbox, 2 GameCube). Scripts are shared, so a lot of console-only code (memory-card screens, "do not turn off your console") is dead on PC. One script comment warns that a line "affects the PS2 differently from the PC".
- The PS2 program keeps the names of its 544 C++ classes (from the compiler's type information) although function names are stripped. They gave the PC classes their original names, including the whole script engine (429 script classes).
- In the shared codebase but not on PS2/GameCube: a Xbox controller class, environment-map and replicator effects, a radar renderer.
- On PS2/GameCube but not Xbox/PC: two script flags, `weapon immunity` and `weapon target`, which no PC level uses (unused console scaffolding).
- The Japanese PS2 disc adds two controller members (accept and cancel button) for the Japanese button swap.
- **PS2 demo discs (European, UK):** a different build from retail (slightly different code, identical class list). Its Beach level is an earlier export: most assets have new identifiers in retail, seven scripts are older revisions. The demo's lemur-throw script chooses the "press Circle" prompt at run time from the hardware value; retail has one sound.

## PC and GameCube

- Same models, animations, levels. GameCube textures are smaller (GX formats; 2.7 MB against 4.1 MB for Banquet). Level files use big-endian data for entity attributes.
- The four regions differ in language data (voices, loading pictures) and a few kilobytes of code. The European disc has 105 files, the others 73 to 75.
- Audio uses the same container with a big-endian header and probably the console's own 4-bit codec; the Xbox audio remains the best source.
- The global level file lists a `CDebugTools` class; the PS2 equivalent is a PS2 controller class. Debug tooling in the console builds, names only.

## Region differences

US/UK versions share file names; regional differences are language data only. The Japanese builds differ in the confirm/cancel buttons.

## Not found

- Symbol files, map files or debug builds of the game on any disc.
- Gameplay content on a console that is missing on PC (apart from the attract mode).
- A second build with developer symbols is not publicly known.

## Open

- Other levels were compared only lightly; the detailed GameCube and PS2 comparisons used Banquet.
- GameCube audio codec not decoded.
- Difficulty, timing and minigame tuning on the consoles not measured.
