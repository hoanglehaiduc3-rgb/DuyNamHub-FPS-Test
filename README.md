# DuyNamHub FPS Test

Separate test build based on DuyNamHub v1.1.40. The main DuyNamHub repository is unchanged.

Performance changes:
- Filter chest targets that lack an enabled ProximityPrompt.
- Stop a chest chain immediately when a visit returns false and briefly skip that chest.
- Cache the chest target list for 0.75 seconds to reduce repeated full-world scans.
- Disable verbose Auto Pickup Gear debug output by default.

Use `DuyNamHub.lua` for the test build.
