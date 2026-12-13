# DuyNamHub FPS Test

Separate test build based on DuyNamHub v1.1.40. The main DuyNamHub repository is unchanged.

Performance changes:
- Keep chest models without a proximity prompt eligible for interaction attempts.
- Stop a chest chain immediately when a visit fails; count repeated failures toward the 12-attempt skip.
- Cache the chest target list for 0.75 seconds to reduce repeated full-world scans.
- Disable verbose Auto Pickup Gear debug output by default.
- After clearing a Soul Prison, hold near it and sweep loot for up to 5 seconds within 180 studs, using bounded pickup passes.
- On each Join Mines visit, stream and scan the mineshaft for a King's pickaxe; try the existing gear pickup flow when found.

Use `DuyNamHub.lua` for the test build.
