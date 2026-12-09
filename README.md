# tv-girl-ascii

Real-time HTML5 Canvas ASCII animation and procedural Web Audio visualizer inspired by **TV Girl** (*French Exit* / *Who Really Cares*). Built as a zero-dependency, self-contained single-page web app (`index.html`) that transforms a monochrome red source photo into a dual-lit pink and blue breathing embrace with film grain, phosphor bloom, and audio-reactive lighting.

---

## Concept & Visual Design

TV Girl's visual identity pairs nostalgic mid-century photography with stark black shadows and saturated pink/blue spotlighting. This project bridges two aesthetics from a single source frame:

- **Pink & Blue Split Lighting (*Who Really Cares* mode — default):** Separates the embracing couple across a curved spatial boundary so the left figure and fingers are bathed in cobalt/electric blue while the right figure's smiling face, hair, and shoulder glow hot rose-pink, blending smoothly across the center shadow.
- **Original Red (*French Exit* mode):** Preserves the raw crimson-on-black monochrome photograph with pulsing luminance and film grain.
- **Subtle Living Motion:** Rather than rapid frame cuts, the animation uses a seamless 20-second loop (`4` slow breaths) with chest expansion, gentle head-tilt rotation, out-of-phase pink/blue light breathing, and 12 fps film grain shimmer.

---

## Project Elements

| File | Purpose |
| :--- | :--- |
| `index.html` | Self-contained HTML5 Canvas renderer, color-grading shader-like CPU pipeline, Web Audio lo-fi synthesizer, and interactive HUD controls. Embeds `tv girl.jpg` as a Base64 Data URL so it runs offline via `file://` without tainted-canvas CORS errors. |
| `tv girl.jpg` | Source reference portrait (`425 × 427` RGB crimson-on-black photo). Also serves as the visual backup and reference asset in the repository. |
| `README.md` | Architecture, rendering math, audio synthesis pipeline, and usage guide. |

---

## Technical Architecture

### 1. Image Preprocessing & Border Cleanup (`prepareImage`)
When the default image or any user-uploaded image loads, an offscreen `<canvas>` extracts raw RGBA pixels and normalizes the working buffer:
1. **Border Stripping:** Crops a `6 px` outer margin (when `min(width, height) >= 200`) and zeros out neutral white/gray corner pixels within `8–10 px` of the edges (`min(g, b) > 0.04` and `r - min(g, b) < 0.25`) to prevent rounded-corner JPEG artifacts from rendering as bright border characters.
2. **Auto-Headroom Crop:** Scans rows from the top to locate the first lit pixel (`lum > 0.06`). If dark headroom exceeds `10%` of image height, it trims excess black space (`cy0 = firstLit - 0.06 * ch`, horizontal bounds `4%` to `98%`) so the couple fills the viewport.
3. **Working Buffer:** Downscales cleanly to a `480 px` max-dimension `Float32Array` buffer (`rawBuf`) for fast per-frame bilinear lookups.

### 2. Dual-Spotlight Color Grading (`pinkMask`, `blueMask`, `pbBuf`)
The engine supports both already-colored photos and monochrome source images:
- **Native Split Detection:** Computes mean `|R - B|` across lit pixels and the 95th percentile of the Blue channel (`sepSum / n > 0.06 && p95(b) > 0.35`). If native pink/blue separation already exists (e.g., an uploaded *Who Really Cares* cover), it preserves native colors and derives lighting masks from `(R - B) * 3` and `(B - R) * 3`.
- **Procedural Dual-Spotlight Mapping (used for `tv girl.jpg`):**
  - Extracts weighted luminance: `lum = ((0.76 * R + 0.24 * max(G, B) - 0.015) / 0.96) ^ 0.90`.
  - Computes a piecewise seam curve across normalized `(nx, ny)` coordinates:
    - Upper hair (`ny < 0.19`): `seam = 0.58`
    - Face / jawline curve (`0.19 <= ny < 0.36`): `0.58 -> 0.42`
    - Torso / shoulder ridge (`ny >= 0.36`): `0.39 + 0.05 * clamp((ny - 0.36) / 0.42)`
  - Blends spotlights with a logistic sigmoid `1 / (1 + exp(-(nx - seam) / width))` (`width = 0.032` near the face, `0.046` across the body) and applies highlight bloom (`((lum - 0.62) / 0.38) ^ 1.35`) shifting bright peaks toward soft rose-white and sky-cyan.

### 3. Adaptive Grid & `3×3` Subpixel Supersampling (`rebuildGrid`)
- **DPI & Aspect-Ratio Lock:** Caps `devicePixelRatio` at `2`, sets font size dynamically (`clamp(min(vw, vh) / 74, 7, 10.5)` px), and measures monospace glyph metrics (`measureText("M").width * 1.04` horizontally, `fontPx * 1.12` vertically) so the aspect ratio matches the source image at any window size.
- **Supersampled Grid:** Allocates a `3×3` subpixel sampling grid (`SUB = 3`, `9` fractional samples averaged per ASCII cell) into typed `Float32Array` buffers (`gridX`, `gridY`, `headW`, `sampleRGB`) to keep slow sub-pixel motion crisp and tear-free.

