---
title: Synthetic Views
date: 2026-11-30
updated: 2026-12-04
status: active
tags:
  - project
  - robotum
  - lerobot
  - novel-view-synthesis
aliases:
  - Synthetic viewpoint augmentation
  - SynthView
repo: ~/synthetic_views
dataset_source: RoboTUM/test-dk1-cube-stacking-ar
dataset_output: muacha/test-dk1-cube-stacking-ar-synthview
report: https://claude.ai/artifact/Lg6mcxxDJLpPcpK1wXbyb4
---

# Synthetic Views

Augment LeRobot v3 datasets with **synthetic third-person camera viewpoints**, so policies don't overfit to one camera placement.

> [!abstract] Goal
> Train **cross-embodiment / cross-setup policies** (DK-1, bimanual SO-101) that are robust to where the third-person camera is mounted. To get there, re-render existing episodes from cameras that were never physically there.

## Status (2026-12-04)

> [!success] Working pipeline
> **Depth warp + static background plate + LaMa fill**, re-distorted to the real fisheye lens. It beat SEVA and LagerNVS on sharpness, speed and temporal stability. See [[Method Comparison]] and [[Depth Warp Pipeline]].

- Augmented dataset pushed **private** to HF with licence `cc-by-nc-4.0`: [muacha/test-dk1-cube-stacking-ar-synthview](https://huggingface.co/datasets/muacha/test-dk1-cube-stacking-ar-synthview)
  - 15 episodes (3 originals + 4 synthetic head views each), 10,400 frames, 196 MB
- Report: [DK-1 Synthetic Viewpoints](https://claude.ai/artifact/Lg6mcxxDJLpPcpK1wXbyb4)
- Code: `~/synthetic_views` (see its `README.md`)

> [!warning] Main open issue
> The near-field robot arm still shows artefacts: dark or hallucinated sheets where monocular depth smears the arm's edges and cable sleeve. The planned fix is robot-aware depth from the URDF plus joint states; see [[Calibration Plan]].

## Constraints (agreed 2026-11-30)

- **Camera scope:** the head (third-person) cam only, with moderate changes: yaw ±8–30°, pitch −10…+15°, zoom 1.0–1.25. Wrist cams stay unchanged.
- **Output:** a report plus an augmented LeRobot v3 dataset, pushed to the HF Hub (private).
- **Licences:** auto-accept model licences/EULAs is OK. Outputs are non-commercial because of UniK3D (CC-BY-NC 4.0).
- **Hardware:** RTX A3000 12 GB laptop, ~30 GB RAM, root disk usually ~97% full. See [[Lessons Learned]].

## Source dataset

`RoboTUM/test-dk1-cube-stacking-ar`: 3 episodes, 2080 frames, 30 fps, 640×480, AV1.
- `head`: static, fisheye, ~92° hFOV
- `left_wrist` and `right_wrist`: fisheye, ~115° hFOV
- No calibration was available, so it was self-calibrated (see [[Depth Warp Pipeline#1. Self-calibration]]).

![[dataset.jpg|700]]

## Notes in this project

- [[Depth Warp Pipeline]]: how the chosen method works
- [[Method Comparison]]: SEVA vs LagerNVS vs depth warp, with numbers
- [[Calibration Plan]]: what to calibrate to improve the current best method
- [[Next Steps]]: roadmap and tasks
- [[Lessons Learned]]: gotchas, bugs and the crash post-mortem

## Related projects

- [[Embodiment-Free Sim]]: MuJoCo DK-1/SO-101 sim and the robot-masking pipeline (started 2026-12-04)
