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

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/juglab/n2v">n2v</a></h3>
      <p>Noise2Void: self-supervised denoising from single noisy images. Support is being phased out in favour of <a href="https://careamics.github.io/">CAREamics</a>.</p>
      <p>📄 <a href="https://arxiv.org/abs/1811.10980">CVPR 2019</a> &nbsp; <a href="https://github.com/juglab/n2v/stargazers"><img src="https://img.shields.io/github/stars/juglab/n2v?style=flat&amp;label=%E2%98%85" alt="GitHub stars"></a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/juglab/pn2v">pn2v</a></h3>
      <p>Probabilistic Noise2Void: adds a noise model and predicts a distribution for every pixel.</p>
      <p>📄 <a href="https://www.frontiersin.org/articles/10.3389/fcomp.2020.00005/full">Frontiers in Computer Science 2020</a> &nbsp; <a href="https://github.com/juglab/pn2v/stargazers"><img src="https://img.shields.io/github/stars/juglab/pn2v?style=flat&amp;label=%E2%98%85" alt="GitHub stars"></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/juglab/DenoiSeg">DenoiSeg</a></h3>
      <p>Joint training of denoising and segmentation.</p>
      <p>📄 <a href="https://arxiv.org/abs/2005.02987">arXiv 2020</a> &nbsp; <a href="https://github.com/juglab/DenoiSeg/stargazers"><img src="https://img.shields.io/github/stars/juglab/DenoiSeg?style=flat&amp;label=%E2%98%85" alt="GitHub stars"></a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/juglab/PPN2V">PPN2V</a></h3>
      <p>Probabilistic Noise2Void without the need for calibration data.</p>
      <p>📄 <a href="https://arxiv.org/abs/1911.12291">ISBI 2020</a> &nbsp; <a href="https://github.com/juglab/PPN2V/stargazers"><img src="https://img.shields.io/github/stars/juglab/PPN2V?style=flat&amp;label=%E2%98%85" alt="GitHub stars"></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/juglab/DivNoising">DivNoising</a></h3>
      <p>Generates diverse denoised versions of a noisy image with variational autoencoders.</p>
      <p>📄 <a href="https://openreview.net/forum?id=agHLCOBM5jP">ICLR 2021</a> &nbsp; <a href="https://github.com/juglab/DivNoising/stargazers"><img src="https://img.shields.io/github/stars/juglab/DivNoising?style=flat&amp;label=%E2%98%85" alt="GitHub stars"></a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/juglab/cryoCARE_pip">cryoCARE_pip</a></h3>
      <p>Memory-efficient denoising of cryo-electron tomograms.</p>
      <p>📄 <a href="https://arxiv.org/abs/1810.05420">ISBI 2019</a> &nbsp; <a href="https://github.com/juglab/cryoCARE_pip/stargazers"><img src="https://img.shields.io/github/stars/juglab/cryoCARE_pip?style=flat&amp;label=%E2%98%85" alt="GitHub stars"></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/juglab/HDN">HDN</a></h3>
      <p>Hierarchical DivNoising: removes both pixel noise and structured artefacts.</p>
      <p>📄 <a href="https://openreview.net/forum?id=DfMqlB0PXjM">ICLR 2022</a> &nbsp; <a href="https://github.com/juglab/HDN/stargazers"><img src="https://img.shields.io/github/stars/juglab/HDN?style=flat&amp;label=%E2%98%85" alt="GitHub stars"></a></p>
    </td>
  </tr>
</table>

## Image splitting

Separating structures that were imaged together in fluorescence microscopy.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/juglab/uSplit">uSplit</a></h3>
      <p>μSplit: separates two structures imaged in a single fluorescence channel.</p>
      <p>📄 <a href="https://arxiv.org/abs/2211.12872">ICCV 2023</a> &nbsp; <a href="https://github.com/juglab/uSplit/stargazers"><img src="https://img.shields.io/github/stars/juglab/uSplit?style=flat&amp;label=%E2%98%85" alt="GitHub stars"></a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/juglab/denoiSplit">denoiSplit</a></h3>
      <p>Joint image splitting and unsupervised denoising.</p>
      <p>📄 <a href="https://arxiv.org/abs/2403.11854">ECCV 2024</a> &nbsp; <a href="https://github.com/juglab/denoiSplit/stargazers"><img src="https://img.shields.io/github/stars/juglab/denoiSplit?style=flat&amp;label=%E2%98%85" alt="GitHub stars"></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/juglab/scSplit">scSplit</a></h3>
      <p>Image splitting that accounts for how strongly the structures are mixed.</p>
      <p>📄 <a href="https://arxiv.org/abs/2503.22983">NeurIPS 2025</a> &nbsp; <a href="https://github.com/juglab/scSplit/stargazers"><img src="https://img.shields.io/github/stars/juglab/scSplit?style=flat&amp;label=%E2%98%85" alt="GitHub stars"></a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/juglab/lambdaSplit">lambdaSplit</a></h3>
      <p>λSplit: self-supervised spectral unmixing for fluorescence microscopy. Code not yet released.</p>
      <p>📄 <a href="https://arxiv.org/abs/2603.23647">ECCV 2026</a> &nbsp; <a href="https://github.com/juglab/lambdaSplit/stargazers"><img src="https://img.shields.io/github/stars/juglab/lambdaSplit?style=flat&amp;label=%E2%98%85" alt="GitHub stars"></a></p>
    </td>
  </tr>
</table>

## Courses

Teaching material for life scientists who want to apply deep learning to their own images.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/dl4mia">DL4MIA</a></h3>
      <p>Deep Learning for Microscopy Image Analysis: a practical course held at Human Technopole, with exercises on restoration, segmentation and more.</p>
      <p>🎓 <a href="https://github.com/dl4mia/DL4MIA_2024">2024 course material</a></p>
    </td>
  </tr>
</table>

[Browse all public repositories](https://github.com/orgs/juglab/repositories?type=public)
