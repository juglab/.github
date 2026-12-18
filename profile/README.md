<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/juglab/.github/main/asset/flask_dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/juglab/.github/main/asset/flask_light.png">
    <img src="https://raw.githubusercontent.com/juglab/.github/main/asset/flask_light.png" alt="JugLab logo" width="200">
  </picture>
</p>

# JugLab

We are the [Jug Group](https://humantechnopole.it/en/research-groups/jug-group/) at [Human Technopole](https://humantechnopole.it/en/) (Milan, Italy), formerly at CSBD MPI-CBG (Dresden, Germany). We develop machine learning methods and open-source tools for analysing microscopy images, from light microscopy to cryo-electron tomography. Below is a selection of our public repositories, grouped by scientific topic.

We also develop [CAREamics](https://github.com/CAREamics), a PyTorch library for image restoration that has its own GitHub organization.

## Denoising

Recovering signal from noisy microscopy data, mostly without clean training images.

| Repository | What it does | Publication | Stars |
| --- | --- | --- | --- |
| [n2v](https://github.com/juglab/n2v) | Noise2Void: self-supervised denoising from single noisy images. Support is being phased out in favour of [CAREamics](https://careamics.github.io/). | [CVPR 2019](https://arxiv.org/abs/1811.10980) | ![Stars](https://img.shields.io/github/stars/juglab/n2v?style=flat&label=) |
| [pn2v](https://github.com/juglab/pn2v) | Probabilistic Noise2Void: adds a noise model and predicts a distribution for every pixel. | [Frontiers in Computer Science 2020](https://www.frontiersin.org/articles/10.3389/fcomp.2020.00005/full) | ![Stars](https://img.shields.io/github/stars/juglab/pn2v?style=flat&label=) |
| [DenoiSeg](https://github.com/juglab/DenoiSeg) | Joint training of denoising and segmentation. | [arXiv 2020](https://arxiv.org/abs/2005.02987) | ![Stars](https://img.shields.io/github/stars/juglab/DenoiSeg?style=flat&label=) |
| [PPN2V](https://github.com/juglab/PPN2V) | Probabilistic Noise2Void without the need for calibration data. | [ISBI 2020](https://arxiv.org/abs/1911.12291) | ![Stars](https://img.shields.io/github/stars/juglab/PPN2V?style=flat&label=) |
| [DivNoising](https://github.com/juglab/DivNoising) | Generates diverse denoised versions of a noisy image with variational autoencoders. | [ICLR 2021](https://openreview.net/forum?id=agHLCOBM5jP) | ![Stars](https://img.shields.io/github/stars/juglab/DivNoising?style=flat&label=) |
| [cryoCARE_pip](https://github.com/juglab/cryoCARE_pip) | Memory-efficient denoising of cryo-electron tomograms. | [ISBI 2019](https://arxiv.org/abs/1810.05420) | ![Stars](https://img.shields.io/github/stars/juglab/cryoCARE_pip?style=flat&label=) |
| [HDN](https://github.com/juglab/HDN) | Hierarchical DivNoising: removes both pixel noise and structured artefacts. | [ICLR 2022](https://openreview.net/forum?id=DfMqlB0PXjM) | ![Stars](https://img.shields.io/github/stars/juglab/HDN?style=flat&label=) |

## Image splitting

Separating structures that were imaged together in fluorescence microscopy.

| Repository | What it does | Publication | Stars |
| --- | --- | --- | --- |
| [uSplit](https://github.com/juglab/uSplit) | μSplit: separates two structures imaged in a single fluorescence channel. | [ICCV 2023](https://arxiv.org/abs/2211.12872) | ![Stars](https://img.shields.io/github/stars/juglab/uSplit?style=flat&label=) |
| [denoiSplit](https://github.com/juglab/denoiSplit) | Joint image splitting and unsupervised denoising. | [ECCV 2024](https://arxiv.org/abs/2403.11854) | ![Stars](https://img.shields.io/github/stars/juglab/denoiSplit?style=flat&label=) |
| [scSplit](https://github.com/juglab/scSplit) | Image splitting that accounts for how strongly the structures are mixed. | [NeurIPS 2025](https://arxiv.org/abs/2503.22983) | ![Stars](https://img.shields.io/github/stars/juglab/scSplit?style=flat&label=) |
| [lambdaSplit](https://github.com/juglab/lambdaSplit) | λSplit: self-supervised spectral unmixing for fluorescence microscopy. Code not yet released. | [ECCV 2026](https://arxiv.org/abs/2603.23647) | ![Stars](https://img.shields.io/github/stars/juglab/lambdaSplit?style=flat&label=) |

[Browse all public repositories](https://github.com/orgs/juglab/repositories?type=public)
