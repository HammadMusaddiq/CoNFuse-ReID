# CoNFuse: Correlated-Noise Fusion of Reconstructed Point Clouds for Person Re-Identification

> **Status: the paper is under review.**
> **The code, configuration files and trained models will be published in this repository after acceptance.**
> Until then, this page describes the method, the experimental setup and the planned release.

<p align="center">
  <img src="assets/pipeline.png" width="95%" alt="Overview of CoNFuse">
</p>

---

## Overview

A pedestrian image can be turned into a coloured 3D point cloud by monocular human reconstruction (HMR/SMPL). This gives a second "modality" without any depth sensor. However, the point cloud is computed **from the same image**: it is much noisier than the image descriptor, and its errors are **correlated** with those of the RGB stream.

This work asks two questions:

1. When is such a weak, correlated observation beneficial for person re-identification (ReID)?
2. How much should a strong RGB re-identifier trust it?

We model the RGB and point-cloud distances as two noisy observations of an ideal identity distance with correlated errors. Optimal linear combination under correlated errors predicts a **narrow beneficial window** for the weight of the auxiliary channel, governed by the error correlation rather than by the standalone accuracy of the point cloud.

**CoNFuse** applies this result: a **training-free** fusion that adds the point-cloud distance to the RGB distance at a **small fixed dose**:

```
d_w(q, g) = (1 - w) * d_RGB(q, g) + w * d_PC(q, g),   with w = 0.02
```

Both terms are raw cosine distances. The fusion has no learned parameters, keeps both descriptors unchanged, and is equivalent to retrieval with one concatenated descriptor `[sqrt(1-w) * r ; sqrt(w) * p]`.

<p align="center">
  <img src="assets/motivation.png" width="95%" alt="Motivation">
</p>

## Highlights

- A monocular point cloud is a noisy, correlated re-observation of the same image.
- A pre-specified 2% point-cloud dose raises mAP in **24/24** settings (3 datasets × 4 RGB encoders × 2 point-cloud recipes), **21** of them significantly after Holm correction.
- The benefit tracks **error concordance** between the two streams (Spearman −0.57), not the standalone accuracy of the point cloud (0.03).
- Under coupled corruption (image and point cloud both degraded), the best dose does not increase; only an independent clean reconstruction raises it.
- Identity-entropy reduction also occurs at harmful doses, so it is not a reliable criterion of beneficial noise for retrieval.

## Method

| Component | Description |
|---|---|
| Appearance (RGB) stream | A ReID encoder trained on the target dataset: TransReID (256×128 and 384×128), TransReID-SSL (384×128) or SOLIDER (Swin-B, 384×128). L2-normalised test descriptor. |
| Reconstructed-surface (point-cloud) stream | HMR/SMPL reconstruction of the same image, image colours mapped to the body and background projected onto a plane: 8,192 XYZRGB points, subsampled to 4,096. Encoded by a graph point encoder following Zheng et al. (2.34M parameters, 512-D descriptor). |
| Point-cloud training | From scratch with Adam (AMSGrad); two recipes: cross-entropy (CE), and CE + Circle loss with an identity sampler (P = 9 identities × K = 4 images). |
| Test-time point-cloud descriptor | Sum of a native pass and a pass with coordinates scaled by 1.1, then L2-normalised. |
| Fusion (CoNFuse) | Fixed dose `w = 2%` on raw cosine distances; no training, no rescaling. |
| Ablation: SGV | Shortlist-gated verification: the point-cloud distance only re-orders the RGB top-K list (K = 20, β = 0.05). |
| Optional | k-reciprocal re-ranking (k1 = 20, k2 = 6, λ = 0.3) applied to the fused distance. |

## Main results

Results without re-ranking, at the pre-specified dose `w = 2%`. The gain is the paired mAP change over the same RGB encoder without the point cloud.

| Dataset | Best CoNFuse configuration | mAP | Rank-1 | mAP gain over RGB (8 configurations) |
|---|---|---|---|---|
| Market-1501 | CoNFuse-SOLIDER, CE+Circle | 94.11 | 97.03 | +0.12 to +0.25 |
| MSMT17 | CoNFuse-SOLIDER, CE+Circle | 77.58 | 90.99 | +0.02 to +0.45 |
| CUHK03-NP (detected) | CoNFuse-SSL, CE+Circle | 87.79 | 89.14 | +0.15 to +0.57 |

With k-reciprocal re-ranking after fusion: 95.84 / 97.09 (Market-1501), 86.74 / 91.53 (MSMT17) and 92.24 / 91.21 (CUHK03-NP), mAP / Rank-1.

Statistics: 95% confidence intervals from 5,000 paired identity-cluster bootstrap draws; two-sided identity-level sign-flip tests (10,000 flips), Holm-adjusted over the 24 configurations.

## Datasets and 3D data

We use three public benchmarks. Please download them from their original providers and follow their licence terms:

- **Market-1501**: 751 / 750 identities (train / test), 6 cameras.
- **MSMT17 (V1)**: 1,041 / 3,060 identities, 15 cameras.
- **CUHK03 (detected)** with the **CUHK03-NP** protocol: 767 / 700 identities.

Evaluation follows the standard single-query protocol: junk images and same-identity same-camera gallery images are removed per query, and distractors are kept as negatives.

The coloured point clouds are generated from the dataset images with the HMR-based reconstruction code of Zheng et al. ([layumi/hmr](https://github.com/layumi/hmr), based on [akanazawa/hmr](https://github.com/akanazawa/hmr)). **To respect the dataset licences, we will not redistribute the images or the point clouds derived from them.** The release will include scripts to regenerate them.

## Planned release (after acceptance)

- [ ] Point-cloud preparation scripts (HMR output → 8,192-point XYZRGB → 4,096-point subsampling)
- [ ] Training code for the point-cloud network (CE and CE+Circle recipes)
- [ ] Feature extraction for the RGB encoders and the point-cloud network (two-pass descriptor)
- [ ] CoNFuse fusion, SGV and re-ranking evaluation
- [ ] Trained point-cloud models
- [ ] Per-query evaluation results and the scripts that reproduce the tables and figures of the paper
- [ ] Statistical analysis (paired bootstrap, sign-flip tests, Holm correction, error-overlap and entropy analyses)

Planned layout:

```
CoNFuse-ReID/
├── data_prep/        # point-cloud generation and subsampling
├── models/           # graph point encoder
├── train/            # point-cloud training (CE, CE+Circle)
├── extract/          # RGB and point-cloud descriptor extraction
├── fusion/           # CoNFuse, SGV, re-ranking, evaluation
├── analysis/         # statistics, tables and figures
└── configs/          # dataset and model configurations
```

## Citation

The citation will be added after publication.

```bibtex
@article{conFuse_reid,
  title   = {CoNFuse: Correlated-Noise Fusion of Reconstructed Point Clouds for Person Re-Identification},
  author  = {To be added},
  journal = {Under review},
  year    = {2026}
}
```

## Acknowledgements

This work builds on the following open-source projects. We thank their authors:

- [person-reid-3d](https://github.com/layumi/person-reid-3d) (Zheng et al.): point-cloud ReID pipeline and graph point encoder
- [HMR](https://github.com/akanazawa/hmr) and its colour-mapping fork [layumi/hmr](https://github.com/layumi/hmr): monocular human mesh recovery
- [TransReID](https://github.com/damo-cv/TransReID), [TransReID-SSL](https://github.com/damo-cv/TransReID-SSL) and [SOLIDER](https://github.com/tinyvision/SOLIDER): RGB re-identification encoders

## License

The license will be announced together with the code release.
