# Sample video report: "This Shape Saved Roller Coasters"

Source file: `This_Shape_Saved_Roller_Coasters.mp4` (keep it at `references/sample/`). Frames every 3 s are in `references/sample_frames/` (540x960, named by timestamp).
Treat the sample as the **look target**. Its story, script, voice and music are NOT the target; do not copy them.

Legend: **[M]** = measured from the file with code. **[E]** = estimated by eye from frames (verify against the frames before relying on it).

## 1. Format
- 720x1280, 30 fps, 63.2 s, 1897 frames. H.264 + AAC 44.1 kHz. [M]
- Narration with word-by-word captions. The captions are part of the look. [E]
- Mean luma 105/255 over the whole video: the day parts sit at 107-131, the night parts at 59-89. [M]

## 2. Scene list (each frame is in `sample_frames/`; times are the nearest 3 s sample)
| t (s) | Scene | Camera / composition | Light |
|---|---|---|---|
| 0 | Giant loop on a skinny frame on a green hill, tiny character on the ground | Low wide, loop fills the top half, slow push | Day, deep-blue sky |
| 3 | Hero on a wooden platform in front of a track, car hangs upside down on the loop | Low angle, looking up, hero bottom-right | Day |
| 6 | Hero with a chalkboard sketch beside a white loop and a ferris wheel | Medium wide, hero + prop, loop behind | Day |
| 9 | Inside a wooden shed: "OPENING TOMORROW" banner, small character on a plank | Tight, dark rafters across the top, track below | Day, shaded interior |
| 12 | Same shed, a soda can, cart in front, small character behind | Close-up of props with the character small and out of focus | Day |
| 15 | Night: full moon, sparkle on a metal plate, hero small on a pedestal | Low, grass in front, loop with string lights behind | Night, plus warm point-light pool |
| 18 | Night: hero sits angry on a seat, track with string lights behind | Low, medium wide | Night, moon rim |
| 21 | Night: two characters, one runs; tall grass in the foreground | Low, foreground grass blades blurred | Night |
| 24 | Night: a tall glowing thin loop, small character at its foot | Wide, vertical loop centred | Night, strong emissive lights |
| 27 | Night: engineer standing in a loop frame, rim-lit by the moon | Low angle, medium, loop arcs overhead | Night, spot pool on the ground |
| 30 | Grand-opening plaza: red carpet, balloon through a loop, ferris wheel and stalls | Symmetrical one-point perspective, carpet leads to the loop | Day, hard sun, long shadows |
| 33 | Hero on the platform in front of a coaster car, engineer waving from the car | Medium, shallow depth, car cropped | Day |
| 36 | Aerial/high view of a tall narrow loop on a green field | High, looking down the track, field below | Day, hazy far hills |
| 39 | Same loop, closer | Aerial, tilted | Day |
| 42 | A pale-green car driving on a road, tiny character inside | Low, from the front, hill and pine behind | Day |
| 45 | Wide field: a wooden coaster and a small loop, ferris wheel far away | Wide, low, long depth | Day |
| 48 | A large white ring track with a car coming through, balloon-like sky | Low wide, ring framing | Day |
| 51 | Track and a loop from above-ish, red car on the rail | Aerial, dutch tilt | Day, warm rim on the metal |
| 54 | Close-up of a bending hairpin of track against the sky | Low, tilted, strong perspective | Day, orange rim |
| 57 | A red car at the top of a loop, passenger visible, view from below | Close, low, steel lattice overhead | Day |
| 61 | Orange fireball over a field | Wide, VFX sprite with strong bloom | Day, flash |

## 3. Camera and cuts
- Optical flow between consecutive frames, averaged per frame: **1.05 px/f at 180 px wide** (about 4.2 px/f at 720 wide). The 95th percentile is **2.8** (about 11 px/f at 720). The camera is almost never still. [M]
- Over each 3 s window, the mean flow stays between **0.4 and 2.1** (at 180 px wide). Nothing is a static hold. [M]
- Hard cuts are rare: only **10 were found** with a high frame-difference threshold, with segments of 0.1-14.7 s. Most place changes are crossfades or camera flights that this threshold would not catch. [M]
- Common moves: slow push-in; orbit/crane up past a hero; low angle looking up at tracks; aerial down-the-track; dutch-tilted tracks; POV on a car. [E]
- The sample often places the hero in the lower third and the huge structure (loop, ring, track) in the upper two thirds, so the world dwarfs the character. [E]

## 4. Characters (the "2D" part) [E unless noted]
- Flat cut-out billboards: **white round/bean head, thick black outline** (about 0.7 % of frame width, so 5 px at 720). The outline is black, not plum.
- Face: closed-eye grin or dot eyes with brows, no blush, no eye highlights. The hero has a **red cap** with a darker band, yellow top and **blue overalls** with a red patch. The engineer has dark side-swept hair and a brown/cream jacket.
- Body proportions: about **2.9 head-heights** tall in the hero shot (head 130 px, whole body 375 px at 720x1280). Legs are single black lines (stick legs), feet planted. Hands are small dots, a hand on the hip is common.
- Hero height in frame: **~29 %** of the frame height in a hero shot, **~4-8 %** for crowd extras.
- Crowds: dozens of tiny extras with varied hair/clothes, standing or strolling on the plaza.
- Characters are **lit by the scene**: shadows fall from props onto them; night characters pick up blue ambient and a warm pool light.
- Props held or ridden by characters (chalkboard, soda can, cart, car) are **3D objects**, not cards.

## 5. The 3D world [E unless noted]
- Style: soft, semi-realistic low-poly with smooth shading and **soft shadows**, not cel-shaded. **No black ink outlines on the world**: strong edges cover only 4-10 % of pixels (Sobel > 200), which is ordinary texture and shadow contrast. [M]
- Ground: saturated grass green, rust-orange dirt patches, tan wooden decks with a red stripe, paved plaza with hex-tile pattern, red carpet.
- Steel: coaster track is dark steel lattice with orange rust accents; loops are white or silver tube rings; cars are red with a white stripe; the ferris wheel is yellow with multicolour gondolas.
- Dressing: striped awnings on stalls, bunting, "GRAND OPENING" and "OPENING TOMORROW" banners, a flag, balloons, lamp posts, trees (round low-poly and a conifer), hills with a lighter green far layer.
- Sky: deep blue at the top (**#134DB4-#1448AE**), mid **#1D67D6**, pale at the horizon (**#76AEE8** to near white). A few flat white low-poly clouds. [M, sampled from two frames]
- Night: navy sky with a full white moon disc, soft clouds, moonlit blue ambient, multicolour **string lights along the track** (emissive, with bloom), warm point-light pools on the ground, tall grass blades in the foreground. Night frames are dark but never crushed.
- Haze: far hills fade lighter and bluer; distance is atmospheric, not black-inked.
- Depth of field: strong in close-ups (props or foreground grass blurred, character sharp or the reverse), none in wide shots.
- VFX: flat 2D sprites in the 3D scene (spark/sparkle, orange fireball) with bloom.

## 6. Captions [M for position, E for font]
- One word at a time, **white, very bold sans, black outline, light drop shadow**.
- Centre of the text at **~0.66-0.72 of the frame height** (measured 0.70 and 0.69 in two frames).
- Size: about 58 px tall em at 720 wide, so **~8 % of the frame width**.
- Hard swap on every word; no animation was seen.
