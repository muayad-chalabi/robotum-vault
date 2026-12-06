---
title: Embodiment-Free Sim
date: 2026-12-04
updated: 2026-12-06
status: active
tags:
  - project
  - robotum
  - simulation
  - mujoco
  - embodiment-free
aliases:
  - RoboTUM Sim
  - embomask
repo: ~/RoboTUM
---

# Embodiment-Free Sim

A MuJoCo version of the bimanual RoboTUM setups (**DK-1** and **SO-101**), with scripted experts and simulated cameras, plus **embomask**: a pipeline that removes the robot and gripper from the camera images and draws a generic virtual gripper in their place. embomask runs on sim and real data at ≥10 Hz.

> [!abstract] Goal
> Embodiment-free observations, so one policy can transfer between DK-1 and SO-101. This is the same end goal as [[Synthetic Views]], attacked from the embodiment side rather than the camera-placement side.

## Status (2026-12-06)

> [!success] Delivered
> - **6 datasets** (3 tasks × DK-1/SO-101, 60 episodes, 50/10 split, raw + embodiment-free streams + GT), public: `muacha/robotum-sim-*`
> - **6 ACT models**, public: `muacha/robotum-act-*`
> - **Code**, public: [github.com/muayad-chalabi/robotum-embodiment-free-sim](https://github.com/muayad-chalabi/robotum-embodiment-free-sim)
> - **Real inference pipeline** `scripts/run_real.py`: 12.1 Hz at p95 with 3 cams (dry run on real DK-1 data)
> - **Result:** mean 23 % in-embodiment vs 7 % zero-shot. Bar lift SO-101→DK-1 transfers at 40 % (vs 50 % in-embodiment). The wrist-camera mount is the main leak (head-only ablation: DK-1→SO-101 0 % → 30 %).

Full details and next steps: [[Agent Handover]].

## Decisions (2026-12-04)

- **Observation:** the robot is inpainted out, then a canonical two-finger gripper is rendered at each TCP pose with its normalised opening.
- **Tasks:** bimanual cube stacking, peg insertion, bimanual bar lift.
- **Cameras:** head + both wrists (the real DK-1 rig) go through the pipeline.
- **Evaluation:** cross-embodiment ACT test, DK-1 sim ↔ SO-101 sim, with EE-space actions.

## Notes in this project

- [[Sim Plan]]: the full phased plan, runtime budget, risks and verification
- [[Robot Models and Rigs]]: models, canonical TCP, rigs, silhouette calibration
- [[Sim Lessons Learned]]: MuJoCo, expert and pipeline-operation gotchas
- [[Agent Handover]]: entry point for agents (where things are, commands, results, open work)
- [[Cross-Embodiment Transfer]]: steps taken so far to improve transfer, and future steps

## Related

- [[Synthetic Views]]: the camera intrinsics (`calib_*.json`), the background-plate code and the real DK-1 dataset are reused from there
- [[Calibration Plan]]: real head/wrist calibration is needed for the FK masks on real data
