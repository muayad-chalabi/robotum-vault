---
title: Sim Plan
date: 2026-12-04
status: active
tags:
  - plan
  - simulation
  - mujoco
  - embodiment-free
---

# Sim Plan

Full plan for [[Embodiment-Free Sim]]. Approved 2026-12-04.

## Context

The vault (`~/obsidian/RoboTUM/Synthetic Views`) states the goal as **cross-embodiment / cross-setup policies for DK-1 and bimanual SO-101**. Real data is scarce (3 DK-1 episodes) and has no calibration. A simulation version gives us:
- unlimited bimanual demos from scripted experts for both embodiments;
- pixel-exact ground truth (segmentation, depth, robot-free renders) to build and score a **robot/gripper masking pipeline**;
- a cheap cross-embodiment test bed (train on DK-1 → run on SO-101).

The masking pipeline is the core deliverable. It needs only **RGB + joint states + calibration**, so the same code runs on sim and real data, at **≥10 Hz for 3 cameras** on the RTX A3000 12 GB laptop.

**Decisions (agreed with the user, 2026-12-04)**
- Embodiment-free observation = **robot inpainted out + a generic virtual gripper** drawn at each EE pose with its normalised opening.
- Tasks: **bimanual cube stacking, peg insertion, bimanual bar/tray lift**.
- Cameras through the pipeline: **head + both wrists** (same rig as the real DK-1 dataset).
- Final evaluation: **cross-embodiment policy test** (ACT, DK-1 sim ↔ SO-101 sim).


## Architecture

```
robotum_sim (sim only)                         embomask (sim AND real, ≥10 Hz)
──────────────────────                         ─────────────────────────────────
rig MJCF (DK-1 | SO-101) + table + objects     inputs: 3×RGB fisheye, joint state, RigCalibration
task: reset randomisation, success check       S1 FK prior: kinematic MJCF → seg render from calibrated cams → KB remap
expert: EE waypoints → mink IK → joint targets S2 refine net: RGB + prior → {bg, arm, gripper} mask
renderer: RGB / depth / seg / robot-free       S3 fill: head = running background plate (+ cached static inpaint)
          + KB fisheye remap + DR                       wrists = fast inpainting net (MI-GAN, mask crop)
writer: LeRobot v3 + GT sidecar + calib.yaml   S4 overlay: canonical gripper rendered at TCP pose, composited
                                               out: embodiment-free RGB ×3 + EE state (task frame)
```

## Repo layout (`/home/roboter/RoboTUM`)

```
pyproject.toml  README.md  env.sh  run_capped.sh
robotum_sim/
  assets/{dk1,so101,objects,textures}/      generated MJCF, meshes, procedural textures
  robots/base.py                            RobotRig: joints, ee/TCP site, gripper ↔ normalised [0..1], state naming
  robots/{dk1,so101}.py, rigs/*.yaml        base poses, table, head-cam pose, wrist mounts ("rig-matched" + "common stage")
  scene/builder.py, scene/randomize.py      MjSpec scene assembly; domain randomisation
  cameras/fisheye.py, cameras/calib.py      Kannala-Brandt model, remap maps, cubemap; calibration file I/O
  control/ik.py, control/traj.py, env.py    two-arm mink IK, min-jerk waypoints, BimanualEnv (reset/step/obs)
  tasks/{stack_cubes,peg_insertion,bar_lift}.py
  experts/{base,stack,insertion,lift}.py    phase state machines in task-frame EE space
  render/multipass.py, render/postfx.py     rgb/depth/seg/robot-free passes; noise, blur, WB, compression
  record/lerobot_writer.py, record/sidecar.py
embomask/
  calib.py  fk_prior.py  overlay.py  pipeline.py (EmbodimentMasker.step)  processor.py (LeRobot ProcessorStep)
  refine/{model,data,train}.py  fill/{plate,inpaint}.py  assets/canonical_gripper.xml
scripts/   convert_dk1_urdf.py  replay_real_episode.py  silhouette_calibrate.py  gen_dataset.py  view_expert.py
           embomask_offline.py  bench_embomask.py  sam2_autolabel.py  train_refine.py  train_inpaint.py
           leakage_classifier.py  train_policy.sh  eval_policy.py
tests/     fisheye round-trip, FK vs URDF, IK reachability, success detectors, pipeline shapes/timing
```

