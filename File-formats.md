# File formats

Checked against the retail PC install. Our tools read all of these and write most back byte for byte, which is the check that a format is understood. Structure only, no game data.

## Folder layout (PC)

- `Game/Game.exe`: the program
- `Game/Levels/*.stream`: 17 level files (15 levels, `global`, `title`)
- `Game/Streams/Music/*MU.rws`, `Game/Streams/US/*US.rws`: music and speech
- `Game/BGM/*.krn`: videos (below)
- `Game/Data/`: small data files (`StringId.bin`, `mdgdict.bnx`, a DirectSound effects file)
- Saves: `Documents/Activision/Madagascar/Save/SaveGames.mem` (Windows); `~/Library/Application Support/Activision/Madagascar` for Zoosters on macOS

## Level streams (`Levels/*.stream`)

A RenderWare Studio game-database stream: a flat list of RenderWare chunks, no index. Our reader rewrites all 17 files byte for byte.

Chunks that matter:

- **Class table (0x71C).** Once per file: how many entities each behaviour class has (`CProtoActor`, `SpriteObject`, ...).
- **Asset (0x716).** A name, a GUID, a type string, the original build path of the asset on the developers' machine, a dependency string, flags, and the payload (itself a RenderWare chunk), padded with the letter `X`.
- **Entity (0x704).** A behaviour class name, a GUID, and attribute sections per handler class. Each holds numbered commands with raw data (RenderWare Studio attribute packets). This links an object in the world to its script.

Asset types: texture dictionaries, models (clumps), world geometry (BSP), skeletal animations, audio wave dictionaries, 2D fonts, text-string dictionaries, key-frame sets, plain text, scripts.

Facts:

- Textures are **Xbox native textures** (swizzled), not PC ones. The PC level files are the Xbox ones: all 17 Xbox level files are byte-identical to the PC ones. Beenox changed the code, not the content. See [Versions](Versions).
- Each level has one text dictionary (NUL-separated strings, mostly empty). Sprites point into it by index.
- PS2 levels are the same format after gzip decompression. GameCube levels use the same chunks with a big-endian payload.

## TFB Script (`.AI`)

Toys for Bob's behaviour language. Scripts are compiled to a tree of operation nodes and stored as assets in the level streams. The PC game has 1,147 scripts and 359,802 nodes; all decode.

