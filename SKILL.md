---
name: professor-skill
description: >-
  Make a vertical 9:16 story short of 20-60 seconds in the "flat 2D cartoon
  characters inside a soft, saturated 3D world" style, built procedurally with
  three.js inside Remotion on the user's own machine (Claude Code), with
  drifting cameras, depth of field, day or night lighting and word-by-word
  captions. Matches the "This Shape Saved Roller Coasters" sample. Use this
  skill whenever the user asks for a 2D-characters-in-3D-world video, a
  stick-figure or flat-cartoon video with a 3D background, a history or
  science explainer short with cartoon characters, a short "like the roller
  coaster video" or "like the sample", or says "use the ProfessorSKILL" or
  "professor skill", even if they never mention Remotion or three.js.
---

# Cartoon-in-3D story short (three.js + Remotion)

## 0. Read first: scope and honesty

- Goal: the **same look, camera behaviour and scene design as the sample video**, with a new story. A frame-for-frame copy is impossible because every shot is built procedurally. Tell the user this once, briefly, then proceed.
- Needs a machine with Node 20+, Python 3, ffmpeg, Chrome/Chromium and internet for `npm install`. This means Claude Code on the user's PC. If you are in a sandbox without network or without a browser, say so and stop; do not fake renders.
- **There are no template files and no 3D model files.** This skill contains everything needed to write the engine from scratch (section 3). Build every object procedurally (boxes, cylinders, tori, lathe, extrusions, instancing) and paint textures with Canvas2D.
- Script, voice and music are secondary. Default deliverable: short original script, captions on, optional voice and music (section 10).

## 1. Folder layout

```
professor-skill/
  SKILL.md                       this file
  references/
    SAMPLE_REPORT.md             measured facts about the sample (read before the shot plan, if present)
    STYLE_BIBLE.md, reports/     older measurements of another channel (optional)
    sample_frames/               21 frames, one every 3 s: sample_tNNs.jpg (N = seconds)
    sample/This_Shape_Saved_Roller_Coasters.mp4   user-supplied sample, never publish it
```

- If a file in `references/` is missing, continue using the tables in this file; they hold the key numbers. Never invent the contents of a missing report.
- Where `STYLE_BIBLE.md` or `reports/` disagree with `SAMPLE_REPORT.md` or this file, the sample wins. Use the older material only for camera timing, depth of field and script structure.
- When the user supplies the sample video, extract frames with `ffmpeg -i sample.mp4 -vf fps=1/3 references/sample_frames/sample_t%02d.jpg` if the folder is empty (file numbers then count in 3 s steps; rename to seconds if needed), and view a few before planning shots.

## 2. Look targets (what the world and characters must look like)

The world is **soft, semi-realistic and saturated, with no world outlines**. Characters are **white-faced flat cartoons with thick black outlines**. The environment has dense, vibrant, shiny surfaces with textured buildings, trees, grass, houses and props inspired by the real world, real sun shadows, and blur in the foreground and background around the focus. Every frame passes through: world, fog and haze, depth of field, bloom, tone map, colour grade, plus particles and characters.

| Area | Target |
|---|---|
| World outlines | **Off by default.** If the scene feels too soft, add a faint pass: colour tinted to the surface, width at most 1.2 px at 1080 wide, strength at most 0.35 |
| Character outline | Black `#0a0a0a`, thick (about 0.7 % of frame width), uniform width |
| Character face | Pure white (about 0.97), no blush, no eye highlights |
| Character proportions | About 2.9 head-heights tall; stick legs about 1.3 head-heights; dot hands |
| Character size in frame | Hero shot about 29 % of frame height; crowd extras 4-8 % |
| Clothing shading | Soft gradient: light on one side, shadow on the other, a pale streak on the lit edge |
| Character cast shadow | Use the character's own silhouette (alpha of the card) projected on the ground, as the sun would cast it |
| Day sky | Top `#134DB4`, mid `#1D67D6`, horizon `#76AEE8` (near white where haze is bright) |
| Haze | Fog from 40 m to 500 m, colour equal to the horizon colour; far hills lighter and bluer |
| Night preset | Navy sky, full white moon disc plus faint halo, blue moonlit ambient, warm point-light pools, emissive string lights, bloom threshold 1.0 |
| Shading | Soft smooth shading with soft shadows (`MeshStandardMaterial`, shadow maps on). If you use cel shading, the shaded tone is never darker than 0.55 x lit |
| Palette | Saturated: grass green, rust-orange dirt, tan wood with a red stripe, white and silver rings, dark steel with orange rust, red cars, yellow wheel |
| Depth of field | Strong in close-ups and foreground-grass shots, none in wides; circle of confusion 10-16 px at 1080 wide |
| Camera | Never static (section 6) |
| Captions | On (section 9) |
| Film grain | Off (it multiplies file size) |

