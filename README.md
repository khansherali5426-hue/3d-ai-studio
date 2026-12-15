# AvatarGen AI Studio

Ek standalone Android app — **mobile 3D character/object studio** (Blender-style
viewport + AI generation pipeline), built entirely with free/open-source tools.

- **Kotlin + Jetpack Compose** (Material 3, Deep Obsidian theme)
- **Single persistent WebView** hosting a **Three.js** viewport that never
  reloads across tab switches
- **Zero-cost AI pipeline**: text → image → 3D, with multi-model failover

> Phase 1 + Phase 2 complete (offline viewport + full generation pipeline).
> Phase 3 (sculpt / rig / IK / spring bones) is live. Phase 4 (wardrobe/AR) and
> Phase 5 (Blender/R2) are scaffolded with live UI and documented stubs.

---

## Download — v1.2 (debug-signed, tap to install)

| | |
|---|---|
| **Short link** | **https://is.gd/zuytHt** |
| Mirror | https://tinyurl.com/2bnqevxz |
| Release page | https://github.com/khansherali5426-hue/3d-ai-studio/releases/tag/v1.2 |
| Asset | `3D-AI-Studio-v1.2.apk` — 20,149,661 bytes |

`minSdk 26` · `targetSdk 35` · `compileSdk 37` · versionCode 3

The link serves the file as `application/vnd.android.package-archive` with
`content-disposition: attachment`, so tapping it opens the Android installer.

### What v1.2 fixes

- **The character is visible on every screen.** Compose measures the viewport
  card with `boundsInRoot()` and pushes the dp rect into
  `StudioCmd.setRenderRect(x, y, w, h)`; the Three.js canvas is positioned and
  resized to exactly that rect and the camera refits. Previously the WebView sat
  behind opaque Compose columns, so the mesh was rendered but always hidden.
- **Framing.** `frameBox()` projects all 8 world corners and bisects for the
  smallest camera distance that keeps them on screen (worst NDC 0.94 across
  aspect 1.11–2.77). The old analytic fit pushed wide meshes out of frame.
- **Rigging.** `rig_engine.js` auto-maps Mixamo / VRM0-1 / Bip01 / Maya
  skeletons, solves two-bone IK for hands and feet (law of cosines + pole), and
  runs spring bones for hair/cloth. Rig screen adds end-effector sliders, a
  springs toggle and a cyan skeleton overlay.
- **Look.** Tilted hair cap (no more intersecting spikes), fringe + side sweep,
  eyes/brows/mouth meshes, shoulder balls, brighter outfit palette.

---

## Build

```bash
cd android-app
./gradlew assembleDebug
# APK: app/build/outputs/apk/debug/app-debug.apk
```

Requirements: JDK 17+, Android SDK (compileSdk 37), Gradle wrapper included.
`local.properties` already points at the local SDK.

---

## Architecture

```
app/src/main/java/com/avatargen/studio/
├── MainActivity.kt              # single activity, 5-tab shell, persistent WebView
├── StudioViewModel.kt           # shared state: settings, models, progress
├── data/
│   ├── AvatarDatabase.kt        # SQLite (Room-style DAO; offline model cache)
│   └── TokenStorage.kt          # Keystore AES-256-GCM HF token
├── network/
│   ├── PromptEngine.kt          # prompt conditioning + Adult descriptor
│   ├── PollinationsClient.kt    # Stage 1a: free image API (no token)
│   ├── HuggingFaceRouterClient.kt # Stage 1b: FLUX.1-schnell (token optional)
│   ├── HuggingFaceZeroGpuClient.kt # Stage 2: 5-space 3D failover (Gradio REST)
│   ├── GenerationPipeline.kt    # orchestrator: 15→45→75→92→100% tracker
│   └── ApiException.kt          # exact HTTP status + server message surfacing
├── bridge/
│   ├── AvatarWebBridge.kt       # JS→Kotlin (@JavascriptInterface, throttled)
│   └── StudioViewport.kt        # WebView host + 33ms coalescing Kotlin→JS queue
└── ui/                          # theme, glass components, 5 screens, settings
```

