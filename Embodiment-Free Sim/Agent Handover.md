---
title: Agent Handover
date: 2026-12-04
updated: 2026-12-06
status: active
tags:
  - handover
  - agents
  - embodiment-free
  - simulation
aliases:
  - Handover for agents
---

# Agent Handover: Embodiment-Free Sim

Entry point for an agent picking up [[Embodiment-Free Sim]]. Read this, then [[Sim Plan]], [[Robot Models and Rigs]] and [[Sim Lessons Learned]].

> [!abstract] State in one paragraph
> MuJoCo sim of two bimanual robots (DK-1, SO-101), 3 scripted tasks, 6 LeRobot datasets with raw + embodiment-free camera streams and GT, 6 ACT models trained on embodiment-free observations with canonical TCP actions, closed-loop evaluation in-embodiment vs zero-shot cross-embodiment, and a ≥10 Hz real-robot inference pipeline (dry-run on real DK-1 data only). Results: see [[#Results]].

## Where things are

| what | where |
|---|---|
| Code (git) | `~/RoboTUM` → GitHub `muayad-chalabi/robotum-embodiment-free-sim` (public) |
| Python env | `~/RoboTUM/.venv` (layered on conda env `lerobot`, lerobot 0.4.4, torch 2.7.1) + `source env.sh` (`MUJOCO_GL=egl`) |
| Datasets | `~/RoboTUM/out/<robot>_common_<task>/` → HF `muacha/robotum-sim-<robot>-<task>` |
| Policy views (train only) | `~/RoboTUM/out/policy/<robot>_<task>/` (embfree images 320×240, EE state/action) |
| Models | `~/RoboTUM/out/models/act_<robot>_<task>/` → HF `muacha/robotum-act-<robot>-<task>` |
| Evaluation | `~/RoboTUM/out/eval/*.json` (+ mp4s), ablation `out/eval/ablation/`, summary `docs/results.{md,png,json}` |
| Logs | `~/RoboTUM/out/logs/` |
| Real-rig calibration (board-free fit) | `~/RoboTUM/docs/calib_real_dk1.yaml` |
| This vault (public mirror) | GitHub `muayad-chalabi/robotum-vault`: commit and push after editing notes |
| Real data used for dry runs | `~/synthetic_views/data/dk1` (RoboTUM/test-dk1-cube-stacking-ar) |

## Pipeline commands (in order)

1. `./scripts/gen_all.sh`: 6 datasets, 60 eps each (last 10 = test split), ~3.5 h
2. `./scripts/train_all.sh`: policy views + 6 ACT models (15k steps, batch 16, chunk 50, n_action_steps 25)
3. `./scripts/eval_all.sh`: each model on both robots, 10 test scenes each, then `scripts/summarize_results.py`
4. `python scripts/push_hub.py --datasets --models`: public HF repos with cards
5. `MUJOCO_GL=egl PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 pytest -q tests`: 10 fast tests

`scripts/after_gen.sh` chains 2–3 after generation finishes; `scripts/finish_all.sh` ran the head-only ablation and continued stacking to 30k steps (`scripts/resume_train.sh`).

## Key design decisions (don't undo without reason)

- **Canonical TCP** for every robot: z approach, x closing axis, y toward the wrist cam; 20-D EE state/action (pos + rot6d + closure per arm). Policies never see joints.
- **embomask runs online at 320×240** (`work_scale=0.5`, prior/overlay scale 0.375). The datasets' `*_embfree` streams were produced with exactly this config during generation, so training = deployment. Changing embomask parameters means **regenerating the embfree streams**.
- **Common stage** rigs (`dk1_common`, `so101_common`): identical table/cameras/objects; only the arms differ.
- Videos are h264 with sequential encoding: SVT-AV1 with 6 parallel streams OOM-killed 3.5 GB-capped jobs.

## Gotchas specific to running agents here

> [!danger] Killing background jobs
> `pkill -f <pattern>` also matches the agent's own shell when the pattern appears in the command line, and kills it mid-command. Kill by process group (`kill -9 -- -$PGID`) of processes found with a bracketed pattern (`pgrep -f "[s]cripts/gen_dataset.py"`), and never in the same command that mentions the script name in another way. Launch long jobs with `setsid … &` so they have their own group. Lane subshells in `gen_all.sh` keep starting the next job if only the child is killed.

- Run heavy jobs under `./run_capped.sh` (RAM cap). The Claude Desktop app was OOM-killed once before ([[Lessons Learned]]).
- The CLI entry points of lerobot are not in the venv: use `.venv/bin/python -m lerobot.scripts.lerobot_train`.
- Disk is tight (~40 GB free at the start). Datasets are ~1–2 GB each.
- pytest needs `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1` (ROS `launch_testing` plugin breaks collection).

## Results (final, 2026-12-06)

Closed-loop sim success on the 10 held-out test scenes per cell, embomask online. Source of truth: `~/RoboTUM/docs/results.{md,json,png}`; per-episode JSONs in `~/RoboTUM/out/eval/`.

![[results.png|700]]

| task | trained on | in-embodiment | zero-shot on other robot |
|---|---|---|---|
| Stack cubes | DK-1 | 0% (0/10) on DK-1 | 0% (0/10) on SO-101 |
| Stack cubes | SO-101 | 10% (1/10) on SO-101 | 0% (0/10) on DK-1 |
| Bar lift | DK-1 | 70% (7/10) on DK-1 | 0% (0/10) on SO-101 |
| Bar lift | SO-101 | 50% (5/10) on SO-101 | 40% (4/10) on DK-1 |
| Peg insertion | DK-1 | 10% (1/10) on DK-1 | 0% (0/10) on SO-101 |
| Peg insertion | SO-101 | 0% (0/10) on SO-101 | 0% (0/10) on DK-1 |
| **mean** | | **23%** | **7%** |

**Ablation, bar lift: all 3 cameras vs head camera only** (success, in-embodiment / zero-shot):

| trained on | cameras | in-embodiment | zero-shot |
|---|---|---|---|
| DK-1 | head + 2 wrists | 70% | 0% |
| DK-1 | head only | 80% | 30% |
| SO-101 | head + 2 wrists | 50% | 40% |
| SO-101 | head only | 60% | 40% |


**Stage-wise progress** (share of test scenes in which a stage was reached; in → zero-shot):

| task | trained on | stage | in-embodiment | zero-shot |
|---|---|---|---|---|
| Stack cubes | DK-1 | A_lifted | 60% | 0% |
| Stack cubes | DK-1 | B_lifted | 30% | 0% |
| Stack cubes | DK-1 | A_at_spot | 10% | 0% |
| Stack cubes | DK-1 | success | 0% | 0% |
| Stack cubes | SO-101 | A_lifted | 60% | 0% |
| Stack cubes | SO-101 | B_lifted | 20% | 0% |
| Stack cubes | SO-101 | A_at_spot | 30% | 0% |
| Stack cubes | SO-101 | success | 10% | 0% |
| Bar lift | DK-1 | lifted_2cm | 70% | 0% |
| Bar lift | DK-1 | lifted_4cm | 70% | 0% |
| Bar lift | DK-1 | success | 70% | 0% |
| Bar lift | SO-101 | lifted_2cm | 80% | 60% |
| Bar lift | SO-101 | lifted_4cm | 70% | 40% |
| Bar lift | SO-101 | success | 50% | 40% |
| Peg insertion | DK-1 | socket_lifted | 20% | 10% |
| Peg insertion | DK-1 | peg_lifted | 40% | 10% |
| Peg insertion | DK-1 | tip_at_mouth | 10% | 0% |
| Peg insertion | DK-1 | success | 10% | 0% |
| Peg insertion | SO-101 | socket_lifted | 40% | 0% |
| Peg insertion | SO-101 | peg_lifted | 40% | 0% |
| Peg insertion | SO-101 | tip_at_mouth | 10% | 0% |
| Peg insertion | SO-101 | success | 0% | 0% |


Median per-step latency in the eval loop (embomask + ACT, 3 cameras): 63 ms (embomask 58 ms, ACT 5.6 ms).


> [!success] Findings
> - **Transfer works where the policy works.** On bar lift the SO-101 policy keeps 40 % zero-shot on DK-1 (50 % in-embodiment).
> - **The remaining leak is the wrist-camera mount.** embomask can't move cameras. The DK-1 wrist cam sits far behind the TCP, while the SO-101 one sits at the jaws, so the wrist views differ. The head-only ablation raises DK-1→SO-101 transfer 0 % → 30 % with no loss in-embodiment.
> - **Stacking and peg insertion are precision-limited** (1–5 cm misses at 15–30k ACT steps with 50 demos). Full success is rare even in-embodiment; the stage metrics still show in-embodiment > zero-shot.

![[wrist_view_leak.jpg|600]]

> [!warning] Reading the logs
> `grep -h` over several eval logs printed lines in a different order than assumed once, and that led to a wrong interim report. Always read `out/eval/*.json` (they contain the policy path) rather than log lines.

**Inference speed:** the full real pipeline (embomask + ACT + IK, 3 cams, real DK-1 frames) runs at 12.1 Hz at p95 (13.6 Hz median) on the RTX A3000 laptop.

![[real_dryrun.jpg|600]]

## Open work (prioritised)

Full list with context: [[Cross-Embodiment Transfer#Future steps to explore]].

- [ ] **Canonical wrist mount**: same camera pose relative to the TCP on both robots (sim rigs), regenerate the embfree streams, retrain. This is the most direct fix for the measured leak.
- [ ] Learned embomask v1: mask refinement net (FK prior + RGB) and learned inpainting, trained on the GT sidecar (`sim/episode_*/seg.npz`, `robot_free_*.mp4`). Should remove shadows and smearing.
- [ ] Baselines: raw-image ACT (`make_policy_dataset.py --view raw`) to quantify what embomask buys for zero-shot transfer.
- [ ] Canonical wrist-camera mount condition (same cam pose relative to TCP on both robots) to isolate the wrist-view leakage.
- [ ] Real deployment: ChArUco calibration of the DK-1 rig ([[Calibration Plan]]), wrist hand-eye fit, real rig yaml, then `scripts/run_real.py` on hardware.
- [ ] Measure the real SO-101 rig and fill `so101_matched.yaml`.
