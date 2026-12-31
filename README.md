# POSE_BottomUp_HigherHRNet

**PAI-SG Phase 11 `HigherHRNet` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| HigherHRNet | `perception.pose_keypoint` | supervised | from_scratch, S budget | pass | 0.998 | 8 / 8 |

## Method

High-resolution backbone, heat maps at 1/4 and 1/2, associative-embedding tags for grouping. Reference: the mean pose placed on the TRUE centre and height of every figure (information the model does not get); minimum = reference + 0.10, fixed before the runs.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Cheng et al., HigherHRNet: Scale-aware representation learning for bottom-up human pose estimation, CVPR 2020

## Results

Data: synthetic articulated figures drawn on textured background (no human images); 512 fixed test images with 1-3 figures (128x192).

Value: joint F1: joints within 10 % of the figure height, figures matched one to one, extra figures count as errors.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `pp_higherhrnet` | 0.998 | 0.672 | 0.772 | 2.109 -> 0.013 | pass |
| 778 | `pp_higherhrnet_s778` | 0.998 | 0.671 | 0.771 | 2.790 -> 0.011 | pass |
| 779 | `pp_higherhrnet_s779` | 0.998 | 0.673 | 0.773 | 1.613 -> 0.011 | pass |
| 780 | `pp_higherhrnet_s780` | 0.998 | 0.671 | 0.771 | 1.985 -> 0.013 | pass |
| 781 | `pp_higherhrnet_s781` | 0.998 | 0.674 | 0.774 | 1.512 -> 0.011 | pass |
| 782 | `pp_higherhrnet_s782` | 0.998 | 0.672 | 0.772 | 2.378 -> 0.012 | pass |
| 783 | `pp_higherhrnet_s783` | 0.999 | 0.673 | 0.773 | 2.214 -> 0.011 | pass |
| 784 | `pp_higherhrnet_s784` | 0.998 | 0.672 | 0.772 | 1.521 -> 0.011 | pass |

All 8 finished seeds: mean 0.998, range 0.998 - 0.999 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 3109063 |
| bs | 16 |
| simple_reference | 0.6718 |
| train_min | 6.2 |
| peak_vram_gb | 1.08 |

</details>

Synthetic data only: this says nothing about accuracy on real images or on COCO, BOP or hand benchmarks.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `pp_higherhrnet_model.pth` (12.6 MB), SHA-256 `3203efc7d3d5d831b20d8671324046d796fdad257309e2f54dc806c07029b3bd`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_pose2.py --model higherhrnet --name pp_higherhrnet
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
