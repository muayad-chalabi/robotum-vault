---
title: Next Steps
date: 2026-12-04
tags:
  - roadmap
  - synthetic-views
---

# Next Steps

Roadmap for [[Synthetic Views]].

## 1. Prove it helps (the real metric)

So far only image quality has been judged, not policy performance.

- [ ] Record 30–50 episodes (3 is too few to train on)
- [ ] Train the same policy (ACT / π0.5) on original vs augmented data
- [ ] Evaluate on the real robot with the head cam **physically moved** to 2–3 positions: in range (±20°) and out of range
- [ ] Plot success rate against how far the camera moved

## 2. Robot-aware depth

- [ ] Follows [[Calibration Plan#2. Head camera ↔ robot base extrinsics]]. This is the largest quality gain still available.

## 3. Temporal stability

- [ ] Video depth model (e.g. Video Depth Anything) instead of per-frame UniK3D
- [ ] Running-background plate (latest static pixels) instead of the median, to remove stale cubes in revealed areas

## 4. Augmentation design

- [ ] Sample a camera **per training batch** instead of baking 4 fixed copies: cache depth and render in the dataloader (~0.05 s/view)
- [ ] Add lighting and colour jitter on top
- [ ] Baseline: fixed viewpoint with ordinary crop/colour augmentation, to show the gain isn't just from generic augmentation

## 5. Other embodiments

- [ ] Run on a bimanual SO-101 dataset. Only the calibration and the URDF are robot-specific.
- Simulation version with DK-1 + SO-101 and embodiment masking: [[Embodiment-Free Sim]] (started 2026-12-04).

## 6. Larger viewpoint changes (>30°)

- [ ] Only here does a generative model earn its cost: posed multi-view LagerNVS (after hand-eye calibration), or video diffusion conditioned on the warped frames.

See also: [[Method Comparison]], [[Lessons Learned]].
