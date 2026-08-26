# DGHMesh and mmPTM

DGHMesh is a large-scale dual-radar mmWave dataset and generalization-focused benchmark for human mesh reconstruction. It combines FMCW radar point clouds, SFCW radar imaging tubes, synchronized RGB video, and SMPL-X ground truth. The accompanying mmPTM model supports multimodal fused training and the **pc\_only** ablation branch.

![DGHMesh dataset](assets/dataset.png)

## DGHMesh Dataset

### Overview

DGHMesh contains recordings from 15 subjects performing 8 actions. Each action has 3 synchronized sequences, and each sequence contains 1,000 frame-aligned samples recorded at 10 fps. The acquisition system includes a TI MMWCAS-RF-EVM cascaded FMCW radar, a Mini-Circuits IMAGEVK-74 SFCW imaging radar, an Azure Kinect DK RGB camera, and an OptiTrack motion-capture system used for SMPL-X fitting and mesh annotation.

### Public release and raw data

The public release contains the preprocessed data provided by the benchmark. The raw FMCW and SFCW radar recordings are approximately **16 TB** and are not bundled with this repository. Because a dataset of this size is difficult to host reliably on a public file-sharing service, raw-radar access will be handled by request.

The **preprocessed data release** (all modalities except the raw radar recordings) will be linked here after the paper has been accepted and published:

> Download link: to be updated after publication.

Please do not redistribute raw or preprocessed data outside the terms of the dataset license described below.

### Directory layout

When the preprocessed release is downloaded, place its contents under `data/` in the repository root. The loader uses these names exactly; no alternative filenames are supported.


### Dataset license

The DGHMesh dataset and its derived data files are released under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/). Use of the dataset requires attribution, is limited to non-commercial purposes, and requires adaptations or redistributions to remain under the same or a compatible license. Downloading or using the dataset constitutes acceptance of these terms. Please consult the full license before sharing data or derivatives.

## mmPTM Code

### Installation

```bash
pip install -r requirements.txt
```

The implementation requires PyTorch 2.3 or newer. Select the PyTorch build matching your CUDA driver, or install the CPU build if no GPU is available.&#x20;

### SMPL-X model files

The SMPL-X neutral body model is not redistributed in this repository. Download the neutral model from the [official SMPL-X website](https://smpl-x.is.tue.mpg.de/) and place it under `preload/smpl_model/`.

The bundled loader defaults to `ext='npz'`; when `--smpl_model_path` points to a directory, it therefore expects the file `preload/smpl_model/SMPLX_NEUTRAL.npz`. You may instead pass an explicit model-file path with `--smpl_model_path`. The SMPL-X model is subject to its own license and download terms.

The hand-pose prior used by mmPTM is provided as `preload/mean_hand_rot_mat.npz`.

### Training

Run commands from the repository root, the directory containing `train_mmPTM.py`:

```bash
python train_mmPTM.py --exp dghmesh_fused --model_variant fused
python train_mmPTM.py --exp dghmesh_pc_only --model_variant pc_only
```

The default data path is `data/`. To use another location, pass `--data_root /path/to/data`.

The available cross-validation modes are `within_subject`, `between_subject`, `cross_location`, and `cross_orientation`. For `cross_location`, the loader uses poses 1--4; for `cross_orientation`, it uses poses 5--7. Both modes evaluate the three sequence folds automatically:

```bash
python train_mmPTM.py --exp cross_location --cv_mode cross_location
python train_mmPTM.py --exp cross_orientation --cv_mode cross_orientation
```

Checkpoints and logs are written below `saved_model/`.

## Baselines and acknowledgements

We thank the authors and maintainers of the following resources:

- [SMPL-X](https://smpl-x.is.tue.mpg.de/) for the parametric human body model;
- [MoSh++](https://github.com/nghorbani/moshpp) for marker-based body-model fitting;

Please cite the corresponding papers when using these resources.

## License

The **source code** in this repository is released under the [MIT License](LICENSE). The MIT license applies to the code and accompanying software documentation only. The DGHMesh dataset and derived data are governed separately by CC BY-NC-SA 4.0 as stated above.

## Citation

If you use DGHMesh or mmPTM, please cite:

```bibtex
@article{guo2026dghmesh,
  title={DGHMesh: A Large-scale Dual-radar mmWave Dataset and Generalization-focused Benchmark for Human Mesh Reconstruction},
  author={Guo, Rongxiao and Chen, Qingchao},
  journal={arXiv preprint arXiv:2604.22827},
  year={2026}
}
```

For questions about the dataset, raw-data access, or licensing, please contact the authors through the project page or emails.
