# FEAT_Learned_R2D2

**PAI-SG Phase 11 `R2D2 (local features)` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Trained and tested on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| R2D2 (local features) | `representation.feature_embedding` | supervised (synthetic homographies) | from_scratch, S budget | pass | 0.934 | 5 / 5 |

## Method

Separate repeatability and reliability maps. The average-precision loss of the paper is replaced by InfoNCE with a reliability option. Reference: the same matches shuffled; minimum = reference + 0.20.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Revaud et al., R2D2: Repeatable and reliable detector and descriptor, NeurIPS 2019

## Results

Data: KITTI Object images (grey, 128x416, frames 0-2999, every 5th frame is test) and random homographies of them with exact ground truth; 300 test pairs.

Value: MMA@3px of mutual matches of 256 key points.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `fm_r2d2` | 0.934 | 0.004 | 0.204 | 0.775 -> 0.414 | pass |
| 778 | `fm_r2d2_s778` | 0.932 | 0.005 | 0.205 | 0.825 -> 0.411 | pass |
| 779 | `fm_r2d2_s779` | 0.935 | 0.005 | 0.205 | 0.864 -> 0.414 | pass |
| 780 | `fm_r2d2_s780` | 0.939 | 0.004 | 0.204 | 0.832 -> 0.415 | pass |
| 781 | `fm_r2d2_s781` | 0.918 | 0.006 | 0.206 | 0.850 -> 0.410 | pass |

All 5 finished seeds: mean 0.932, range 0.918 - 0.939 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 388858 |
| bs | 8 |
| mutual_matches | 183.7967 |
| simple_reference | 0.0038 |
| train_min | 7.8 |
| peak_vram_gb | 0.86 |

</details>

Planar synthetic motion only: this says nothing about real viewpoint change, day/night or indoor benchmarks.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `fm_r2d2_model.pth` (1.6 MB), SHA-256 `3a33801a23e3b2ec878bb6e6f2f9dcc6566d0a7feb4a63db1854402a3220c5c2`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_match.py --model r2d2 --name fm_r2d2
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
