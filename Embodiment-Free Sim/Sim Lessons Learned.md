---
title: Sim Lessons Learned
date: 2026-12-04
tags:
  - lessons
  - gotchas
  - mujoco
  - simulation
---

# Sim Lessons Learned

Gotchas from [[Embodiment-Free Sim]]. For the Synthetic Views ones, see [[Lessons Learned]].

## MuJoCo / MjSpec

- **A top-level `MjSpec()` defaults to degrees.** A `euler=[0, 0, π/2]` frame was read as 1.57°, so the arms faced sideways. Set `spec.compiler.degree = False`.
- **`znear` is relative to the scene extent.** The room walls made the extent 11 m, so the near plane sat at 11 cm and the wrist cams clipped the fingers (2–7 cm away). Set `model.vis.map.znear = 0.005 / model.stat.extent`.
- **The parent-child contact filter doesn't apply to bodies welded to the world.** Each arm base dragged on its first link, and joint 1 lagged by ~6° (3.8 cm at the TCP). Add explicit `spec.add_exclude(base, child)`.
- **Position servos sag under gravity** (2–4 cm at the TCP). Use `body.gravcomp = 1` on robot bodies; the real motors hold position stiffly.
- **Offscreen renders larger than `offwidth`/`offheight` fail.** Raise `model.vis.global_.offwidth` before creating the `Renderer`.
- **Seg/depth passes don't need shadows.** Turn off `mjRND_SHADOW` for them and skip the RGB pass for silhouettes (4.7 → ~2.3 ms per frame).
- **Attaching the Menagerie SO-101** warns about option conflicts. Copy the parent's timestep/iterations into the child spec first.
- **Menagerie SO-101 jaw geoms have contact `priority=1`.** Their low torsional friction (5e-3) overrides the object's, so long objects pivot in the jaw. Grasp near the centre of mass.
- Close `mujoco.Renderer` explicitly; otherwise EGL errors are thrown at interpreter exit (harmless).

## Robots and experts

- **The DK-1 gripper rail is 16.6 cm wide** and the housing sticks out 8.7 cm on the camera side. Two DK-1 hands can't grasp objects closer than ~20 cm apart, and a waiting arm must leave the shared spot completely.
- **The SO-101 can't reach top-down poses at z = 0.14 at all** and only r 0.18–0.22 m at z = 0.10. Keep transport heights ≤ 8–10 cm and objects in its 0.12–0.28 m band.
- **5-DOF IK:** with orientation cost 0.1 the IK silently trades orientation for position. The `feasible()` tilt search must preserve whatever matters for the task (roll about the held object's axis, not an arbitrary tilt).
- **The DK-1 joint 6 limit is ±120°.** Turning the camera side away from the other arm can be past the limit.
- **Insertion must be a pure translation.** Slerping a residual rotation about the TCP swings a peg tip 7 cm away by ~1 cm.
- Compute a partner's target from the **planned** pose of an object that is still moving, not its current pose.
- Keep fingertips ≥ 3 mm above the table. TCP at the centre of a 2 cm object would drive the tips into the table, so the jaws close above the centre and pop the object out.
- After a release, go **straight up** before going home; a diagonal retreat knocks stacks over.
- No waypoint noise on precise segments (descend, place, release, insert).

## Pipeline operations (2026-12-04)

- **Don't train while generating.** Two LeRobot ACT trainings plus three EGL rendering jobs on the 12 GB A3000 stalled *everything* for ~1.7 h (GPU at 3 %, no progress, no error). Killing the trainings unblocked generation within a minute. `scripts/after_gen.sh` therefore waits for generation to finish.
- **SVT-AV1 with 6 parallel video streams** OOM-killed 3.5 GB-capped generation jobs at `save_episode`. Use h264 and `save_episode(parallel_encoding=False)`.
- **`pkill -f <pattern>` kills the agent's own shell** when the pattern appears in the command line. Kill by process group; launch long jobs with `setsid`.
- The ImportError for `lerobot_policy_pi05_polarization` in training logs is a broken third-party plugin in the lerobot env. Harmless.
