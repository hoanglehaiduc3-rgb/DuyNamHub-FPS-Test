# DuyNamHub FPS Test

Separate test build based on DuyNamHub v1.1.40. The main DuyNamHub repository is unchanged.

Performance changes:
- Keep chest models without a proximity prompt eligible for interaction attempts.
- Stop a chest chain immediately when a visit fails; count repeated failures toward the 12-attempt skip.
- Cache the chest target list for 0.75 seconds to reduce repeated full-world scans.
- Disable verbose Auto Pickup Gear debug output by default.

Use `DuyNamHub.lua` for the test build.
