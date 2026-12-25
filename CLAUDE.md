# CLAUDE.md

Guidance for working in this repository.

## What it is

Code of "Fast Uncertainty Quantification for Deep Object Pose Estimation" (ICRA 2021, arXiv 2011.07748). Two or
three DOPE networks estimate the pose of a known object in the same image; the average distance (ADD) between their
poses is the uncertainty. No ROS needed. Only the `Corn` object is released.

## Run (upstream)

From `uncertainty_quantification/`, with the real weights in place of the 19-byte proxy files in `content/`:

- `python run.py`: inference on `output/test` (21 rendered images), then ADD, correlations, frame selection;
  overwrites the tracked `output/test_result`.
- `python run_realworld.py`: the same without ground truth; overwrites `output/test_result_realworld`.

`run*.py` ignore the exit code of the steps, and `inference.py` opens a cv2 window unless `--headless` is given.

## Architecture

- `src/dope/inference/detector.py`: the networks (`DopeNetwork`; `DreamHourglassMultiStage` when the path has
  `full`), belief-map peaks, GUAPO sampling (100 random keypoint sets, no seed), PnP call. CUDA is hard-coded.
- `src/dope/inference/cuboid_pnp_solver.py`: PnP; ITERATIVE with OpenCV 3, EPnP with OpenCV 4.
- `uncertainty_quantification/inference.py`: per-image loop; keeps the candidate with the smallest reprojection
  error; writes `raw_data.json` (positions in metres).
- `uncertainty_quantification/post_inference.py`: disagreement, `greedy_choice.json`, `correlation_summary.json`
  (the ensemble entry is Pearson, the `score` and `GUAPO` entries are Spearman), plots.
- `uncertainty_quantification/add_simple.py`: ADD with `visii`.

## Docker (replication)

- `Dockerfile`: Python 3.8, PyTorch 2.0.1 cu118, OpenCV 4.5.1, visii 0.1.0a6; non-root user. Usage in its header.
- `docker/fetch_weights.sh <dir>`: the three released networks, with hashes.
- `docker/run_demo.sh`: both scripts, unchanged, on a temporary copy, then `docker/check.py`.
- `docker/check.py`: own ADD, correlations and selection; comparison with the tracked results. Exit code 0 if all checks but C (Pearson,
  unstable in two frames) pass; `STRICT=1` asks for all six.
- `docker/test_remarks.py`: tests of EPnP stability, the GUAPO samples and the correlations.
- `docker/run_hope.sh`, `prepare_hope.py`, `analyse_hope.py`: extra run on the real HOPE-Image validation images.
