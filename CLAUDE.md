# CLAUDE.md

BorealHDR: code of "Exposing the Unseen: Exposure Time Emulation for Offline
Benchmarking of Vision Algorithms" (IROS 2024). From stereo images recorded at
six bracketed exposure times (1 to 32 ms) it emulates the image that any other
exposure time would have given, and runs automatic-exposure (AE) methods in
closed loop on recorded sequences. Python only, no ROS, no GPU, no network
training.

The tag `IROS2024` and `master` have the same code; only four links of small
sequences were removed from the README of `master`.

## Run

`cd scripts && python3 emulator_threads.py`. It reads `../parameters.yaml`
relative to the working directory: one thread per AE method.
Needs a display even with `save` (Matplotlib TkAgg): use `xvfb-run -a`.

## Architecture

- `scripts/emulator_threads.py`: loop over bracketing cycles: emulate both
  cameras at the requested exposure time, show or save, ask the AE method for
  the next exposure time (from the left image). The last cycle is left out.
- `scripts/classes/class_image_emulator.py`: `Image_Emulator`. Chooses the
  source bracket (`closer_least_sat`: the next longer exposure time, unless it
  has more saturated pixels than the one before) and scales the radiance
  through the inverse camera response `calibration_files/pcalib_inside1.txt`.
- `scripts/classes/class_auto_exposure_methods.py`: `Metric(name, target)`.
  Valid names in `parameters.yaml`: `classical-30/50/70`, `fixed-0`, `shim-0`,
  `zhang-0`, `kim-0`. The README's `manual-0`, `gradient-0`, `ewg-0` and
  `softperc-0` are not accepted by the code.
- `scripts/classes/class_image_display.py`: 8-bit conversion, saving, plot.
- Not in the repository: the SIFT benchmark (Fig. 4), the stereo VO (Fig. 6),
  the static test sequences (Fig. 3) and the lidar reference trajectories.

## Docker

- `docker/Dockerfile`: upstream, unchanged.
- `docker/Dockerfile.demo`: pinned, headless; default command
  `docker/demo/run_demo.bash` (unmodified emulator on the bundled sample, all
  seven methods, then `check_demo.py`).
- `docker/demo/fetch_excerpts.py`: excerpts of the public sequences by HTTP
  range requests (links need https).
- `docker/demo/feature_benchmark.py`: grid coverage and matches of Fig. 4.
