# UNSUP_ChangeDetection3D_ClassicCollection

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `state_spatial.reconstruction_3d (change map)` |
| Learning paradigm (method) | non_learning |
| weights_origin | not_applicable (non-learning) |
| evidence_level | not_applicable |
| S verdict | **4/4 pass** (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3). One repository for a collection of classic
algorithms (registry v1.3 decision 12); every algorithm is a `--model` of `code/classic_unsup.py`.

| | |
| --- | --- |
| Check level | **S - first-pass check** on a small benchmark: it runs and its output beats a trivial reference. Not a performance claim; the detailed verification follows later. |
| Data | 10 KITTI velodyne scans with synthetic changes (inserted boxes, displaced patches) |
| Pass rule | per-point change AUROC >= 0.6 |
| Compute | CPU |

## Results (algorithms that passed)

| Algorithm | Metric | Value | Reference | Verdict | Run |
| --- | --- | --- | --- | --- | --- |
| c2c | per-point change AUROC | **0.9767** | 0.5 | pass | `python code/classic_unsup.py --model c2c` |
| c2m | per-point change AUROC | **0.9697** | 0.5 | pass | `python code/classic_unsup.py --model c2m` |
| m3c2 | per-point change AUROC | **0.9801** | 0.5 | pass | `python code/classic_unsup.py --model m3c2` |
| octree | per-point change AUROC | **0.9128** | 0.5 | pass | `python code/classic_unsup.py --model octree` |

Per-algorithm details (implementation notes, sample sizes) are in `results/<algorithm>.json`.

## Method and Workshop deviations

See the docstring and the NOTES table at the top of `code/classic_unsup.py`: it names the paper of every algorithm,
the library used or the own implementation, and every simplification.

## Licence

Code of this repository: MIT (see LICENSE). Datasets and third-party libraries keep their own licences.