### 4. Seamless 20-Second Kinematics & Bilinear Sampling (`render`)
Every frame evaluates at loop time `t ∈ [0, 20.0)` seconds:
- **Breathing Curve:** `br = 0.5 - 0.5 * cos(2π * 4 * t / 20)` produces 4 smooth `5 s` inhale/exhale cycles per loop.
- **Chest Swell:** Radial inverse-zoom around `CHEST = [0.593, 0.822]` (`sc = 1 + 0.014 * br`) with subtle `3.5 * br` vertical translation.
- **Head Tilt:** Elliptical falloff mask centered at `HEAD_C = [0.785, 0.238]` (`HEAD_R = [0.339, 0.284]`, exponent `0.7`) rotates her head gently (`θ = -0.020 * br * headW`) around `NECK = [0.652, 0.358]` on each inhale.
- **Alternating Spotlight Swell:** `lp = 0.22 * sin(2π * 2 * t / 20)` drives out-of-phase pink vs. blue intensity (`1 + lp * pink - lp * blue + audioPulse`) twice per loop.
- **Bilinear Lookup:** Samples warped coordinates `(ux - 0.5, uy - 0.5)` with clamped four-neighbor interpolation.

### 5. Film Grain, Glyph Mapping & Phosphor Bloom
- **Deterministic Film Grain:** A seeded linear congruential PRNG (`makeRng(29)`) pre-computes `24` noise frames cycled at `12 fps` (`floor(t * 12) % 24`), adding subtle grain (`0.055 * (grain - 0.5)`) only where luminance exceeds `0.06`, plus per-cell micro-jitter.
- **48-Step Luminance Ramp:** Maps cell density `(0.015 + 0.65 * boost^1.02)` (skipping dark noise below `0.028`) onto:
  ```text
   .'`,:;-~i!l+rcvxzXYUJCLQ0OZmwqpdbkhao#MW&8%B@$
  ```
  with gamma-lifted 24-bit RGB output (`channel^0.72 * 388`, clamped `0..255`).
- **Quarter-Res Bloom Pass:** Copies the rendered ASCII frame onto a `0.35×` resolution offscreen canvas (`glowCanvas`) with a `6px` Gaussian blur and composites it back with `globalCompositeOperation = "lighter"` (`alpha = 0.28 + audioPulse * 0.45`).

### 6. Web Audio Engine & Audio-Reactive Glow
Clicking **`♪ Music`** (or pressing `M`) unlocks `AudioContext` synchronously inside the user gesture and routes audio through a `64`-bin `AnalyserNode`:
1. **Custom Track / `lovers-rock.mp3` Auto-Detection:**
   - Probes `./lovers-rock.mp3` (with a `450 ms` timeout fallback) when first toggled, or plays any local `.mp3`/`.wav`/audio file chosen via **`Song`** (`URL.createObjectURL`).
   - Attaches `MediaElementAudioSourceNode` on HTTP(S) / Blob URLs for FFT reactivity while safely bypassing `MediaElementSource` on raw `file://` audio paths to prevent CORS muting.
2. **Built-In Lo-Fi Synth Fallback (`startSynthLoop`):**
   - Generates a 4-bar nostalgic chord progression (`Abmaj7` → `Fm7` → `Ebmaj7` → `Dbmaj7`, `2.5 s` per bar) using low-pass filtered `sine` bass (`420 Hz`) + detuned `triangle` pads (`920 Hz`).
   - Adds per-voice `0.45–0.65 Hz` LFO pitch wobble (`±6.5 cents` tape-wow), sparse `sine` bell melody notes (`Eb5`, `C5`, `Bb4`, `Ab4`), a `370 ms` low-passed feedback delay (`0.28` feedback, `1100 Hz`), and a looping 3-second bandpass-filtered (`1300 Hz`) brown-noise vinyl crackle layer.
3. **Audio-Reactive Luminance (`getAudioEnergy`):** Averages the lowest `10` FFT frequency bins (`0..0.16`) to gently pulse character brightness and phosphor bloom in sync with the music.

---

## Controls & Usage

Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari) or host via GitHub Pages.

| Control | Key | Action |
| :--- | :---: | :--- |
| **♪ Music: Off / On** | `M` | Plays `./lovers-rock.mp3` (if present), your loaded song, or the built-in lo-fi synth. |
| **Song** | — | Pick any `.mp3`, `.wav`, or audio file from your device to loop with audio-reactive glow. |
| **Pink & Blue / Original Red** | `C` | Toggle between dual-lit Pink & Blue mode and the original Red monochrome image. |
| **Pause / Play** | `Space` | Freeze or resume the 20-second breathing loop. |
| **Image** | — | Load any custom portrait image to convert and animate it in real time. |

### Adding Your Own `lovers-rock.mp3` Clip
Because the original copyrighted audio track is not bundled in this repository, place your own clipped `lovers-rock.mp3` file in the same directory as `index.html` (or select it anytime using the **Song** button).

### Hosting Live with GitHub Pages
1. Open your repository **Settings** → **Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Select branch `main` and folder `/ (root)`, then save.
