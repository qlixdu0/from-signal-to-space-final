# From Scent to Signal to Space — WebXR prototype

Dania · Experimental Workshop

An interactive spatial field of continuous rose ribbons, lavender rhythmic axes, and tangerine porous pockets. The desktop prototype and immersive VR share the same geometry, 138-row EEG dataset, timeline, data normalization, controls, and scent-driven reach behavior. No room, floor, or enclosure is added.

## GitHub Pages deployment

1. Extract this ZIP. The files `index.html`, `README.md`, `.nojekyll`, and `THIRD_PARTY_LICENSES.txt` must be at your repository root (not inside an extra folder).
2. Create a repository on GitHub. Use **Add file → Upload files**, upload the extracted files, and commit to the `main` branch. Ensure you include the hidden `.nojekyll` file if your file manager hides it.
3. Open the repository's **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**, then `main` and `/ (root)`. Click **Save**.
4. When deployment finishes, select **Visit site**. The published address normally looks like `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`.
5. Open that HTTPS address in Meta Quest Browser (or a compatible immersive WebXR browser). Select **Enter VR** and allow the browser's requested permissions. If you want to use hands, enable hand tracking in the headset settings. Touch controllers also work.

There is no npm install, build step, CDN, or external JavaScript dependency. The Three.js r160 ES module is embedded in the HTML. For desktop use, open `index.html` directly in a WebGL-enabled browser. For immersive mode, use a secure HTTPS webpage and a compatible browser/headset. The VR session may fall back to controllers if hand tracking is unavailable.

**Privacy:** Your recorded EEG indicator data is included inside `index.html`. A public GitHub repository or public Pages site makes the file and data accessible to others. Publish only if that is acceptable. No personal data is sent to a service by this prototype.

## In VR

The head-following EEG panel shows raw, normalized, and smoothed values, actual scent events, and the interaction timeline. Aim at a button and pinch or press the trigger. Use **Controls** for individual scent jumps, overview, walk, inhale, clearance, intensity, and exit.

| Action | Tracked hands | Touch controllers |
| --- | --- | --- |
| Activate a panel button | Aim/pinch; direct fingertip interaction when near | Point and press trigger |
| Scrub timeline | Pinch and move over time strip | Hold trigger and aim across time strip |
| Glide forward/back | Distant right/left pinch (not on geometry or UI) | Left stick forward/back |
| Play/pause | Panel button or both distant pinches | Panel button or thumbstick click |
| Strafe | Physically move within safe tracking area | Left stick left/right |
| Float up/down | Controls → Float ↑ / Float ↓ | Right stick forward/back |
| Turn | Look naturally | Right stick left/right (30° snap turns), plus natural head turning |
| Pull rose contours | Pinch near the pink ribbons, move, release | Aim and hold trigger or grip, move, release |
| Pull lavender axes | Same pinch action; movement is constrained to world X and Y | Same trigger/grip action; X/Y only |
| Open tangerine holes | Hover fingertip near a hole, or aim toward it | Hover controller ray on a hole, without pulling |
| Inhale pulse | Bring wrist close to headset, or select Inhale | A/X, bring controller near headset, or select Inhale |
| Freeze/resume motion | EEG panel Freeze/Unfreeze | EEG panel Freeze/Unfreeze |
| Reset position/time | EEG panel Reset | EEG panel Reset |
| Menu | EEG panel Controls | EEG panel Controls or B/Y |
| Exit | Controls → Exit VR or headset system menu | Controls → Exit VR or headset system menu |

When you release a rose/lavender pull, it springs back. Tangerine apertures contract when you move away and cannot be pulled. Start in **Walk**, select any scent jump from **Controls**, then close the menu to keep the central view clear. As a fallback, turn **Pull** on in the menu to use pointed hand pinches on rose/lavender lines outside direct reach; turn it off to make distant pinches glide normally.

**Comfort:** Taking your first tour seated or standing still is fine: use virtual glide, not physical walking beyond your safe boundary. Start with slow manual gliding, pause whenever needed, and use snap turns. If the headset has trouble rendering, exit VR and set **Mapping → VR render resolution → Performance** before entering again. Balanced is default.

## Desktop controls (unchanged)

- W/S or Up/Down: glide along elapsed time; A/D or Left/Right: strafe; Q/E: float down/up; Shift: faster keyboard motion.
- Mouse drag empty space: look/orbit; wheel: glide time/zoom overview; Shift+drag: scrub time.
- During rose or lavender exposure, drag near colored lines to pull; lavender remains X/Y-only. Enable **Pull** to pull either line system at other times.
- Hover over orange tangerine holes to widen them (no click or pull); move away to close.
- Space or **Inhale**: inhale pulse. P: play/pause. F: freeze.
- **Play**, **Reset position**, **Freeze**, time scrubber, **Pause at scents**, **Walk**, **Overview**, **Mapping**, and five scent jump buttons are also available onscreen.

## Timeline and data integrity

All three systems remain in the spatial field throughout the cycle. The scent in the corresponding exposure window becomes colored and concentrated in front of the viewer for easier interaction.

| Recorded event | Time (s) |
| --- | --- |
| Baseline | 0–7.30 |
| Rose exposure 1 | 7.30–15.48 |
| Rose exposure 2 | 21.80–27.25 |
| Lavender exposure 1 | 47.25–66.25 |
| Lavender exposure 2 | 98.22–103.04 |
| Tangerine exposure | 135.57–136.00 |
| Tangerine interaction extension (design only) | 136.00–144.00 |

The intervals between exposures represent scent removal. The 8-second tangerine interaction extension retains the last recorded EEG sample at 136 s and is deliberately identified separately from the experimental timeline. There are no fabricated measurements. Pause at scents defaults to on, making the short exposures easy to interact with. Disable it to play continuously.

The EEG indicators drive rose bloom/spacing (meditation), lavender intervals/drift (attention and arousal), and citrus apertures/spread (calm and attention). Invalid samples hold the last valid reading, and the causal smoothing/dead-zone filter avoids jitter. The repeated valid plateau is flagged as such, not removed. These indicators are device-reported values rather than measured EEG band-power frequencies.

## Browser compatibility and verification

The standalone project is intended for current Chromium-based browsers with WebGL, and immersive WebXR on compatible devices such as the Quest family. The desktop scene and shared VR panel actions were tested in a desktop Chromium environment; physical headset tracking, headset performance, and controller mappings have not been hardware-tested. The optional hand-tracking permission is device/browser dependent.

Useful references:
- [GitHub Pages: configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [MDN: XRSystem.requestSession](https://developer.mozilla.org/en-US/docs/Web/API/XRSystem/requestSession)

Third-party attribution for the embedded Three.js module is in `THIRD_PARTY_LICENSES.txt`.
