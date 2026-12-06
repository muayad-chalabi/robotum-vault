---
title: Calibration Plan
date: 2026-12-04
status: todo
tags:
  - calibration
  - synthetic-views
  - dk1
---

# Calibration Plan

What to calibrate to improve the [[Depth Warp Pipeline]], in order of payoff.

> [!tip] One session
> A single **ChArUco board** covers steps 1 and 2, and step 3 if the wrist cams can see it.

## 1. Head camera intrinsics

- Record ~20 ChArUco/checkerboard views and fit with `cv2.fisheye.calibrate`.
- This replaces the UniK3D ray-fit estimate (2.9 px median error, worse at the edges).
- **Fixes:** stretched edges, re-distortion accuracy and the overall depth scale.

## 2. Head camera ↔ robot base extrinsics

- Put an AprilTag/ChArUco board at a known spot on the table, or touch 4–5 known points with the grippers, then solve PnP.
- **Highest-value step.** It unlocks:
  - A measured table plane, up direction and orbit pivot instead of RANSAC estimates.
  - **Robot-aware depth:** the DK-1 URDF (`~/trlc-dk1/urdf`) plus recorded joint states give exact arm geometry. Render arm depth and a mask, and replace UniK3D's depth on the arm. This removes the remaining near-arm artefacts.
  - Metric depth scale, aligned to the table and robot instead of the plate median.

## 3. Wrist cams: hand-eye calibration

- `cv2.calibrateHandEye` from ~15 poses looking at a fixed board.
- Combined with step 2, every wrist frame gets a known pose in the head-camera frame. That gives:
  - Multi-view depth refinement for the table and cubes.
  - **Posed multi-view LagerNVS** (head + 2 wrists), which should be far sharper than single view.
  - The option to perturb the wrist-camera mounts later.

## 4. Sync and exposure (cheap)

- Check that the three cameras are time-synced.
- Fix exposure and white balance. Colour drift breaks the plate and multi-view fusion.

## Tasks

- [ ] Print a ChArUco board (and measure its square size)
- [ ] Head-cam intrinsics session (~20 views)
- [ ] Board-on-table extrinsics: head cam → robot base
- [ ] Wrist hand-eye session (~15 poses per arm)
- [ ] Render arm depth from URDF + FK and plug it into `Scene.frame_geometry`
