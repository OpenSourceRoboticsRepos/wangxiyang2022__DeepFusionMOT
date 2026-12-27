# DeepFusionMOT

3D multi-object tracking for KITTI from given 2D (RRC) and 3D (PointRCNN) detections: Kalman
filters and a four-level association, no network at run time. RA-L 2022, arXiv 2202.12100.

## Run
- `python main.py` reads `config/kitti.yaml` (`dataset_path`, `spilt`, sequences, thresholds, association
  metric), deletes and rewrites `results/`, then calls the bundled, modified TrackEval.
- `--cfg` does not work together with the evaluation: its own argument parser rejects it. Edit the file instead.
- Needed from KITTI tracking: `calib`, `oxts` (the README says `pose`), and `image_02` (only to count frames).

## Architecture
- `datasets/data_fusion.py`: matches 2D and 3D detections of a frame: fused, only 3D, only 2D.
- `tracking/DeepFusionMOT.py`: per-frame update; reads the whole OXTS file again in every frame (slow).
- `tracking/tracker.py`: the four association levels; `matching.py` uses `lap` if installed, else SciPy.
- `tracking/track_3d.py`, `track_2d.py`: track states; `kalman_fileter_3d.py`, `kalman_filter_2d.py`: filters.
- `evaluation/KITTI`: TrackEval copy, training labels and seqmaps (`.training`: 21 sequences).

## Docker (replication)
- `docker build -t deepfusionmot . && docker run --rm --init deepfusionmot`
- `docker/run_demo.py`: two runs of the unchanged `main.py` in temporary copies, official TrackEval at a
  fixed commit, comparison with the README; `docker/check_clear.py`: independent count of MOTA, MOTP and IDSW.
- `docker/run_paper_version.py`: the same evaluation for commit d76eb1c, before the refactoring. That code gives the
  README and paper numbers (HOTA 77.45, IDSW 83); the current code gives HOTA 77.86, IDSW 68.
- `docker/suggested_fixes.patch`: small tested fixes for upstream (metric argument in `tracking/matching.py`, OXTS read once per sequence, `--cfg`, requirements); not applied in the image.
