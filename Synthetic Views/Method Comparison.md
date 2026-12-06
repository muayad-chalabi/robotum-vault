---
title: Method Comparison
date: 2026-11-30
tags:
  - results
  - novel-view-synthesis
  - synthetic-views
---

# Method Comparison

For [[Synthetic Views]]. Tested on frame 120 of episode 0 at yaw −20°, on an RTX A3000 12 GB laptop.

| Method | Speed | Agreement with warp (PSNR, valid px) | Temporal | Verdict |
|---|---|---|---|---|
| **[[Depth Warp Pipeline\|Depth warp + plate + LaMa]]** | ~0.2 s/frame depth + ~0.05 s/view | reference | flicker 1.47 (real cam 0.76) | ✅ chosen |
| LagerNVS general-512 (posed, 1 view) | **0.24 s/view** at 512×384 | **22.2 dB** at k=6 units/m | deterministic | too blurry on the robot |
| SEVA v1.1 (img2img, low-VRAM) | ~75 s/frame for 4 views (768×576) | 12.2 dB at k=0.25 units/m | independent samples, flickers | impractical |
| Warp + LagerNVS fill | warp + 0.24 s/view | – | static fill | ≈ LaMa at ±30° |

> [!info] Metric scale
> Neither SEVA nor LagerNVS knows metric scale from a single image. A units-per-metre factor `k` was swept and scored against the depth warp on the pixels the warp actually observes.

## SEVA (Stable Virtual Camera)

- Needed `lowvram_mode` offloading (peak 10.3 GB) and a VAE mirror, because the SD-2.1 repo was removed from HF.
- It falls apart into saturated blobs as camera motion grows, and is out of distribution for this cluttered, wide-FOV robot scene.
- About 40 h per view for this tiny dataset. Its weights were deleted to free disk (re-downloadable).

![[seva_scale.jpg|700]]

## LagerNVS (Oxford VGG + Meta)

- Gated, with manual approval (granted 2026-11-30).
- Identity reconstruction: 37.2 dB in posed mode with the true K.
- Geometry is right, but the near-field arms and cubes smear. A policy needs exactly the gripper–cube detail it loses.
- A good candidate once **multi-view posed** input exists (head + wrists after hand-eye calibration). See [[Calibration Plan]].

![[lager_scale.jpg|700]]

## Hole filling A/B

LaMa (left) vs LagerNVS fill (middle) vs LagerNVS alone (right):

![[fill_ab.jpg|700]]

## Takeaway

> [!tip]
> For a **static** third-person camera: geometry first, and generative models only for the gaps no camera ever saw.