## 3. Engine to build (no templates exist)

Create the project, then write these modules. Keep each file focused.

### 3.1 Setup

1. `npm init -y`, then install **all Remotion packages at the same exact version** (`remotion`, `@remotion/cli`, `@remotion/three`, `@remotion/bundler`, `@remotion/renderer`) plus `three`, `@react-three/fiber`, `@react-three/postprocessing`, `postprocessing`, `react`, `react-dom`, `typescript`, `@types/three`, `@types/react`. Check peer-dependency requirements of `@remotion/three` and `@react-three/fiber` (`npm view <pkg> peerDependencies`) and pin versions that satisfy them. Do not use `@latest` blindly.
2. `tsconfig.json` with `jsx: react-jsx`, `strict: true`, `moduleResolution: bundler`, `skipLibCheck: true`. Run `npx tsc --noEmit` after every module; fix errors before moving on.
3. Layout:
```
src/index.ts            registerRoot(Root)
src/Root.tsx            <Composition id="CoasterShort" width={1080} height={1920} fps={30} durationInFrames={...} />
src/story/story.ts      SHOTS, XFADE, CAMS, KICKS, DOF, FOREGROUND, WORDS (the only file edited per story)
src/story/Short.tsx     root composition: layers, post, captions
src/engine/camera.ts    smootherstep, camAt(), kick(), drift
src/engine/lights.ts    day / night presets, sky shader, fog
src/engine/world.ts     terrain, sky, clouds, trees, far hills
src/engine/build.ts     one builder per prop, each returns THREE.Group
src/engine/paint.ts     Canvas2D textures (grass, dirt, planks, hex tiles, banners)
src/engine/toon.ts      character painting (Pen API on a 600x1000 canvas)
src/engine/cast.ts      billboards, crowds, shadows, held props
src/engine/fx.ts        sparkle, fireball, dust, speed lines, flash
src/engine/post.tsx     EffectComposer chain
src/Captions.tsx        section 9
scripts/stills.mjs      section 11
```
4. Register the composition with **1080x1920 at 30 fps**; duration from the story (`ceil(seconds*30)`).

### 3.2 Rendering rules that avoid common failures

- Use `<ThreeCanvas>` from `@remotion/three` with `shadows`, `gl={{ antialias: true }}`, and drive everything from `useCurrentFrame()`. No `useFrame`, no `Date.now()`, no `Math.random()` (use a seeded PRNG so every frame is deterministic).
- Build geometry in `useMemo` keyed by shot, not every frame. Use `InstancedMesh` for crowds, trees, grass blades, light bulbs and railing posts.
- Wrap async asset or texture loading in `delayRender()` / `continueRender()`. Procedural Canvas2D textures need no loading.
- Post chain in `post.tsx`: [optional ink] -> depth of field -> bloom -> NEUTRAL tone mapping -> colour grade, MSAA 4. Every pixel-sized parameter scales with `outputHeight / 1920`.
- `ThreeCanvas` clamps device pixel ratio to at least 1. For half-size stills pass a `post.dpr` prop and use it, or accept a 1080x1920 buffer.

### 3.3 Camera module (`camera.ts`)

```ts
export const smootherstep = (t: number) => { t = Math.min(1, Math.max(0, t)); return t*t*t*(t*(t*6-15)+10); };
export const lerp = (a: number, b: number, t: number) => a + (b - a) * t;
// A move is { from: Pose, to: Pose, start: frame, len: 18..40 }.
// Between moves, apply a creeping drift so no hold is ever static:
//   pos += dir * (0.0015..0.0035) * distanceToSubject * framesSinceStart
// Impact kick: offset *= -0.6 each frame for 7 frames, sign flips each frame.
```
Pose = position, look-at target, fov, roll (degrees). Each shot gets one `CAMS` entry built from a recipe in section 6.

### 3.4 Sky and lights (`lights.ts`)

- Sky: a large inverted sphere with a `ShaderMaterial` that blends top -> mid -> horizon colours by `normalize(pos).y`, plus a sun glow term near the sun direction. Day and night are two parameter sets.
- Day: one `DirectionalLight` (warm, intensity about 2.5, shadow map 2048, shadow camera fitted to the shot) plus a `HemisphereLight` (sky blue / grass green, intensity about 0.6). Fog is `THREE.Fog` with the horizon colour.
- Night: moon directional light (blue-white, low), blue hemisphere ambient, emissive moon disc, 1-3 warm `PointLight` or `SpotLight` pools, emissive string-light instances with emissive intensity above 1 so bloom picks them up.

