---
title: Robot Models and Rigs
date: 2026-12-04
tags:
  - simulation
  - mujoco
  - calibration
  - dk1
  - so101
---

# Robot Models and Rigs

Robot models, the canonical TCP, the four rigs and the board-free calibration of the real DK-1 rig for [[Embodiment-Free Sim]]. Code: `~/RoboTUM/robotum_sim/{robots,scene,cameras}`.

## Robot models

| | DK-1 | SO-101 |
|---|---|---|
| Source | `~/trlc-dk1` URDF → MJCF via `scripts/convert_dk1_urdf.py` (GLBs split per colour into OBJs) | MuJoCo Menagerie `robotstudio_so101` (Apache-2.0) |
| DOF | 6 + 2 coupled prismatic fingers | 5 + rotary jaw |
| Native state | `left_joint_1.pos` … `left_gripper.pos` (14-D, as in the real dataset) | `left_shoulder_pan.pos` … (12-D) |
| Gripper `g` | 0 = open, 1 = closed. Finger travel 4.1 cm at g=1 (4.7 rad × 8.75 mm gear, as in the real driver) | jaw 0.9 → −0.17 rad |
| Aperture | 8.1 cm → 0 | 7.2 cm → 0.5 cm (lookup table measured from the MJCF) |
| Servos | position actuators, kp 400–500 (J1–3) / 50–120 (J4–6), + `gravcomp` | Menagerie STS3215 gains + `gravcomp` |
| Top-down reach (radius from base) | 0.06–0.50 m up to z = 0.14 | 0.10–0.30 m at z = 0.02; 0.18–0.22 m at z = 0.10; none at 0.14 |

> [!info] Canonical TCP (identical meaning for both robots)
> z = approach (out of the gripper), x = closing axis, y = towards the wrist camera. Origin = grasp centre.
> EE state/action per arm = pos (3) + rot6d (6) + closure c = 1 − aperture / 8 cm → **20-D** for two arms.
> SO-101 has a fixed jaw: grasps shift the TCP so the fixed jaw descends 6 mm from the object face.

## Rigs (`robotum_sim/robots/rigs/*.yaml`)

World = task frame: origin on the table top at the workspace centre, x right as seen from the head cam, y away from it, z up.

- **`dk1_matched`**: the real RoboTUM DK-1 rig, fitted by silhouette calibration (below).
- **`so101_matched`**: placeholder geometry until the real SO-101 rig is measured.
- **`dk1_common` / `so101_common`**: the shared "common stage" for cross-embodiment experiments. Table, head camera, lenses, objects and workspace (x ±0.18, y ±0.05 m) are identical; only the arms and their base poses differ (DK-1 bases ∓0.25/−0.28, SO-101 ∓0.15/−0.17).

All rigs use the real KB fisheye intrinsics from [[Depth Warp Pipeline#1. Self-calibration]] (`calib_*.json`). MuJoCo renders an oversampled pinhole canvas, which is remapped to the KB lens. Max ray angle is 54° for the head and 66° for the wrists, so no cubemap is needed. A cubemap path exists for wider lenses.

![[sim_cams_dk1_common.jpg|700]]

## Silhouette calibration of the real DK-1 rig (2026-12-04)

`scripts/silhouette_calibrate.py`: CMA-ES over head-cam pose (6), both base poses (x, y, yaw) and base height (13 params). It maximises the IoU between FK-rendered robot silhouettes and real robot masks (|frame − per-episode median plate| + dark pixels) on 36 frames.

- IoU 0.08 → **0.43**. The ceiling comes from the noisy real masks (silver links on a white table), not the fit; the overlays line up well.
- Head cam **0.55 m** above the table, not the 0.82 m that UniK3D estimated: monocular scale was off by ~1.5×.
- Bases: left (−0.28, −0.44), right (0.35, −0.39); right yaw 99.6° vs left 90.2°.

![[calib_silhouette_fit.jpg|600]]

Sim (right) vs real (left) with the fitted rig, real joint states replayed:

![[head_matched_vs_real.jpg|600]]

> [!warning] Wrist cams
> The sim finger silhouettes sit ~10–20 px lower than in the real wrist images, so the URDF camera mount is slightly off. TODO: fit the wrist mount (hand-eye from finger silhouettes) the same way.

![[wrist_check.jpg|400]]

## Tasks

- [ ] Fit the wrist-cam mounts from finger silhouettes
- [ ] Replace with the ChArUco calibration once done ([[Calibration Plan]])
- [ ] Measure the real SO-101 rig and fill in `so101_matched.yaml`
