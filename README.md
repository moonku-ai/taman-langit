# Taman Langit (Sky Garden) — Meshy Z-Axis Awards, track XR

An explorable floating-garden XR world by Moonku AI. Walk or fly through a
garden above the clouds, wake 12 luminous plants so they bloom and sing,
and meet the Garden Keeper by the pond — by day, at dusk, or under the stars.
Optional WebXR VR support; the flat-web experience is complete on its own.

## Run it

```sh
cd ~/workspace/meshy-z-axis/xr-taman-langit
python3 -m http.server 8131
# open http://localhost:8131/index.html
```

No build step, no CDN needed at runtime: three.js r187 is vendored in
`./vendor`. Open `?autostart=1` to skip the title screen,
`?tour=1` for the cinematic auto-tour (48 s, used by the demo video),
`?cam=x,y,z&look=x,y,z&tod=day|dusk|night&bloom=all` to stage a shot.

## Files to deploy (GitHub Pages, repo `moonku-ai/taman-langit`)

- `index.html` — the whole world (single file + vendor below)
- `vendor/three.module.js`, `vendor/three.core.js` — three.js r187
- `vendor/addons/loaders/GLTFLoader.js` — GLB loader (Keeper swap)
- `vendor/addons/utils/BufferGeometryUtils.js`, `vendor/addons/utils/SkeletonUtils.js`
- `assets/keeper.glb` — Meshy-generated Garden Keeper (ADD LATER, see SPEC-MODEL.md;
  the world works without it: procedural Keeper is the fallback)

Do NOT deploy: `*.md` docs, `caption.txt`, `demo-vertical.mp4`,
`cover-16x9.png` (those are submission artefacts, not the playable site).

## Controls

| Input | Action |
|---|---|
| WASD / arrows | Walk |
| Mouse drag (or pointer lock on click) | Look |
| E | Bloom the nearest glowing plant |
| F | Toggle fly mode (Space up, Shift down) |
| N | Cycle day → dusk → night |
| M | Mute |
| Touch | Left joystick to walk, drag right side to look, on-screen Bloom / Fly / Night buttons |
| VR button | Enter immersive-vr session when a headset is available (thumbstick moves, trigger blooms) |

## Contents

- `index.html` — world, ~1.300 lines, written from scratch (not a copy of Kiki)
- `cover-16x9.png` — 1280×720 cover screenshot for the submission form
- `demo-vertical.mp4` — 1080×1920 vertical demo, ~55 s, h264 + AAC
- `submission-pack-xr.md` — copy-paste Meshy form content
- `caption.txt` — YouTube + TikTok captions (#ZAxisAwards, @MeshyAI, #ad)
- `SPEC-MODEL.md` — Meshy model spec for the Garden Keeper (`assets/keeper.glb`)
- `assets/` — empty until the Keeper GLB is generated (see SPEC-MODEL.md)

## Playtest (local, Playwright headless + SwiftShader, 1 Des 2026)

- Page loads with no page errors; only expected console 404 is the not-yet-
  generated `./assets/keeper.glb` (procedural Keeper fallback works).
- 12 plants present; teleport + E blooms plant 0 (counter 0→1).
- WASD moves the player; F toggles fly; N cycles day→dusk (tod 0→0.5).
- Tour mode (`?tour=1`): progress follows wall clock, plants auto-bloom
  (4 bloomed at ~30% progress, 7 by the end), day→dusk→night transition works.
- Headless SwiftShader renders at ~0.5 fps at 960×540 (software rendering,
  not representative of real GPUs — the scene is modest: ~150 draw calls,
  one 1024px shadow map, DPR capped at 1.75). Movement/animations use a
  clamped fixed timestep so behaviour is identical at 60 fps.
- Fixed-camera cover staging verified visually; tour path re-routed so the
  camera never clips through a flower head (first cut did — pink wall).
- Video recorded frame-stepped (`?tour=1&step=1/6`, 6 fps source,
  minterpolate to 30 fps, Kiki recipe) because SwiftShader cannot sustain
  real-time capture.

## Still needed — requires a browser (coordinator)

1. Generate the Garden Keeper in Meshy from `SPEC-MODEL.md` → `assets/keeper.glb`;
   verify `window.__taman.keeperGLB() === true`.
2. Create repo `moonku-ai/taman-langit`, deploy the files above to GitHub Pages,
   verify the playable link.
3. Submit the Meshy form with `submission-pack-xr.md` (+ cover + demo video).
4. Upload `demo-vertical.mp4` to YouTube + TikTok with `caption.txt`
   (Build in Public post).