## Code to reuse

| Source | Used for |
|---|---|
| `~/trlc-dk1/urdf/follower/TRLC-DK1-Follower.urdf` + `meshes/` | DK-1 model (6 revolute joints + 2 prismatic fingers, `tool0` and `camera` frames) |
| `~/trlc-dk1/lerobot_robot_trlc_dk1/{follower,bi_follower}.py` | joint naming (`left_joint_1.pos` … `left_gripper.pos`) and gripper normalisation |
| MuJoCo Menagerie `robotstudio_so101` (download); fallback: `~/joycon test/third_party/lerobot-kinematics/examples/so101_new_calib.xml` + `assets_so101` | SO-101 MJCF (5 DOF + jaw) |
| `~/synthetic_views/src/undistort.py` (`load_calib`, `undistort_maps`, `valid_mask`) and `fit_fisheye.py` | KB fisheye projection and remap maps |
| `~/synthetic_views/work/calib_{head,left_wrist,right_wrist}.json` | intrinsics of the sim DK-1 cameras (head f=326 px, about 92° hFOV; wrists about 115°) |
| `~/synthetic_views/src/depth_warp.py` (median plate + confidence + LaMa fill), `still_mask`, `flicker` | head-cam background plate and the flicker metric |
| `~/synthetic_views/src/export_dataset.py`, `io_utils.py` | LeRobot v3 writing (PyAV, tuple shapes), frame reading |
| `~/synthetic_views/run_capped.sh` | RAM-capped scope for heavy jobs |
| `~/synthetic_views/data/dk1` (real: 3 eps, 14-D joint state in rad, gripper 0–0.85, 3 cams 640×480 @ 30 fps) | real-data validation of the pipeline |
| `simple_lama_inpainting` (in the synthetic_views venv) | offline quality reference for inpainting |

Environment: a venv layered on the `lerobot` conda env (mujoco 3.15, lerobot 0.4.4, torch 2.7.1 cu126, av 15.1), the same pattern as synthetic_views. Add `mink`, `segmentation-models-pytorch`, `sam2` (labelling only) and MI-GAN weights. `MUJOCO_GL=egl`.

---

## Phases

### P0: Setup
1. Repo skeleton, `pyproject.toml`, `env.sh` (`MUJOCO_GL=egl`, venv activate), copy `run_capped.sh`.
2. Vault: new folder `~/obsidian/RoboTUM/Embodiment-Free Sim/` with hub note + this plan as `Sim Plan.md`, linked from `Synthetic Views` → `Next Steps §5`.
- **Gate:** an offscreen EGL render of a test scene works inside `run_capped.sh`.

### P1: Robot models and rigs
1. `convert_dk1_urdf.py`: `mujoco.MjSpec.from_file(urdf)` → MJCF. Add:
   - position actuators per joint, with kp/kv tuned to the DM4310 PD behaviour;
   - finger coupling via `<equality joint>` + one gripper actuator;
   - box finger pads (friction 1.5, condim 4) and convex collision meshes;
   - a `tcp` site between the fingertips (from `tool0`) and the wrist camera at the URDF `camera` frame;
   - cable-sleeve geoms along the arm (the real arm has a black sleeve), labelled as robot.
2. SO-101: Menagerie model plus a wrist-cam mount; `tcp` = jaw-tip midpoint (`gripperframe` site).
3. `robots/*.py` implement `RobotRig`:
   - native state/action vectors (DK-1 14-D with real naming; SO-101 12-D with LeRobot bi_so101 naming);
   - an embodiment-agnostic **EE state** per arm in the task frame: pos 3 + rot6d 6 + gripper 1 → 20-D;
   - a metric gripper-aperture mapping.
