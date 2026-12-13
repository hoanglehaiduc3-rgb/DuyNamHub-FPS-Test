# DuyNamHub FPS Test

Separate test build based on DuyNamHub v1.1.40. The main DuyNamHub repository is unchanged.

Performance changes:
- Keep chest models without a proximity prompt eligible for interaction attempts.
- Stop a chest chain immediately when a visit fails; count repeated failures toward the 12-attempt skip.
- Cache the chest target list for 0.75 seconds to reduce repeated full-world scans.
- Disable verbose Auto Pickup Gear debug output by default.
- After clearing a Soul Prison, hold near it and sweep loot for up to 5 seconds within 180 studs, using bounded pickup passes.
- Core tab toggle `Search for King's Pickaxe in Mines` (on by default): only during `Open all chests`, and while the King's pickaxe is missing, visit nearby mineshafts (default radius 3,000 studs), stream the shaft, search within 900 studs of its entrance, and try the existing gear pickup flow. Each shaft is checked once per 180 seconds; independent of the Join Mines toggle.

Use `DuyNamHub.lua` for the test build.
