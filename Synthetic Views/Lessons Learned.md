---
title: Lessons Learned
date: 2026-11-30
tags:
  - lessons
  - gotchas
  - synthetic-views
---

# Lessons Learned

Gotchas from [[Synthetic Views]].

> [!danger] Claude Desktop crash post-mortem (2026-11-30)
> `np.linalg.svd` on ~60k points defaults to `full_matrices=True`, which allocated a dense N×N matrix of **~30 GB**. The job ran inside the Claude app's cgroup scope, so `systemd-oomd` killed the **whole Claude Desktop app**.
> **Rule:** run heavy jobs in a capped scope: `~/synthetic_views/run_capped.sh` (`systemd-run --user --scope -p MemoryMax=12G -p MemorySwapMax=0`).

## Bugs and fixes

- **UniK3D mutates the camera you pass it.** `infer()` rescales a `Pinhole` in place; reusing it drifts K every frame until it is singular. This is a no-op at 640×480, which hid it. Create a fresh camera per call.
- **SEVA's VAE is gone from HF.** `stabilityai/stable-diffusion-2-1-base` was removed. SEVA was patched to read `SEVA_VAE_REPO=LanguageMachines/stable-diffusion-2-1-base` (`env.sh`).
- **SEVA imports gradio** only for a type hint, so it's stubbed in `src/stubs/gradio.py`.
- **System ffmpeg is broken** (libavfilter symbol error). Use PyAV; in LeRobot, pass `video_backend="pyav"`.
- **LeRobot `add_frame`** validates shapes as tuples, while `info.json` stores lists, so convert them.
- **SEVA camera normalization:** it scales camera 0 to distance `camera_scale` from the centroid. With a symmetric orbit, camera 0 sits near the centroid, so the scale blows up. Give each target its own path and set the scale explicitly.

## Environment

- Layered venv `~/synthetic_views/.venv` on top of the `lerobot` conda env (torch 2.7.1 cu126), plus `xformers==0.0.31.post1`.
- Disk is tight. `uv cache clean` freed little, because the uv cache is hardlinked into envs.
- HF account `muacha`. LagerNVS needed manual approval; SEVA has an auto gate.