4. Rigs, two configs per embodiment:
   - **rig-matched**: DK-1 head cam 0.82 m above the table, ~45° down, pivot 1.16 m ahead (from the vault), with KB intrinsics from `calib_*.json`. Arm base spacing is refined by silhouette calibration (step 6).
   - **common stage**: an identical table, head camera, lighting, objects and task frame for both embodiments. Only the arms differ, and the SO-101 bases sit closer so the shared workspace is reachable. Used for all cross-embodiment experiments.
5. `cameras/fisheye.py`:
   - head: render an oversized pinhole and remap it to KB;
   - wrists (diagonal FOV > 140°): a cubemap of 5 faces at 90°, remapped to KB.
   - Seg is remapped nearest-neighbour; depth is converted to ray distance first.
6. `silhouette_calibrate.py`: estimate the real head extrinsics and both arm-base poses without a board. It renders the FK mask over ~50 real frames, compares it with SAM2 masks and optimises the IoU with CMA-ES over 6-DoF cam + 2×3-DoF bases. It also estimates the image↔joint-state time lag. This is a stopgap until the ChArUco [[Calibration Plan]] is done, and it feeds the rig-matched config.
- **Gates:**
  - `replay_real_episode.py` replays a real DK-1 episode's joint states in sim, overlays the FK mask on the real head/wrist frames, and reaches IoU ≥ 0.8 against SAM2 masks.
  - The wrist-view gripper silhouette matches at 3 gripper openings.
  - Each rig grasps and lifts a 4 cm cube for 5 s without slip.

### P2: Tasks and scripted experts
1. `control/ik.py`:
   - one mink configuration for both arms, with two FrameTasks on the `tcp` sites and posture regularisation;
   - limits: joint, velocity, arm–arm and arm–table collision;
   - SO-101 (5 DOF): high position weight and low orientation weight, with orientation error logged.
2. `experts/base.py`:
   - a phase state machine (approach → pre-grasp → descend → close → lift → move → align → insert/stack → release → retreat) over task-frame EE waypoints;
   - min-jerk interpolation, phase durations ±20 %, waypoint noise;
   - re-plans from privileged object poses at each phase boundary;
   - optional DART-style action noise, with clean labels recorded.
   - A **shared canonical grasp set** (top-down, yaw-only, bounded pitch) keeps demos within what both embodiments can do.
3. Control at 30 Hz (= dataset fps), physics dt 2 ms, elliptic cones, impratio 10.
4. Tasks (objects sized for both grippers, placed in the shared reachable region):
   - **stack_cubes**: 3–4.5 cm RGB cubes. Left places A at the spot, right stacks B on A. Mirrors the real dataset task. Success = B resting on A for 1 s.
   - **bar_lift**: a 25–30 cm bar. Both arms grasp its ends and follow one **object-pose trajectory**, so the EE targets come from the grasp offsets (closed chain). Lift 10 cm, hold 1 s, tilt < 10°.
   - **peg_insertion**: left grasps the socket (4 boxes, 5 mm clearance), right grasps the peg. They meet mid-air and insert along the task-frame y axis, which is reachable for 5-DOF. Success = insertion depth > 2 cm.
5. Order: stacking on DK-1 → stacking on SO-101 → bar lift → peg insertion (the hardest; check SO-101 feasibility first).
- **Gate:** expert success ≥ 90 % over 100 seeds per (task, rig); `view_expert.py` videos.

### P3: Rendering and dataset generation
1. `render/multipass.py`, per camera per frame:
   - RGB;
   - depth;
   - segmentation (geom → body → class: bg, table, object_i, L/R arm, L/R gripper);
   - **robot-free RGB**: robot geom groups hidden; the exact ground truth for inpainting.
2. Domain randomisation per episode:
   - table and backdrop textures, including the real lab plate `plate_ep0.png` as the DK-1 backdrop option;
   - lights (count, pose, colour, intensity), small robot-colour jitter, object colour and size, distractors;
   - head-cam jitter (±3 cm / ±3°) and wrist-mount jitter (±2 mm / ±1°), which simulate calibration error;
   - post-FX: noise, blur, gamma/WB, AV1.
