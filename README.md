# CoNFuse: Correlated-Noise Fusion of Reconstructed Point Clouds for Person Re-Identification

> **The paper is under review. Code and models will be published after acceptance.**

<p align="center">
  <img src="assets/motivation.png" width="95%" alt="CoNFuse motivation">
</p>

## Overview

A point cloud reconstructed from a single pedestrian image gives a second, 3D view of a person without any depth sensor. Because it is computed from the same image, it is much noisier than the RGB descriptor and its errors are correlated with those of the RGB stream. CoNFuse is a training-free fusion that uses this reconstructed modality to improve strong RGB person re-identification models.

## Highlights

- Improves mAP in **24 of 24** settings across three benchmarks and four RGB encoders, **21** of them statistically significant.
- No additional training for fusion.
- Gains also for the strongest RGB encoder (SOLIDER).

## Results

Without re-ranking:

| Dataset | mAP | Rank-1 |
|---|---|---|
| Market-1501 | 94.11 | 97.03 |
| MSMT17 | 77.58 | 90.99 |
| CUHK03-NP (detected) | 87.79 | 89.14 |

With re-ranking:

| Dataset | mAP | Rank-1 |
|---|---|---|
| Market-1501 | 95.84 | 97.09 |
| MSMT17 | 86.74 | 91.53 |
| CUHK03-NP (detected) | 92.24 | 91.21 |

## Citation

The citation will be added after publication.

## Acknowledgements

We thank the authors of [person-reid-3d](https://github.com/layumi/person-reid-3d), [HMR](https://github.com/akanazawa/hmr), [TransReID](https://github.com/damo-cv/TransReID), [TransReID-SSL](https://github.com/damo-cv/TransReID-SSL) and [SOLIDER](https://github.com/tinyvision/SOLIDER) for releasing their code.
