# Cut content and leftovers

Read from the retail "v2" install, not play-tested, unless stated.

## How it was found

- **Scripts.** All 1,147 compiled scripts (see [File formats](File-formats)) turned back into readable listings with our tools. A line marked "skipped" by the designers never runs. Dead code, comments, prints and behaviour names are readable that way.
- **Audio.** Names of every sound segment in the speech and music files compared with the sounds the level scripts mention.
- **Text and exe.** Text dictionaries in the level files and readable strings in the exe.
- **Caveat.** A script in a level file may not be used in that level, and the C++ code can play sounds or read variables no script mentions. "Unused" means "no script uses it". The scripts are the console scripts reused for PC, so much of what looks cut is console code that is dead on PC.

No unused item was listened to; identifications that depend on sound are guesses.

## Zoovenir shop

Sells things for coins; stored in a bit field (31 usable bits).

- **Cut items:** *Echo Chamber*, *Tranquilized* and *Golf: Crazy Ball* have slots but are hidden; comments say "temporarily disabled" and "not implemented". The game sets "player has" flags for them in every level, but no script reads them. (The Cutting Room Floor says every level checks them; the scripts do not.)
- **Removed:** *Extra Life* ("permanently removed from the shop"). Extra Health is sold, with unused comment steps for 30/40/50/60/70 coins.
- **Leftover menus:** the shop script mentions "Buy Cheats Menu", "Buy Apparel, Cheats, Minigames Menus" and an old all-apparel menu. The shop once had a cheats menu; its content is gone. A "Buy powerups" tab sprite is unreferenced, probably a dropped tab.
- A hidden stray `ID_TranqDart` is read in Melman's player script and written by nothing, probably from the tranquilizer-dart feature.

## Features disabled in the scripts

Dead code even in a hypothetical debug build.

- **Dual-analog "tank" controls** in King of New York (about 107 skipped nodes).
- **Marty "Loco Weed Frenzy":** 5-second random-direction run that bounces off walls and flings other animals. Its only entry is a skipped test; no loco-weed object exists, probably a pickup.
- **Penalty fossa catch-up** in Save the Lemurs: extra fossa chasers spawn if Alex falls behind.
- **Gloria charging tutorial** and **pigeon-roar prompter** in King of New York; their voice lines are referenced only from skipped code.
- **Mutiny:** a radio-room bridge cutscene and Kowalski's "reporting for duty" routine (a comment says it probably moved to another script); losing a life never counts because that code is skipped.
- **Street intro cutscene 1:** developer comment "may never use it again".
- **Older takes of the ending cutscene** (Final Battle), about 11 behaviours nothing triggers.
- **Roar-detection cones** in older creature code (tortoise, crab, spiders), replaced by simple flags.
- **Gloria's running attack ("STRIKE!").**
- **Whack-a-Mole high-score reward and dance.**
- **Rave "juicy sweet" star sprites** and a **Shuffleboard score-camera tally** (replaced by two newer camera scripts).
- **Minigame title banners** never shown: "Collect six Pearls" (Jungle), "Eliminate Sailors" (Mutiny), the mushroom game's.
- **King of New York penguin fishing variant** (balloon pop, cart).
- **Escape stealth barks:** Kowalski warnings ("be careful"), "caught" lines for Kowalski and Marty.
- **Extra boss-end cutscene chain** in Escape ("It's Over", cart impact), unreferenced.
- **Car horns and brakes near Melman** in the Street chase.
- **Melman fear effect:** the scripts compute a camera-field-of-view distortion when he is scared, but nothing reads it, probably unfinished.
- **Beach arrow hiding** disabled "per Activision test request": a publisher QA request changed gameplay.
- **Possible cut modes:** text for a King of New York "Defend your fort" tank mode with waves, a Street "Defend the Zeppelin" mode ("Air Force", "Crazy Traffic"), and sprites for **Maurice and Julian as Shuffleboard opponents**, which no script uses.
- **Unused goal names** in the shared goals list, matching no shipped objective: "Navigate Wind Part 1/2", "Capture the Radio Room", "Take the Gas Room", "Find the Pineapple", "Lead the Bees", "Protect the Mushrooms", "Bomb the Nests", "Penguin Fishing", "Escort Mort", "Defeat the Foosa Boss 1 / 2".
- **Progress flags written but never read**, e.g. per-statue-piece minigame-complete flags on Beach, `Durian Worm Colonies Destroyed`, `SacWorm_Battle_Complete`. One is read but never written: `PowerstoneIntro_Watched`, which gates the Final Battle powerstone intro.
- **Level slots:** only three minigame levels ship (Rave, Shuffleboard, Golf) although the numbering has gaps. A pause-menu comment says Rave "was changed to be a minigame, so order is off by 1 hereafter".

## Unfinished content that ships

- The Save the Lemurs intro cutscene scripts carry storyboard shot numbers and jokes in behaviour names.
- Leftover test scripts: `TestMinigame`, `RW_Monkeytest`, `temp_checkpoint`, `ME_Powerstone_temp2`, `Temp_C_Activator`, `pr_test_ball_moved`, a roar-tester copy of the Foosa boss script, several `_Backup` scripts. The test-named Shuffleboard script `PuckPlayerControlTest` is the real puck controller.
- Old and new versions of the same script both ship (two penguin scripts, two zoo cutscene scripts, two fence scripts); each dialogue handler carries its author's prefix.

