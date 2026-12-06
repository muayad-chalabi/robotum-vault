---
title: Cross-Embodiment Transfer
date: 2026-12-06
status: active
tags:
  - cross-embodiment
  - embodiment-free
  - roadmap
  - results
aliases:
  - Transfer steps
---

# Cross-Embodiment Transfer

What has been done so far to make a policy trained on one robot (DK-1 or SO-101) work zero-shot on the other, and what to try next. Part of [[Embodiment-Free Sim]]; numbers come from [[Agent Handover#Results (final, 2026-12-06)]].

> [!abstract] Where we stand (2026-12-06, sim)
> Mean success is 23 % in-embodiment vs 7 % zero-shot over 3 tasks × 2 robots. On bar lift, the SO-101 policy transfers to DK-1 at 40 % (vs 50 % in-embodiment). The DK-1 policy does not transfer (0 %) with all cameras, and transfers at 30 % with the head camera only.

![[results.png|700]]

## Steps taken so far

### Representation: remove the embodiment from what the policy sees and does

1. **Shared action and state space (canonical TCP).** Every robot exposes the same tool-centre frame: z approach, x closing axis, y towards the wrist camera, origin at the grasp centre. State and action per arm are position + 6D rotation + closure (`1 − aperture / 8 cm`), 20-D for two arms, in a task frame centred on the workspace. Each robot maps actions to joints with its own IK (mink). The policy never sees joint angles.
2. **embomask: embodiment-free images.** The robot is masked using forward kinematics of the measured joint state through the calibrated fisheye lens (S1), with the mask dilated (S2). The holes are filled from a running background plate on the static head camera and by push-pull inpainting on the wrist cameras (S3). A canonical two-finger gripper is drawn at each TCP with the true metric opening (S4). The pipeline uses only RGB + joint state + calibration, so the same code runs on sim and real.
3. **Train = deploy for the observation pipeline.** embomask runs *online during data generation* with exactly the deployed configuration (320×240, `work_scale 0.5`), so policies are trained on the very images they will see at inference.
4. **Common stage.** Both robots work on an identical table, head camera pose, lenses, objects and workspace; only the arms and their base positions differ. This isolates the embodiment from the setup.
5. **Objects and workspace sized for both robots.** Placements lie inside the shared reachable band (SO-101 reaches only 0.10–0.30 m top-down), object sizes fit both grippers, and transport heights stay ≤ 8–10 cm.
6. **Demos inside the shared feasible set.** Experts use top-down, yaw-only grasps plus a per-waypoint tilt search, so DK-1 demos stay within what the 5-DOF SO-101 can execute. Fixed-jaw grasp offsets are handled per robot (TCP shift so the SO-101's fixed jaw has 6 mm clearance).
7. **Domain randomisation.** Per episode: colours, lights, robot brightness, head camera ±3 cm/±3°, wrist mounts ±2 mm/±1°, camera gamma/white balance/noise/blur/vignetting.

### Diagnosis and evaluation

8. **Closed-loop evaluation on held-out scenes.** Each model runs on both robots on the 10 test scenes of the target dataset, recreated exactly (same seeds, randomisation and camera noise), with embomask in the loop.
9. **Stage-wise metrics** (e.g. A lifted → A at spot → stacked) that compare progress in-embodiment vs zero-shot even when full success is rare.
10. **Failure tracing.** Logged commanded vs reached TCP poses (IK error ≈ 0 mm, so kinematics is not the cause), object poses, and side-by-side policy inputs on both robots.
11. **Execution ablations.** Re-planning every 5 steps and ACT temporal ensembling made no difference. Failures come from the policy itself, not from how its action chunks are executed.
12. **Offline policy error on training frames** (~7–8 mm lateral): small per-step error that compounds in closed loop. Stacking and peg are precision- and data-limited.
13. **Head-camera-only ablation (bar lift).** It identified the **wrist-camera mount** as the main remaining embodiment leak: DK-1→SO-101 transfer went from 0 % to 30 % and in-embodiment success did not drop (70 → 80 %, 50 → 60 %).

![[wrist_view_leak.jpg|600]]

*Same scene, same policy input pipeline: DK-1 (top) vs SO-101 (bottom). The head views match. The wrist views differ because the cameras sit at different poses relative to the gripper.*

## Future steps to explore

### Close the measured leak (highest priority)

- [ ] **Canonical wrist-camera mount:** same camera pose relative to the canonical TCP on every robot (in sim: change the rig, regenerate the `*_embfree` streams, retrain). This is the most direct test of the main finding.
- [ ] **Re-render wrist views to a canonical viewpoint**: depth-based warping as in [[Depth Warp Pipeline]], using the known wrist-camera pose. This would work with whatever mount a real robot has.
- [ ] **Wrist-view randomisation during training**: jitter wrist-camera pose/FOV far beyond the real mounts so the policy becomes invariant to them.
- [ ] **Down-weight the wrist views**: cropped or low-resolution wrist inputs, or dropout of wrist cameras during training.

### Better embodiment-free images

- [ ] **Learned embomask v1:** a mask refinement net (FK prior + RGB → mask) and learned inpainting, both trained on the GT sidecar (`seg.npz`, `robot_free_*.mp4`). This should remove robot **shadows** (currently a leak) and the smearing near held objects.
- [ ] **Shadow handling**: remove or randomise shadows. Robot-free GT renders have no robot shadows.
- [ ] **Canonical gripper design**: check whether a simpler or less salient virtual gripper, or a mask-only representation, transfers better.

### Stronger policies (most failures are precision, not transfer)

- [ ] More demos (50 → 200+ per task) and longer training (ACT recipes use ~80–100k steps; we used 15–30k).
- [ ] **Relative or delta EE actions** instead of absolute task-frame poses. These are often more robust to small calibration and kinematic differences.
- [ ] Policies better at precision: diffusion policy, π0/π0.5 fine-tuning, or ACT with higher-resolution wrist crops.
- [ ] DART-style noise injection in the expert to fight compounding errors (already supported in `experts/base.py`, unused).

### Training across embodiments

- [ ] **Co-training on both robots** (and leave-one-out with a third robot) instead of single-robot training: the usual route to robust cross-embodiment policies.
- [ ] More embodiments in sim (e.g. other Menagerie arms) to test whether transfer improves with embodiment diversity.

### Evaluation

- [ ] More test scenes (10 → 50) and multiple training seeds per cell: at 10 scenes, ±20 % is noise.
- [ ] Raw-image baseline (`make_policy_dataset.py --view raw`) to quantify what embomask itself contributes to zero-shot transfer.

### Towards the real robots

- [ ] ChArUco calibration of the real DK-1 rig ([[Calibration Plan]]), wrist hand-eye fit (sim fingers sit 10–20 px off in the real wrist views), then `scripts/run_real.py` on hardware.
- [ ] Measure the real SO-101 rig and run the reverse transfer on real hardware.
- [ ] A real-matched rig for training (`dk1_matched`) so the released policies see the real camera layout.
