# JugLab

We are the [Jug Group](https://humantechnopole.it/en/research-groups/jug-group/) at [Human Technopole](https://humantechnopole.it/en/) (Milan, Italy), formerly at CSBD MPI-CBG (Dresden, Germany). We develop machine learning methods and open-source tools for analysing microscopy images, from light microscopy to cryo-electron tomography. Below is a selection of our public repositories, grouped by scientific topic.

We also develop [CAREamics](https://github.com/CAREamics), a PyTorch library for image restoration that has its own GitHub organization.

## Image denoising

Recovering signal from noisy microscopy data, mostly without clean training images.

| Repository | What it does | Publication | Stars |
| --- | --- | --- | --- |
| [n2v](https://github.com/juglab/n2v) | Noise2Void: self-supervised denoising from single noisy images. Support is being phased out in favour of [CAREamics](https://careamics.github.io/). | [CVPR 2019](https://arxiv.org/abs/1811.10980) | ![Stars](https://img.shields.io/github/stars/juglab/n2v?style=flat&label=) |
| [pn2v](https://github.com/juglab/pn2v) | Probabilistic Noise2Void: adds a noise model and predicts a distribution for every pixel. | [Frontiers in Computer Science 2020](https://www.frontiersin.org/articles/10.3389/fcomp.2020.00005/full) | ![Stars](https://img.shields.io/github/stars/juglab/pn2v?style=flat&label=) |
| [PPN2V](https://github.com/juglab/PPN2V) | Probabilistic Noise2Void without the need for calibration data. | [ISBI 2020](https://arxiv.org/abs/1911.12291) | ![Stars](https://img.shields.io/github/stars/juglab/PPN2V?style=flat&label=) |
| [DivNoising](https://github.com/juglab/DivNoising) | Generates diverse denoised versions of a noisy image with variational autoencoders. | [ICLR 2021](https://openreview.net/forum?id=agHLCOBM5jP) | ![Stars](https://img.shields.io/github/stars/juglab/DivNoising?style=flat&label=) |
| [HDN](https://github.com/juglab/HDN) | Hierarchical DivNoising: removes both pixel noise and structured artefacts. | [ICLR 2022](https://openreview.net/forum?id=DfMqlB0PXjM) | ![Stars](https://img.shields.io/github/stars/juglab/HDN?style=flat&label=) |

## Electron microscopy and tomography

| Repository | What it does | Publication | Stars |
| --- | --- | --- | --- |
| [cryoCARE_pip](https://github.com/juglab/cryoCARE_pip) | Memory-efficient denoising of cryo-electron tomograms. | [ISBI 2019](https://arxiv.org/abs/1810.05420) | ![Stars](https://img.shields.io/github/stars/juglab/cryoCARE_pip?style=flat&label=) |
| [FourierImageTransformer](https://github.com/juglab/FourierImageTransformer) | Transformers operating in Fourier space, for super-resolution and tomographic reconstruction. | [arXiv 2021](https://arxiv.org/abs/2104.02555) | ![Stars](https://img.shields.io/github/stars/juglab/FourierImageTransformer?style=flat&label=) |

## Segmentation and annotation

Finding and outlining cells, nuclei and other structures.

| Repository | What it does | Publication | Stars |
| --- | --- | --- | --- |
| [EmbedSeg](https://github.com/juglab/EmbedSeg) | Embedding-based instance segmentation of microscopy images. | [Medical Image Analysis 2022](https://doi.org/10.1016/j.media.2022.102523) | ![Stars](https://img.shields.io/github/stars/juglab/EmbedSeg?style=flat&label=) |
| [DenoiSeg](https://github.com/juglab/DenoiSeg) | Joint training of denoising and segmentation. | [arXiv 2020](https://arxiv.org/abs/2005.02987) | ![Stars](https://img.shields.io/github/stars/juglab/DenoiSeg?style=flat&label=) |
| [labkit-ui](https://github.com/juglab/labkit-ui) | Labkit: a Fiji plugin for labelling and segmenting large images. | [Frontiers in Computer Science 2022](https://doi.org/10.3389/fcomp.2022.777728) | ![Stars](https://img.shields.io/github/stars/juglab/labkit-ui?style=flat&label=) |
| [featureforest](https://github.com/juglab/featureforest) | A napari plugin for segmentation using vision transformer features and a random forest. | [npj Imaging 2025](https://doi.org/10.1038/s44303-025-00089-9) | ![Stars](https://img.shields.io/github/stars/juglab/featureforest?style=flat&label=) |

## Computational fluorescence microscopy

Separating mixed structures and enhancing contrast and resolution.

| Repository | What it does | Publication | Stars |
| --- | --- | --- | --- |
| [uSplit](https://github.com/juglab/uSplit) | μSplit: separates two structures imaged in a single fluorescence channel. | [ICCV 2023](https://arxiv.org/abs/2211.12872) | ![Stars](https://img.shields.io/github/stars/juglab/uSplit?style=flat&label=) |
| [denoiSplit](https://github.com/juglab/denoiSplit) | Joint image splitting and unsupervised denoising. | [ECCV 2024](https://arxiv.org/abs/2403.11854) | ![Stars](https://img.shields.io/github/stars/juglab/denoiSplit?style=flat&label=) |
| [HazeMatching](https://github.com/juglab/HazeMatching) | Dehazes widefield images using guided conditional flow matching. | [CVPR 2026 Findings](https://arxiv.org/abs/2506.22397) | ![Stars](https://img.shields.io/github/stars/juglab/HazeMatching?style=flat&label=) |

[Browse all public repositories](https://github.com/orgs/juglab/repositories?type=public)
