# G1277: Kinetic Heliostat

A single-file HTML5 Canvas + JavaScript puzzle/reflex game. Align the heliostat mirror so the reflected sunbeam stays locked on the moving solar collector(s), crank wind energy to prevent stalling, and adapt as gravity rotates 90° clockwise after every fifth action.

## Play Online (GitHub Pages)

Once pushed to GitHub and Pages is enabled, the game runs directly in your browser at:

```text
https://<your-username>.github.io/<your-repo-name>/
```

The included `.github/workflows/pages.yml` automatically deploys this site to GitHub Pages whenever you push to `main`. You can also enable **Settings → Pages → Source: Deploy from a branch (`main`, `/ (root)`)**.

## Run Locally

No build step, npm install, or backend is required:

1. Open `index.html` directly in any modern browser, **or**
2. Open this folder in VS Code and launch `index.html` with **Live Server**.

## Features

- **Two playable levels**:
  - **Level 1**: One moving collector (60s gust-lull timer).
  - **Level 2**: Two collectors across split lanes (75s gust-lull timer).
- **Accurate reflection physics**: Incoming sunlight bounces across the true mirror normal while the mirror surface stays perpendicular to the normal.
- **Gravity shift mechanic**: Every 5 player actions rotates gravity 90° clockwise (`↓ → ← → ↑ → →`), altering collector drift and wind particles.
- **Wind-energy crank**: Tap or hold `Space` / **Crank** to replenish wind energy before friction and wind loss stall the mechanism.
- **Responsive controls**: Works with keyboard, mouse, touch, and HiDPI displays.

## Controls

| Action | Input |
| :--- | :--- |
| Rotate mirror CCW | `A`, `←`, button, or click left half of canvas |
| Rotate mirror CW | `D`, `→`, button, or click right half of canvas |
| Crank wind energy | `Space` (tap/hold) or **Crank** button |
| Select level | `1` / `2` or level buttons |
| Pause / resume | `P` or **Pause** button |
| Restart level | `R` or **Restart** button |

## Fixes Applied Over Original PDF Listing

- Fixed mirror orientation so the reflective surface is drawn perpendicular to the mirror normal instead of parallel to it.
- Fixed reflected beam rendering to compute true law-of-reflection rays instead of drawing along the normal.
- Fixed vector-bisector normal calculation to avoid angle wrap-around bugs and expanded the angle clamp so Level 2's upper collector is always reachable.
- Fixed canvas mouse click split to use the true horizontal midpoint (`W / 2`).
- Fixed Level 2 collector deadlock by latching collectors at `100%` once fully charged (while uncharged collectors still decay when unlit), so Level 2 is fairly winnable.
- Smoothed the gravity-shift wave so collectors glide instead of snapping instantaneously when gravity rotates.
- Fixed crank message overwrite so gravity-shift notifications remain visible on every 5th action.
- Reset the Pause button label when restarting or switching levels while paused.
- Fixed `"HEliostat"` label typo, added smooth hold-to-repeat controls, HiDPI scaling, split-lane guides, animated crank wheel, energy/progress bars, and accessible status updates.