## Unused audio

3,043 speech and music segments exist; 3,035 are named by some sound. The 8 that are not are platform variants of voice lines.

- **Platform suffix voice lines:** Lemur-throw prompt "press Circle" (Beach) in `ps2`, `ngc` and `xbox` versions; "How about we press stop" (King of New York, ps2/ngc/xbox); a Gloria "butt stone" line (Street, ps2/ngc). The suffix is probably chosen in code.
- **Music:** `ShuffleSummer` in Shuffleboard (172.8 s) is referenced by no script; perhaps "Summer Wind", going by name and length. Rescue's `LevelMusic` (125.1 s) is not set by any script, but the engine may still use it as the level theme. Coming's `LevelMusic_FinalCinematic` (128.5 s) is also unreferenced.
- **Jingles:** `PowerAcquired` (15.2 s) is defined in five levels and never played. Escape has `Powerstone_Marty_third` (1.3 s) played by nothing; King of New York uses the misspelled `Powerstone_Marty_thrid`, which scripts do play.
- **Voice and effect lines no script plays, by level:** Escape 123, King of New York 55, Rescue 22, Golf 11, Shuffleboard 11, Battle 10, Coming 10, Jungle 10, Mutiny 8, Banquet 6, Beach 3, Street 3, Title 3, Lemurs 2, Map 2. Escape's group looks like an unfinished stealth-hint voice system (guard barks, Kowalski hints, penguin and monkey lines, a zoo lockdown alarm, an elephant trumpet). King of New York has thirty odd-numbered Gloria "Pepper" lines and nine idle Melman lines.
- **Sounds with no sound file behind them:** `Geyser` and `GeyserSpray` (Beach), `ShuffleBongo` (Shuffleboard).
- **Names:** `Bonus_01` to `Bonus_06` skip number 5; there are `A_placeholder` sounds; the PlayStation-era button name `Mel_AttackButton_PSX` is used only in skipped code.
- Generic effects that look unused per level may still be played by the engine.

## Text and strings

- **Xbox and PS2 text in every level:** memory-card, "Dashboard", "do not turn off your Xbox console" and DUALSHOCK messages. The PC replaces some through a small file (`mdgdict.bnx`) whose entries still include placeholders such as "Not a PC Message".
- **No subtitles.** All subtitle slots are empty.
- **Copy-paste text:** Rave has a "Restart Golf" string; some Battle power sprites point to unrelated UI strings; a sprite named `EdgeTest` shows "Marty's Escape"; the Jungle location text reads "San Diego???".
- **Rave rank names** in the scoring scripts: "Foosa Fool", "Durian Breath", "A Precious Pearl", "Roach Master", "The Tiki Twit", "Off the Hizzie", "Mada-Maestro!".
- **More languages than ship (exe):** the language table lists Esperanto, Russian, Norwegian, Finnish, Danish, British, Portuguese, Japanese, Italian, Swedish, Spanish, German, French and English; the save folder name is spelled out in 12 languages.
- **Names without a matching asset, probably leftovers:** `Penguin_Gunner`, `Press Start`, `demo.png`, `zCzooshop.png`.

## In the game exe

- Build tag "Build FC", build date April 11, 2005; core library date April 4, 2005.
- Debug text: a 16-bit colour warning, "EMOTING!!", a particle warning signed with what looks like a programmer nickname.
- Controller-layer names from another game's code (dodge, fire, trick, strafe) and an Xbox controller class: probably engine code shared with an earlier project by the same companies.
- A "radar": an engine class (`RadarRender`) that draws an overhead camera view with cones into a corner of the screen. Every level stream has one, and a pause-menu script restores it for "flashlights in Escape level". Nothing like it appears in the retail game.
- The exe's level table lists only the 16 shipped levels. No hidden level names.
- Registry value `UnlockLevels`; what reads it was not traced, probably a developer unlock switch. See [Cheats and debug](Cheats-and-debug).

## Developer comments

Script comments run from January 2004 to March 2005. Highlights:

- A programmer apologising to the lead designer for a hack ("he threatened me").
- An endless-wave shooter loop with a villain laugh (probably the Space Blastoids game in Escape).
- A dialogue delay cut from 1.5 s to 0.1 s, marked in capital letters.
- "Expensive crane dolly shot, way over budget" in the Jungle opening.
- Notes that cutscene skipping caused crash bugs, so some cutscenes were made unskippable.
- Mort's golf tutorial narration ending in a hypnosis gag, kept as comments in the Golf menu script.
- Joke or storyboard script names ("I AM BOX", "I AM PENGUIN").

Only about 1,500 of roughly 4,200 unique script comments were reviewed. More jokes likely.

## Not found

Developer file paths, cheat strings or swearing in the exe; subtitles; extra levels in the level table; copy-protection code. Models and textures were not surveyed for unused assets.
