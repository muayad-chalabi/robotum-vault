---
title: Depth Warp Pipeline
date: 2026-11-30
tags:
  - method
  - novel-view-synthesis
  - synthetic-views
---

# Depth Warp Pipeline

The current best method for [[Synthetic Views]]. Code: `~/synthetic_views/src/depth_warp.py` and `src/export_dataset.py`.

```mermaid
graph LR
  A[Fisheye head frame] --> B[Undistort to full-FOV pinhole]
  B --> C[Median plate + confidence inpaint]
  B --> D[UniK3D metric depth per frame]
  C --> E[RANSAC table plane: up + pivot]
  E --> F[Orbit pose: yaw / pitch / zoom]
  D --> G[z-buffer splat of live frame]
  C --> H[Plate view + LaMa fill, once per view]
  F --> G
  F --> H
  G --> I[Composite]
  H --> I
  I --> J[Re-distort to fisheye] --> K[LeRobot v3 episode]
```

## 1. Self-calibration

- Average UniK3D per-pixel rays over 24 frames of the static head cam.
- Fit a Kannala-Brandt fisheye model: `f=326.3, cx=321.3, cy=241.1`, median residual 2.9 px, ~92° hFOV.
- Stored in `work/calib_head.json`. The wrist cams were fitted too (5–6 px residuals).

## 2. Undistort

Undistort onto a **728×552 pinhole canvas** that keeps the full fisheye FOV. A 640×480 canvas would crop the corners, which then have to be hallucinated (this was 25% → 14% of pixels for one view). Pixels outside the sensor are masked via `valid_mask`.

## 3. Background plate

- The plate is the temporal median of about 60 frames per episode, because the arms move while the room and table don't.
- Pixels where fewer than 50% of frames agree with the median (motion-blurred arm remnants, ~10%) are LaMa-inpainted.

## 4. Depth

- UniK3D-L, conditioned on the calibrated pinhole K. Create a **fresh camera object per call**; see [[Lessons Learned]].
- Per-frame depth is scale-aligned to the plate on unchanged pixels.
- Cost: ~0.2 s/frame, computed once and shared by all views.

## 5. Novel camera

- RANSAC on the plate's point cloud gives the table plane: the camera is 0.82 m above the table, tilted ~45° down.
- The pivot is where the optical axis meets the table, ~1.16 m ahead.
- Yaw rotates about the table normal and pitch about the horizontal axis; zoom scales the focal length.

## 6. Render

- **Live layer:** a z-buffered point splat of the current frame:
  - The footprint adapts to per-point magnification (up to 5 px), so close surfaces don't break into a dot lattice.
  - Two crack-fill passes.
  - Flying-pixel removal: a depth jump > 4%, a 7×7 depth range > 12%, or a grazing angle `|n·ray| < 0.25`.
- **Plate layer:** the plate rendered once per view, behind the live layer, filling disocclusions with real pixels.
- **Never-observed regions:** LaMa fill of the plate view. It is static, so it doesn't flicker.

## 7. Re-distort and export

- The pinhole render is mapped back to the head's own fisheye model (with focal × zoom), so synthetic and real frames share one lens.
- Exported via `LeRobotDataset.create` / `add_frame` / `save_episode`; wrist cams, state, action and task are copied unchanged.
- Per-episode provenance (pose, zoom, hallucinated fraction) is in `meta/synthetic_views.json`.

## Quality

- Flicker is 1.47 vs **0.76** for the real camera (mean |Δ| on still pixels, measured through the warp).
- Hallucinated pixels average **15.8%** (range 9.7–25.5%), mostly at the periphery.

![[warp_v2.jpg|700]]

### Before/after the v4 fixes (frame 300, near arm)

![[export_v3.jpg|600]]
![[export.jpg|600]]

> [!bug] Still visible
> A dark sheet under the near right arm: monocular depth smears its black cable sleeve towards the table. Fix in [[Calibration Plan#2. Head camera ↔ robot base extrinsics]].

![[export_grid.jpg|700]]
