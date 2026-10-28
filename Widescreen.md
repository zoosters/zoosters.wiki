# Widescreen and ultrawide

The original supports only 4:3. The launcher listed 4:3 modes only, but the exe accepts any `width x height` from its settings.

Part of the **qol** tier only. Vanilla and fixes keep the original look.

## What the original does

The original never ran at a true 4:3. It builds its 3D view for a fixed 640 x 448 frame (about 1.43:1), probably inherited from the PS2 version (640 x 448 is the usual PS2 NTSC frame; not checked against the PS2 exe). On a 4:3 screen that view is squeezed in: about 7% more is visible at the sides than in a true 4:3 view, so everything looks slightly tall and thin. The unmodified PC game does this on every screen. At 16:9 the same frame is stretched about 1.24x sideways ("fat" characters). The Hor+ fix removes both.

![King of New York at 16:9, original](images/widescreen/stretched-16x9.png)
*16:9, original: the 640 x 448 frame stretched sideways.*

![King of New York at 16:9, Zoosters](images/widescreen/horplus-16x9.png)
*16:9, Zoosters: Hor+, HUD at the screen edges.*

![800x600, original and Zoosters](images/widescreen/4x3-before-after.png)
*800x600, original (left) and Zoosters (right): same horizontal view, 7% more vertical.*

- 2D / HUD: menus and HUD are laid out on a 640 x 480 grid stretched over the whole screen.
- Mouse: the menu pointer converts the mouse position through the same 640-wide grid.
- Loading screens: the picture is stretched over the whole frame.
- Cut-scene letterbox bars and fades are full-screen rectangles and work at any aspect.

## What Zoosters changes

1. **Hor+ camera.** Vertical field of view fixed, horizontal grows with the aspect ratio. Nothing is cropped top or bottom. At 800x600 the horizontal view is the same and the vertical view is about 7% larger, since the original's vertical stretch is gone.
2. **HUD on a 4:3 grid with edge anchoring.** The 640 x 480 grid keeps 4:3 proportions. Per sprite:
   - HUD (lives, health, counters, timers) and minigame side panels (golf scoreboard, shuffleboard scores, rave meter): moved to the
     screen edge they sit next to
   - very wide (about 600 units or more): stretched across the screen
   - everything else, all menu pages and the pointer: centred in the 4:3 area, so playfields and labels stay on the 3D scene
3. **HUD groups stay together.** Anchors are decided per group of sprites (an icon plus its counter), so a number never drifts from its icon.
4. **Menu pointer** is remapped to the new layout.
5. **Loading screens** are pillarboxed: 4:3 picture in the middle with black bars; the progress leaves follow the same grid.
6. **Desktop resolution by default.** With no stored resolution the game uses the display size (windowed: the biggest window of the desktop's aspect that fits). DPI aware. A stored size larger than the desktop is fitted to the screen instead of changing the display mode (see [Bug fixes](Bug-fixes)).
7. **HUD scale.** The game sizes the HUD as a fixed fraction of the screen, which is too large on big or high-DPI screens. The HUD scale setting (percent, automatic by default, 50% to 100%) shrinks HUD groups around their anchor. Menus, full-width elements and loading screens are not scaled.
8. **HUD width.** On screens wider than 16:9 the HUD can sit at the edges of a centred 16:9 box instead of the screen edges.

No separate ultrawide code path; the same mapping works for any aspect.

## What was checked

All 15 playable levels toured camera by camera (about 1,100 cameras) at 16:9 and at 21:9 (1680x720), background cleared to a bright key colour to expose where the scenery ends. Every level introduction played and reviewed at 16:9.

Findings:

- 11 of 15 levels clean at both aspects (closed-dome skies).
- **Rescue** (Marty to the Rescue): the daytime sky card ends just past the 4:3 edge, a black band on the right from the camera position the intro leaves behind. Larger at 21:9. A small seam also in the left strip of one intro shot.
- **Banquet**: one cave camera at the start (`SimonIntroCam01`) shows a small hole.
- **Rave**: a ground edge shows at the sides at 21:9.
- **Map screen**: at 21:9 the world-map backdrop ends in the top-left corner on every level select. A sliver is visible at 16:9.
- Dark areas inside the 4:3 frame (cave and canopy skies) are dark in the original too.
- Gameplay HUD, menus and loading screens needed no change at 21:9.

Probably a side effect: Hor+ changes what is visible, and particle systems only run while visible, so the random-number sequence changes. Exact replays recorded at 4:3 do not repeat in widescreen.

## Screenshots

16:9 unless stated.

![Title screen](images/widescreen/title.png)
![Pause menu](images/widescreen/pause.png)
![Options](images/widescreen/options.png)
![Zoovenir shop](images/widescreen/shop.png)
*Menus stay centred in the 4:3 area.*

![Escape intro](images/widescreen/escape-intro.png)
*Escape intro: letterbox bars are full-screen and work at any aspect.*

![Rescue camera tour](images/widescreen/rescue-sky.png)
*Rescue camera tour. Magenta: no scenery; yellow box: the original 4:3 frame. Each shot is followed by the same shot with the game's own black background.*

![Map at 21:9](images/widescreen/map-21x9.png)
*Map at 21:9: the backdrop ends in the top-left corner.*

Every level's intro cut-scenes: [Widescreen cut-scenes](Widescreen-cut-scenes).
