# Bug fixes

Grouped by the build tier that contains the fix (see [Home](Home)). Few outright logic bugs turned up; most trouble comes from running a 2005 program on a current system.

## Needed to run (all tiers)

| Problem | Cause |
|---|---|
| On a Windows install without the I3DL2 reverb effect registered, the unmodified game crashes about 5 seconds after start. | The audio library asks Windows for the effect and keeps using the missing effect object. Seen on one machine, a missing system component there, not a general Windows 10/11 problem. |
| On the same install, no dialogue or music streams play. | The missing reverb effect makes the audio mixer give up before it starts. Zoosters does the reverb itself with OpenAL Soft. |
| Crash when quitting (double release of a sound buffer). | After a failed audio set-up the original leaves dangling pointers and frees them a second time at shutdown. Probably only reachable when the reverb effect is missing. |
| Exclusive full screen. | Replaced by window modes (windowed, borderless, exclusive on Windows); the raw DirectInput mouse is replaced by raw mouse input. |

## Fixes tier

| Fix | Cause |
|---|---|
| **Display mode left changed after a crash.** | With a stored resolution larger than the desktop, the original changes the display mode and restores it only on normal exit. Zoosters never changes it; it fits the size to the screen and keeps the aspect. |
| **Stray pixels at the edges of text.** | The 2D font code samples each letter half a texel too far, so bits of neighbouring letters show (white dashes under "y", dark dots). Invisible at 640x480, a visible pixel row on large displays. |

## Qol tier (behaviour changes)

- Hor+ camera: the original's 3D view is built for a fixed 640 x 448 frame, so it is squeezed at 4:3 and stretched at 16:9. See [Widescreen](Widescreen).
- Mouse look defaults to on. The original reads it as off when the setting is missing; its launcher wrote it as on. Without the launcher the mouse would be ignored in levels.
- Settings in `settings.ini` in the user folder; the original's registry values are never touched.
- Old launcher defaults: distance 50, mouse sensitivity 30. If the launcher never ran, the game's own defaults differed for some values (e.g. draw distance 100).

## Quirks kept as in the original

Not changed, or not yet placed in a tier.

- **Distance function mixes up two axes.** The distance to the player uses the x difference where the z difference belongs, and adds the vertical part only when approaching. (effect on gameplay not measured)
- **Controller code tests the same value four times.** Pad polling tests the "turn" value for all four directions, probably a copy-and-paste slip.
- **Box-collision contact point is off for rotated boxes.** The oriented-box test combines the box axes the wrong way round when computing the contact point, a slip against the published algorithm it follows.
- **Save path formatted with a wide-character function into narrow buffers.** Latent, harmless in the normal case.
- **Saved integers lose their sign.** Negative integer variables cannot be saved (see [File formats](File-formats)). No shipped variable is negative.
- **Bugs the developers noticed:** an "emergency check" in the scripts for a stuck-at-1-to-1000 bug in the Mutiny slide tube that they could not find, and a cut-scene skip that caused crashes (those cut-scenes were made unskippable). Both are developer comments, not tested in play.

## Port-only bugs (fixed, not original)

Texture-less materials keeping the previous texture's alpha, a missing texture transform on some world materials, wrong random numbers on macOS (its `rand` range is larger), a stale pointer cache between levels, a startup-time clock mix-up that emptied a Shuffleboard crowd.

## Reports wanted

Anything in play that looks like an original bug: include the level, what you did, and whether it also happens on the console versions.