3. `record/lerobot_writer.py`:
   - LeRobot v3 with `head`, `left_wrist`, `right_wrist` (640×480, 30 fps, PyAV);
   - native `observation.state`/`action`, plus `observation.ee_state` and `action_ee` (20-D).
   - `record/sidecar.py` writes per episode: a seg label zarr, float16 depth and robot-free video for 20 % of episodes, and a `calib.yaml` in the **same format as the real calibration** (with optional noise).
4. `gen_dataset.py`: multiprocess EGL workers under `run_capped.sh`, resumable, keeps only successful episodes.
   - Size: 2 rigs × 3 tasks × (120 train + 50 eval seeds), ~15 s episodes.
   - Disk budget ~15 GB; only 39 GB is free, so check before each batch.
- **Gate:** the dataset loads with `LeRobotDataset`; GT-mask overlays align; generation throughput is logged.

### P4: embomask v0 (no learning; establishes the real-time skeleton)
1. `embomask/calib.py`: `RigCalibration` (per-cam KB intrinsics, T_world←cam, T_world←base_L/R, wrist hand-eye T_flange←cam), loaded identically from sim `calib.yaml` and real calibration files.
2. **S1 `fk_prior.py`**:
   - a kinematics-only rig MJCF; set qpos (with gripper mapping), `mj_kinematics`;
   - seg render at 320×240 from calibrated cams (head 1 pinhole; wrists front + down faces), KB remap via precomputed `grid_sample` maps on the GPU.
   - Wrist self-gripper masks depend only on the gripper opening, so they're cached as a LUT over opening.
3. **S2 (v0)**: the prior dilated by k px.
4. **S3 `fill/`**:
   - head = **running background plate**: initialised from a masked temporal median (port of `depth_warp.py`), updated on unmasked pixels each frame. Never-seen pixels (e.g. the arm bases) get a static inpaint that is cached and recomputed in a background thread only when the hole set changes.
   - wrists = pretrained MI-GAN on the mask's bounding-box crop (256/384), batched across both wrists. LaMa is the offline reference.
5. **S4 `overlay.py`**:
   - render `canonical_gripper.xml` (a neutral two-finger parallel jaw, left/right tint) at each arm's TCP pose, with metric aperture → canonical opening, through the same KB camera model; alpha-composite.
   - The TCP frame convention is identical for DK-1 and SO-101, so the same grasp gives the same overlay.
6. `pipeline.py`:
   - `EmbodimentMasker.step(images, joint_state, t) → {images, masks, ee_state, timings}`;
   - GPU-resident, pre-allocated buffers, fp16, CUDA streams; mask rendering in a worker thread with its own EGL context.
   - `processor.py` wraps it as a LeRobot processor step for deployment. `embomask_offline.py` converts a whole LeRobot dataset (sim or real) into an embodiment-free copy **using only RGB + joints + calib** (never GT), so training and deployment see identical processing.
- **Gate:** runs end-to-end on sim data and on the real DK-1 dataset; `bench_embomask.py` gives per-stage p50/p95 latency.

### P5: embomask v1 (learned and optimised)
1. **Refinement net** (`refine/`):
   - U-Net with a MobileNetV3/EfficientNet-B0 encoder (smp);
   - input RGB + prior one-hot at 320×240; output {bg, arm, gripper}; batched across the 3 cams.
   - Trained on sim GT with heavy DR plus **prior-corruption augmentation**: extrinsic error ±2 cm / ±2°, joint offsets ±2° and backlash, a state/image time offset of 0–50 ms, and cable geoms.
2. **Real fine-tune:** `sam2_autolabel.py` prompts SAM2 with FK-prior boxes/points on ~300 real DK-1 frames, and labels are spot-checked by hand. Train on a sim + real mix.
3. **Inpainting fine-tune:** MI-GAN on sim (robot-in → robot-free GT pairs) plus real frames with pasted robot-shaped masks over robot-free areas.
4. **Speed:** `torch.compile` / TensorRT fp16; full-res upsampling of mask logits.

Runtime budget (3 cams, A3000):