- A script: a type name, a count of object slots, three symbol tables (op names, identifiers, self/locals), a node count, the nodes.
- Node: a one-byte op, a 32-bit flags word, a length, operand bytes.
- Op `0xFF` starts a section. The first three are PRESCRIPT, STARTUP and SHUTDOWN. Every later section is one behaviour (a state of the script's state machine).
- Flag `0x40` marks a node **skipped**: it never runs, in practice a line the designers disabled. Source of most of [Cut content](Cut-content).
- The flags word divided by 2048 is the number of nodes in the subtree, in all scripts (nests correctly everywhere; the meaning is inferred and fits every sample).
- 36 kinds of op. Operands are references to typed objects (actor, sprite, sound, camera, user variable, set, position, value) plus a member of that object (`tint color`, `altitude`, `facing`, ...), or constants and simple arithmetic.
- The op class names are the originals: they match the class names stored in the PS2 version.
- Unknown: the meaning of some low flag bits and of a "selector" part of references.

## Saves (`SaveGames.mem`)

A raw memory image: no header, magic number or version.

- **8,400 bytes** = 4 slots of 2,100 bytes. The only whole-file check is the size.
- Slot: a 44-byte header, then 2,056 data bytes. Header: data size, state (8 = used), number of entries (70), a language field, percent and game time, a **checksum**, the level name (12 characters, e.g. `kingofny.st`), one leftover memory pointer (never read back; write zero).
- **Checksum.** Per slot, over its 2,056 data bytes: start at 0x55555555; for each byte, XOR in the byte as a signed value, then rotate left by one bit. None for the file as a whole.
- **Data.** 70 saved script variables, always in the same order. Each is a key (a CRC-32 of the lower-case variable name and type, without the final inversion) and a value. Integers are stored with the top bit set, so only 0 to 2,147,483,647 survive (negative values lose their sign); floats are stored as they are. One entry is a 1,500-byte bit array of "removed/collected" flags for all level objects.
- A bad checksum or size shows "The Madagascar saved game appears to be damaged..." and offers to delete it. A wrong entry count still loads.

Saved: audio and vibration settings, next level, play time, lives, coins, mini totems and health containers, checkpoint index and furthest checkpoint, furthest unlocked level, the Zoovenir shop bit field (and a bit field of items switched off), best scores, per-level coins and rings, six minigame high scores, collection flags. Not saved: which character you play, health, other per-level progress. The level scripts work out character and section from the checkpoint index.

Surprises:

- Entries `Section01` to `Section10` `_Gathered` appear twice. They are **not hidden items**: the first ten are the ten **statue pieces** of Back to the Beach, the second ten the ten **dishes** of the Jungle Banquet.
- One key has a **trailing space** (`Section06_MushroomChain_Gathered `); the scripts spell it the same way.
- `destruction_street` is set when 30 vehicles are smashed in the Street chase. Only the pause-menu checklist reads it.
- Level numbers: 0 King of New York, 1 Escape, 2 Street, 3 Mutiny, 4 Jungle, 5 Rave, 6 Lemurs, 7 Banquet, 8 Coming of Age, 9 Beach, 10 Rescue, 11 Battle, 12 Shuffleboard, 13 Golf, 14 Map, 15 Title. 16 is the New Game request, 17 the Zoovenir shop (reached through the map).
- Editing a slot (edit the level and the checkpoint, fix the checksum) starts that level at that checkpoint. Level 0 with checkpoint 2 starts King of New York in Alex's section; level 14 with furthest unlocked 14 opens the map with every level open.

## Audio

RenderWare Audio containers.

- **Sound effects:** in each level stream as a wave dictionary, 16-bit PCM, mostly mono, 8,000 to 44,100 Hz (1,391 waves overall). The asset is named `WavDictXBOX` even on PC.
- **Music** (`MU`) and **speech** (`US`, English; none for the title): separate `.rws` files, IMA ADPCM, mono, about 22 kHz. Each holds many named segments (3,043 in all).
- Same material as the Xbox, which stores 16-bit PCM; decoded, the two match closely.
- Dictionary headers are raw memory images, including leftover bytes from the exporting tool (even fragments of a generated C header). The tools keep those bytes, which is why files rebuild exactly.
- Scripts name sounds (`CTFBSound` objects); each name resolves to a wave in the level dictionary or to a stream segment. Names nothing uses: [Cut content](Cut-content).

## Videos (`BGM/*.krn`)

**Bink 1 videos** (header `BIKi`) despite the folder and extension. The exe loads them by these names.

| File | Content |
|---|---|
| `01.krn` | credits (PC-specific encode, shorter than the console credits) |
| `02.krn` | Activision logo |
| `03.krn` | DreamWorks logo |
| `04.krn` | Toys for Bob logo |
| `05.krn` | short clip with no console counterpart (4.8 s), looped at start-up |
| `06.krn` | story intro after New Game |

Zoosters plays the intro and credits; the logos are skipped. The consoles also have a long attract-mode video, dropped on PC (see [Versions](Versions)).

## Text

- Each level's text is the `TextStringDict` asset. The PC-specific `mdgdict.bnx` is plain text with 40 `ID=text` lines that replace Xbox messages; `StringId.bin` maps level text ids to those replacements.
- No subtitle text.

## The Map level (level 14)

The overview map (where you pick the next level) is a real level stream, `map.stream`, with its own scripts. The map player script decides which level dots are open: a level can be chosen when its number is not above the furthest unlocked level; picking exactly the furthest one resumes at the furthest checkpoint, an earlier one starts at checkpoint 0. The stream also contains the **Zoovenir shop** (reached from the pause menu's "Quit to Zoovenir shop") and the shop's cheat code script (see [Cheats and debug](Cheats-and-debug)). Its actor names skip level numbers 14, 16 and 17 and call the shop "Level_15_Shop": probably numbering left over from an earlier build.

## Tools

Our tools list, extract, check and rebuild level streams, disassemble TFB scripts, dump and edit saves, and extract audio to WAV. Release undecided; this page is the spec they implement.
