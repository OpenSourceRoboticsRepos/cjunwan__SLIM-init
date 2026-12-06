# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

SLIM-init (IROS 2026): a **structureless monocular visual-inertial initializer** that adds 2D line features
and a dominant vanishing point (VP) to the rotation-translation-decoupled DRT-VIO-Init (He et al., CVPR 2023,
loosely-coupled variant "DRT-l"). No triangulation / 3D map: lines are used only as constraints.

- Step 1 (gyro bias): point rotation constraints + VP consistency residual (VP is translation-invariant).
- Step 2 (linear alignment for positions, velocity, gravity, scale): point "LiGT" constraints + line epipolar
  residual + line-normal projection residual, with selection/weighting of persistent line tracks.

The only executable is `run_euroc` (`app/main.cpp`), an **evaluation driver** that slides a window over an
EuRoC/ASL sequence (a trial every 10 raw frames, 10 keyframes per trial, up to 100 frames per trial), runs
the initializer on each window independently and compares to ground truth (Sim(3)-aligned).

## Build

Dependencies: Eigen 3.3+, Ceres (1.14/2.0), glog, Boost headers, **OpenCV >= 4.5.2 with contrib**
(`line_descriptor`, `ximgproc` EdgeDrawing). Sophus is vendored in `thirdparty/`.

```bash
mkdir -p build && cd build && cmake .. && make -j3     # -> build/run_euroc
```

## Run

```bash
./build/run_euroc config/euroc.yaml MH_01     # 2nd arg is only the result-file tag
```

- `config/euroc.yaml`: `data_path` (the `mav0/` dir), `output_path` (relative to the config dir), calibration,
  tracker and method switches. `show_track: 1` (default!) opens an OpenCV window: set 0 for headless runs.
- Point-only ablation (= DRT-l): `vp_use_residual: 0`, `line_residual_weight: 0`,
  `line_use_normal_residual: 0`, `line_use_epipolar_residual: 0`.
- Output `<output_path>/slim_init_<tag>.txt`: per window `time: <t> good|scale_gravity_fail|other_reason`
  plus scale/pose/biasg/velo/gravity/rot/v0 errors, then summary keys (`init_windows_ge10`, `acc_check_fails`,
  `skipped_windows`, `solver_failures`, `evaluated_windows`, `scale_success_windows`, `init_success_rate`,
  `success_*_rmse`, `success_gyro_bias_mean`). Success = |s-1| < 0.5 (paper's definition).
- The released driver does not print the solve time; the Docker demo adds a `[timing] solve_ms=` print.

## Architecture

```
app/main.cpp                      evaluation driver (window loop, GT interpolation, metrics)
src/featureTracker/               VINS-Mono KLT point tracker, EdgeDrawing line tracker + VP, parameters.cpp (all yaml keys -> globals)
src/IMU/                          preintegration on SO(3) (from DRT-VIO-Init)
src/initMethod/drtVioInit.cpp     base class: feature manager, gyroBiasEstimator (VP residual), acc check, gravity refine
src/initMethod/slimInit.cpp       process(): bias -> LiGT positions -> linearAlignment() with line residuals
src/camera_models, include/camodocal   camodocal camera models
```

## Docker

- Upstream `docker/Dockerfile` (dev image: Ubuntu 22.04 + Ceres 2.0 + OpenCV 4.12 contrib; build mounted repo
  interactively via `docker/run_docker.sh`). Kept untouched.
- Replication: `docker/Dockerfile.demo` (layered on the upstream image as `osrr/cjunwan__slim-init:base`),
  `docker/demo/run_demo.sh` (headless runs for `slim` and `point` modes on each sequence in `/datasets/EuRoC`),
  `docker/demo/summarize.py` (table + `[demo] RESULT: PASS|FAIL`), `docker/demo/fetch_euroc.sh`
  (+ `remote_zip.py`; EuRoC V1_0x ASL zips by HTTP range from the ETH Research Collection).

```bash
DOCKER_BUILDKIT=0 docker build --cpuset-cpus 0-2 -t osrr/cjunwan__slim-init:base -f docker/Dockerfile docker
docker build --progress=plain -t osrr/cjunwan__slim-init:demo -f docker/Dockerfile.demo .
docker/demo/fetch_euroc.sh /path/datasets
docker run --rm --name osrr_sliminit -v /path/datasets:/datasets:ro -v /path/out:/out osrr/cjunwan__slim-init:demo
```

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/cjunwan__slim-init:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/cjunwan__slim-init:demo osrr/cjunwan__slim-init:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