| Stage | Target |
|---|---|
| S1 FK prior (5 small renders + remap) | ≤ 6 ms |
| S2 refine net (batch 3, fp16) | ≤ 10 ms |
| S3 head plate | ≤ 2 ms |
| S3 wrist inpaint (batch 2, crops) | ≤ 20 ms |
| S4 overlay (3 renders + composite) | ≤ 8 ms |
| I/O, resize, transfers | ≤ 8 ms |
| **Total** | **≤ 55 ms p95 → ≥ 15 Hz** (headroom over the 10 Hz requirement, with the policy running alongside) |

- **Gates:**
  - Mask IoU ≥ 0.95 in sim and ≥ 0.90 on 100 checked real frames.
  - p95 ≥ 10 Hz (target 15) for 3 cams with the policy running.
  - Flicker on still pixels within 2× the real camera (metric from `depth_warp.flicker`).
  - **Embodiment-leakage classifier** (`leakage_classifier.py`, ResNet-18 DK-1 vs SO-101 on common-stage held-out episodes) close to 50 % on processed images, against ~100 % on raw.

### P6: Cross-embodiment policy evaluation
- **Policy and spaces:** ACT (LeRobot). Inputs are the 3 cams + EE state; the action is `action_ee` (task frame), executed on either rig through mink IK. IK failures and orientation error are logged separately.
- **Conditions:**
  - B: raw images + EE actions (naive transfer);
  - **C: embomask (predicted) + EE actions (main)**;
  - D: GT masks + robot-free renders + overlay (upper bound);
  - A: raw + joint actions (in-embodiment reference only).
- **Protocol:** train on DK-1 sim, evaluate on DK-1 (in-domain) and SO-101 (zero-shot), and the reverse. Use 50 held-out seeds per cell, with embomask running in the rollout loop.
- **Order:** stacking with B/C/D in both directions (6 runs, ~3–4 h each), then bar lift and insertion if C beats B.
- **Gate:** a success-rate table and a short report.

### P7: Write-up
Results, figures and lessons go to the vault hub `Embodiment-Free Sim`, and gotchas to its `Lessons Learned`. Optionally a report artifact. A private HF push only after asking.

---

## Risks and open items
- **SO-101 real rig geometry is unknown** (base spacing, head-cam pose, wrist-cam mount). It's configurable, and placeholders are used until measured. I'll ask when P1 reaches it.
- **Wrist-cam mounts differ between embodiments.** The wrist view itself (perspective, where the gripper sits in the frame) leaks embodiment. In the common stage, run both a *canonical mount* (same camera pose relative to the TCP) and a *native mount* condition to quantify this.
- **SO-101 has 5 DOF**, which constrains the shared grasp set. Peg insertion may need its axis chosen for SO-101 feasibility (checked early in P2).
- **Robot shadows** stay after inpainting. GT robot-free renders have no shadows. Measure the leakage with and without shadow casting in sim.
- **Real calibration and time sync** ([[Calibration Plan]] steps 1–4) limit real-data mask quality. Silhouette calibration bridges the gap until the ChArUco session.
- **Disk** (~39 GB free) and **RAM** (oomd incident): budget-checked generation, `run_capped.sh` for all heavy jobs.

## Verification (end to end)
1. `pytest tests/`: fisheye project/unproject round-trip, sim FK vs URDF FK, IK reachability over the shared workspace, success detectors on scripted good/bad states.
2. `python scripts/view_expert.py --rig dk1 --task stack_cubes --seeds 10`: videos plus a success-rate printout for each (rig, task).
3. `python scripts/gen_dataset.py --rig so101 --task bar_lift --n 5` → load with `LeRobotDataset`, then check overlay images of GT seg on RGB.
4. `python scripts/replay_real_episode.py --ep 0` → FK mask over real frames, IoU against SAM2.
5. `python scripts/embomask_offline.py --src ~/synthetic_views/data/dk1 --out out/dk1_embfree` → a visual check of the real embodiment-free frames.
6. `python scripts/bench_embomask.py --cams 3 --with-policy act` → per-stage latency; ≥10 Hz p95 required.
7. `python scripts/leakage_classifier.py` and `scripts/eval_policy.py` → leakage accuracy and the cross-embodiment success-rate table.