### Viewport (assets/three_studio/)

| File | Role |
|---|---|
| `index.html` | importmap, loader HUD, WebGL/JS error surfacing |
| `js/studio_core.js` | renderer, OrbitControls (damping .08, 0.4–5.0 m), procedural male/female mannequin, `StudioCmd` API, context-loss recovery, procedural animations, morph/material/bone commands |
| `js/vrm_editor.js` | GLTF/VRM pipeline (`@pixiv/three-vrm` 3.6.1, lazy-loaded) + mesh/skeleton optimization |
| `js/exporter.js` | GLB/OBJ serialization → base64 → app `exports/` folder |
| `js/{sculpt,rig_gizmo,wardrobe}_*.js` | Phase 3/4 extension points |
| `libs/` | three 0.160 + jsm addons, vendored (fully offline) |

Kotlin ↔ JS contract: `window.AndroidBridge.postMessage(json)` (ready / stats /
thumbnail / error / loaded / export) and `window.StudioCmd.*` (loadUrl, loadBase,
cameraPreset, lightingPreset, wireframe, applyMorph, setMaterialColor,
setBoneRotation, playAnimation, capture, stats, exportScene).

---

## Generation pipeline (spec 1.2)

**Stage 1 — reference image**
1. `Pollinations.ai` — no token, verified live
2. HF Router `FLUX.1-schnell` — fallback (works better with a token)

**Photo bypass:** *Upload Photo (Skip Image API)* sends your image straight to
Stage 2 — zero image-API dependency.

**Stage 2 — image → 3D** (Gradio REST against free ZeroGPU spaces, automatic
failover; Avatar mode tries Hunyuan first, Object mode tries TRELLIS first):

| # | Space | Notes |
|---|---|---|
| 1 | `tencent/Hunyuan3D-2.1` | textured GLB (verified end-to-end) |
| 2 | `tencent/Hunyuan3D-2` | shape-only fallback (`shape_generation`) |
| 3 | `microsoft/TRELLIS` | |
| 4 | `stabilityai/stable-fast-3D` | |
| 5 | `stabilityai/TripoSR` | |

Protocol (validated live): `/config` → `api_name→fn_index` map + **true input
lists** (incl. hidden `gr.State`) → `/upload` → `POST /queue/join` →
`GET /queue/data` SSE (`estimation`/`process_started`/`process_completed`) →
`GET /file=<path>` download. Every attempt's exact HTTP status and server
message is surfaced in the UI — nothing is masked.

### Adult / 18+ mode

Settings → **Adult 18+ Descriptor** (Avatar mode): appends a fixed detail
suffix to the *conditioning* string only. The user's prompt is always sent
verbatim — nothing is censored, filtered or rewritten by the app.

### Optional HF token

Settings → token is stored in the **Android Keystore** (AES-256-GCM), sent
only as `Authorization: Bearer` to Hugging Face. It raises ZeroGPU limits and
enables the Router fallback; the whole pipeline runs without it.

---

## Offline cache

| Path | Contents |
|---|---|
| `filesDir/models/` | generated `.glb`/`.vrm`/`.obj` + base models |
| `filesDir/thumbs/` | viewport PNG thumbnails (carousel) |
| `filesDir/../../exports/` (`getExternalFilesDir`) | exported GLB/OBJ |

Saved models load through the local WebView asset handler
`https://appassets.androidplatform.net/files/models/…` — no network needed
after generation.

---

## Roadmap

- **Phase 3** — sculpt brushes, multires, IK, AnimationMixer + Mixamo map
- **Phase 4** — garment meshes, cloth sim, AR try-on
- **Phase 5** — Blender headless backend, remesh/LOD, FBX/USDZ, Cloudflare R2