### 3.5 Characters (`toon.ts`, `cast.ts`)

- Paint each character onto a 600x1000 Canvas2D with a small `Pen` helper (stroke width, round caps, fill, quadratic and bezier paths). Cache one texture per (character, expression, pose).
- Place them as **camera-facing billboards**: a `PlaneGeometry` with a `MeshBasicMaterial` or a custom shader that multiplies the texture by the scene light colour (soft gradient: light side, shadow side, pale edge streak). Keep them on a layer excluded from any world-ink pass.
- Contact shadow: a soft dark ellipse under the feet. Add a projected silhouette shadow (the card's alpha stretched along the sun direction) only when the sun is hard.
- Held props are 3D objects parented to the character position, not painted on the card.
- Crowds: 20-60 tiny extras from 6-10 variants, instanced, with idle sway and walk-cycle bobbing.

## 4. Pipeline

1. **Brief.** One sentence of story, 3-5 locations, a hero plus 1-2 supporting characters, day or day to night. If the user gave none, pick a visual cause-and-effect story (a coaster, a bridge, a dam) and tell them what you chose.
2. **Beat sheet** at about 3.7 words per second: hook line, setting, 3-4 escalating beats, twist, payoff. Tie each beat to a recipe in section 6 so the world stays visual. Write `SCRIPT.md` with one line per shot: frames, location, light, camera recipe, caption words.
3. **Shot plan** in `story.ts`. Hard cuts are rare in the sample: change location with a camera flight or a 6-8 frame crossfade; reserve hard cuts for big jumps (after a punchline, into a VFX shot).
4. **World** (`build.ts`, `world.ts`, `paint.ts`, `lights.ts`) using the kit in section 7. Keep a sight-line culler so the camera never ends up inside geometry.
5. **Characters** (section 8).
6. **Post and captions** (sections 3.2 and 9), then optional **audio** (section 10).
7. **Look check loop** (section 11), fix, repeat.
8. **Render** (section 12).

Build and verify incrementally: get one still of one shot looking right before building the other shots.

## 5. Crossfades and cuts in Remotion

Render each shot as a `<Sequence>` containing its own `<ThreeCanvas>`. Overlap sequences by `XFADE` frames (6-8) and animate the outgoing layer's opacity from 1 to 0 over the overlap. For a camera-flight transition inside one location, keep a single scene and animate the pose across the cut instead.

## 6. Scene and camera recipes (shot vocabulary)

Each recipe corresponds to a frame in `references/sample_frames/sample_tNNs.jpg` (NN is the time in seconds).

| Recipe | Frame | Build it like this |
|---|---|---|
| Giant structure, tiny hero | t00, t24 | Camera 1.5-2 m high, fov 55-65, structure fills the upper half, hero in the lower third, slow push 0.2 %/frame |
| Low hero looking up | t03, t57 | Camera 0.8-1.2 m, tilted up 15-30 degrees, roll 4-5 degrees, steel lattice crosses the frame |
| Hero + prop beside a landmark | t06 | Medium wide; hero and prop lower right, landmark behind, shallow DOF |
| Dark shed interior | t09, t12 | Rafters as a dark band across the top, banner, props in the foreground, DOF on the small character |
| Night with foreground grass | t15-t27 | Camera 0.5-1 m, tall blurred grass blades in the foreground, moon in frame, string lights on the structure, warm pool light on the hero |
| Symmetrical plaza | t30 | One-point perspective, red carpet leading to the landmark, stalls left and right, extras at the edges, hard sun with long shadows |
| Aerial down the track | t36, t39, t51 | Camera 30-60 m up, looking down and forward, dutch tilt 5-8 degrees, field and hazy hills below |
| Vehicle low front | t42 | Camera 0.7 m, 15 degrees off the car's axis, hill and a conifer behind |
| Ring flyby | t48 | Wide and low; a ring of white tube frames the scene while a car passes |
| Hairpin close-up | t54 | fov 70-80, low, track curving into the sky, warm orange rim |
| VFX payoff | t61 | Flat orange fireball sprite, bloom, a 4-frame white flash |

**Camera rules (measured on the sample):**
- Mean image flow is about 4 px/frame at 720p (95th percentile about 11). The camera is always moving. Every hold gets a creeping push or drift; no static span longer than 3 frames.
- Moves are `smootherstep` glides of 18-40 frames. Impacts get a flip-sign kick decaying over 7 frames. Rolls of 4-5 degrees, up to 8 for aerials.
- Change camera height and angle between consecutive shots (very low to aerial) to create the big-world feel. Never place two consecutive shots at the same height and angle.
- Each visual reaction lands 0-3 frames before its caption word.

## 7. 3D world kit (procedural, one builder per item returning a `THREE.Group`)

- **Terrain:** large displaced plane with 2-3 octaves of noise, grass texture with big soft patches, rust-orange dirt patches, a lighter second hill layer far away.
- **Coaster track:** two rails, cross-ties and a vertical lattice swept along a `CatmullRomCurve3`; loops as a closed teardrop or round curve; support columns with X-bracing every 6-8 m; dark steel with orange rust speckles painted in `paint.ts`.
- **White tube ring:** `TorusGeometry` or swept tube, white or silver, lattice frame at the foot.
- **Coaster car:** red rounded box with a white stripe, two wheels, lap bar, one or two character billboards inside.
- **Plaza:** hex-tile floor texture, red carpet strip, stalls with striped awnings, lamp posts, benches, bunting (a line of small triangles), a "GRAND OPENING" banner (Canvas2D text), flag, balloons (stretched spheres with a thin string).
- **Ferris wheel:** yellow ring, 12-16 spokes, coloured gondolas as small boxes on pivots.
- **Wooden deck or shed:** planks with seams painted as dark tints, red stripe, rafters, banner, small props (soda can with a Canvas2D label, cart, chalkboard on an easel).
- **Trees and clouds:** round trees = stacked icospheres on a cylinder trunk; conifers = 3-4 stacked cones; clouds = clustered flat-white spheres. Vary scale and tint.
- **Lights:** string lights = thin dark line plus emissive sphere instances in several colours; lamps and the moon are emissive discs; pool lights = `SpotLight` or a soft additive ground decal.
- **Culling:** remove anything that blocks a camera ray and anything closer than about 2 m to the lens (it becomes a huge cut-off blob).
- For other stories (bridge, dam, lighthouse), invent builders in the same spirit: real-world-inspired, saturated, textured, with a landmark silhouette that reads instantly.

## 8. Character design

- **Head:** white bean or circle (height/width about 0.94), thick black outline.
- **Face:** closed-eye grin, dot eyes, simple brows, small mouth. Provide 10-14 expressions (neutral, grin, smirk, angry, shocked, scared, laugh, worried, sleepy...). No blush, no eye highlights.
- **Body:** a flat clothing shape (overalls, jacket, shirt) with a few simple details (patch, buttons). Stick legs as single black lines with planted feet. Dot hands. Total height about 2.9 head-heights.
- **Hero:** a simple, strong silhouette, for example a red cap and yellow-over-blue overalls, with the word "MAC" printed on the upper clothing (shirt or bib). Use a different outfit only if the user asks.
- **Variety:** change hair (side-swept, bun, cap, bald), clothing colour, glasses.
- **Effects:** sparkle, fireball, dust puff, speed lines, stars as flat cards in the 3D scene (`fx.ts`).

## 9. Captions

`src/Captions.tsx`, added as the **last child** of the root composition so it sits above the lens blur.

```tsx
import React from "react";
import { AbsoluteFill, useCurrentFrame, useVideoConfig } from "remotion";
export type Word = { text: string; start: number; end?: number }; // seconds
export const Captions: React.FC<{ words: Word[]; group?: number }> = ({ words, group = 3 }) => {
  const frame = useCurrentFrame();
  const { fps, width, height } = useVideoConfig();
  const t = frame / fps;
  const idx = words.findIndex((w, i) => t >= w.start && t < (w.end ?? words[i + 1]?.start ?? w.start + 0.3));
  if (idx < 0) return null;
  const first = Math.floor(idx / group) * group;
  const line = words.slice(first, first + group);
  const size = width * 0.08;
  return (
    <AbsoluteFill style={{ justifyContent: "flex-start", alignItems: "center" }}>
      <div style={{ position: "absolute", top: height * 0.7, transform: "translateY(-50%)", width: width * 0.9,
        textAlign: "center", fontFamily: "Arial Black, Impact, sans-serif", fontWeight: 900, fontSize: size,
        color: "white", WebkitTextStroke: `${size * 0.12}px black`, paintOrder: "stroke fill", textTransform: "uppercase" }}>
        {line.map((w, i) => (
          <span key={first + i} style={{ opacity: first + i <= idx ? 1 : 0.0 }}>{w.text}{" "}</span>
        ))}
      </div>
    </AbsoluteFill>
  );
};
```
- Style: white, weight 900, black stroke, text centre at 70 % of the height, size 8 % of the width, no animation, no background box.
- `WORDS` times come from a recording's word timings, or by hand at about 0.27 s per word (3.7 words per second).

## 10. Audio

- Deliverable options: captions only, captions + music + sound effects, or with the user's `voice.wav`. Choose music and sound effects that suit the story.
- With a voice recording, derive word timings with any speech-to-text that outputs word times, hand-fix them, and use them for `WORDS` and shot timing.
- If making a synthesized bed (Python + numpy or ffmpeg), write an event table from the shot plan (impacts, whooshes, ambience) and render it to WAV. Mix: music +3 dB, SFX -6 dB, voice unchanged, music ducked under voice, final loudness about -14 LUFS (`ffmpeg ... -af loudnorm=I=-14`).
- Remotion writes a silent audio track, so mux with `-map 0:v:0 -map 1:a:0`.

## 11. Stills and the look-check loop

`scripts/stills.mjs` (cross-platform, ES module):

```js
import { bundle } from "@remotion/bundler";
import { selectComposition, renderStill } from "@remotion/renderer";
import path from "node:path";
const [prefix = "out/s_", frames = "0", scale = "0.5"] = process.argv.slice(2);
const id = process.env.COMP_ID ?? "CoasterShort";
const serveUrl = await bundle({ entryPoint: path.resolve("src/index.ts") });
const comp = await selectComposition({ serveUrl, id });
for (const f of frames.split(",").map(Number)) {
  await renderStill({ composition: comp, serveUrl, frame: f, scale: Number(scale),
    output: `${prefix}${String(f).padStart(4, "0")}.png`,
    chromiumOptions: { gl: process.env.GL ?? undefined } });
}
```
Run: `COMP_ID=CoasterShort node scripts/stills.mjs out/s_ 0,100 0.5` (Windows PowerShell: `$env:COMP_ID="CoasterShort"; node scripts/stills.mjs out/s_ 0,100 0.5`). Batch all frames in one command because each bundle takes about 40 s. Set `CHROME_PATH` / `browserExecutable` only if Remotion cannot find a browser. No GPU: `GL=swangle` works but is slow.

Loop:
1. Render one still per shot.
2. Compare each against the closest recipe frame in `references/sample_frames/` (view both; or build a side-by-side sheet with Python Pillow).
3. Score each area out of 10 (sky and colour, lighting, depth, textures, characters, composition, camera) and list fixes with frame numbers.
4. Fix the two worst areas, re-render those stills only, repeat until nothing is below 7.
5. Check section 14 on every new shot.
6. On the final render, check for black, white, frozen and popping frames (sample frames with ffmpeg `blackdetect`, `freezedetect`, or a small Python script).

## 12. Render

- Final: `npx remotion render src/index.ts CoasterShort out/<name>/video.mp4 --codec h264 --crf 16 --scale 1.3333` (1440x2560). Quick preview: `--scale 0.667` (720x1280, the sample's size).
- Expect about 4 fps at 2K on a decent GPU. Remotion needs GPU-backed Chrome for speed; set `--gl=angle` or `--gl=swangle` as needed.
- Large files in `public/` are copied into each bundle's temp folder. Set `REMOTION_TMP` to a big drive and delete old `remotion-webpack-bundle-*` folders afterwards.
- Keep film grain off.

## 13. Gotchas

- An ink pass, if any, must be its own pass **before** the blur; merged with DOF it gets overwritten.
- Pixel-sized post parameters scale with resolution (stills at 0.5, final at 1.333).
- In JS strings write file paths with `/`, never `\` (`\r` becomes a carriage return).
- Scratch `.ts` files inside `out/` break `tsc`; name them `.txt`.
- Use one seeded PRNG; non-determinism makes frames flicker between renders.

## 14. Readability traps (check every new prop and shot)

- Props or flotsam closer than about 2 m to a lens become huge cut-off blobs at the frame edge.
- A foreground prop cut by the frame edge must still be recognisable (grass blades are fine; a lone green blob is not).
- Painted signs lit by a side sun go grey and unreadable: give the sign face an unlit material.
- Rails or railings at chest height through characters: move the lens higher or lower so they cross the legs, not the torso.
- A flat hold reads as a freeze: every hold needs a creeping push-in.
- Check flags and symbols for unintended meanings; use period-correct or invented ones.
- Keep the hero readable against dark steel: if the hero sits in front of a black lattice, add a light backdrop or step the camera sideways.
