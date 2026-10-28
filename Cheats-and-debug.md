# Cheats and debug

## Cheats in the original game

No cheat menu, no text cheat codes, no cheat strings in the exe. What exists is a handful of controller combinations in scripts, written for the PS2 pad (L1, R1, Circle, ...).

The code of each combination was read in the scripts. Whether it can be triggered in the retail PC game, and which PC keys stand for L1/R1/Circle, is untested. PC default keys: X is Space (jump), Circle is T (action), Square is F (fire), Triangle is C or G (alternate attack), Start is Esc.

### Live in the scripts

- **Unlock all levels (Zoovenir shop).** On the shop's top menu, fourth entry (index 3), after releasing Start, X, Triangle and Square, hold **L1 + R1 + D-Pad Right + Circle**. A sound plays and the furthest unlocked level becomes 12. Script: the map's cheat-meister script, comment "Let player cheat".
- **Unlock all items (Zoovenir shop).** In the buy menu, third entry, after releasing L1, Triangle, X and Start, hold **D-Pad Left + Circle + Square + R1**. All shop items unlock.
- **Map: advance to the next place.** The map player script has the comment "if player holds all 4 shift buttons, they advance to next place". Gating not checked.
- **Registry switch `UnlockLevels`.** The exe knows a setting `Settings\Options\UnlockLevels`. What reads it is unknown, probably a developer unlock switch.

### Switched off in the scripts

Disabled nodes; even a debug flag would not bring them back.

- **"Load Level" and "Play Minigame" pause menus.** L1 + R1 + L2 + R2 + Square in the pause menu would turn them on. The menus' art still exists.
- **999 coins** in the shop with the same combination (comment "CHEAT:").
- **SELECT + X "act like player died"**, and Alex's "teleport to origin", in every player script.
- **Traffic clearing** (L1 + R1) in the Street frogger game; a cop game and biplane game "cheat through" comment.
- **Rave debug start time** (L1 + R1 + D-Pad Left) and a debug-timing sprite.
- **Durian worm skip** in Coming of Age.
- **Skip to Space Blastoids** in Escape: a placeholder flag that is never set to 1.

### Developer flag `Design Build`

A game variable exposed by the engine; no script sets it. Several scripts remove themselves when it is 0, so its retail value is probably 0. At 1 these would run (never run in retail):

- **Escape:** SELECT + L1 teleports Marty to the first object in a set; a warp menu ("Go To Boss Fight", "Go To Bear Cutscene", a secret video-game scene).
- **Battle, Lemurs:** R1 prints an "Actor Readout" of every animal's state and changes far-clip fog values.
- **Map:** unlocks levels up to 11 and starts on the Escape dot.
- **Shop:** all 31 Zoovenir items unlocked at start.
- **Golf:** L1 + X teleports the ball into the cup; L2 teleports it to a test spot.
- **Pause menu:** "Toggle Metrics" and an active-actor report.
- **Ending cutscene:** R2 + L2 resets the ending script.

### Anti-cheat

Banquet's frog-jump minigame fails you if you are too high while "not in the air". Live in retail.

### Cheat Engine tables

Cheat Engine tables for the PC game exist (infinite jump, character switch, position display, ...). One was checked against the running game: its addresses fit the shipped exe (fixed load address) and its entries resolve to sane values in all 15 levels.

## The port's debug overlay

A separate developer build (never the player build) adds an in-game overlay made with Dear ImGui, for modders, speedrunners and anyone studying the game. It only reads game state, except where a panel says otherwise. Turning the overlay on and hiding render passes does not change game state (checked by comparing runs).

**F1** opens it. Panels:

- **Timer.** Real time, game time, splits per level.
- **Player.** Position, speed, heading, on the ground or not.
- **Input.** What the game sees from keyboard, mouse and pad.
- **Render.** Draw counts; switches to hide the world, models, 2D, 3D lines or Direct3D passes.
- **Physics timeline and Collision overlay.** Contacts and collision shapes.
- **Triggers.** The distance checks scripts use as triggers, with the real object names, plus sleep/wake ranges of animals and activation ranges of particles.
- **Practice.** Pause, single-step, slow motion; saved positions to return to; free camera.
- **Input recording (F8).** Records input to a replay file; replays repeat exactly.
- **Studio mode (F9).** Pick, move, turn and edit actors while the game runs, with gizmo handles. Edits go through the game's own set-position and set-facing functions.

Notes:

- **The camera affects the game's random numbers.** Particle systems only tick and roll random numbers while visible, so moving the camera away changes later randomness. The free camera therefore pauses the game logic by default.
- Movement trick the physics panel exposed: a grounded body can remember a wall's surface as its "ground", and running into the wall then turns your motion into vertical speed. Seen at a kerb in level 0.
- Ideas not started: possessing any actor, an animation player, spawning and deleting objects, a light/fog/sky editor, a texture view, physics toys, a photo mode.

## Other practice tools

For speedrunners: the player build keeps the game logic the same as the original. Floating-point results can differ in the last bit between original and port, so exact replays across them are not guaranteed. The "vanilla" tier exists for replays and comparisons.
