# Adaptive dual-branch keypoint detection and repeatability ranking for underwater visual matching under compound degradations

Turbidity reduces local contrast, while blur spreads edges and fine structures. When the two occur together, corresponding keypoints can be missed or ranked too low to keep in one of the views. We learn to detect and rank keypoints so that corresponding structures are more likely to be retained in both views under a fixed keypoint budget.

## Method

- **Turbidity and blur branches.** Local Contrast and Edge Enhancement (LCEE) strengthens weak edges under turbidity. Axis-Aware Multi-Kernel Enhancement (AMKE) captures structures affected by Gaussian and motion blur. Spatially adaptive fusion combines the two branches at each location.
- **Separate detection and ranking.** A detection head localizes subpixel candidates. A ranking head learns which candidates to retain using geometric correspondences between views. Inference runs on a single image.
- **Controlled training pairs.** FLSea reference frames are used to generate pairs with turbidity, blur, and known geometric transformations. The detection and ranking heads are trained in successive stages.

![Network architecture with turbidity and blur branches, spatially adaptive fusion, and separate detection and ranking heads](assets/architecture.png)

## Selected results

The controlled FLSea evaluations use up to **1,000 keypoints per image**.

| Evaluation | Result |
| --- | ---: |
| Mixed degradation, 3 px repeatability | **74.89%** |
| Mixed degradation and geometric transformations, 3 px repeatability | **70.62%** |
| Ranking gain with candidate coordinates held fixed under mixed degradation and geometric transformations | **+4.17 percentage points** |
| Real FLSea frames, mean geometric inliers across 169 pairs | **352.64** |
| Real FLSea frames, geometric inlier rate | **76.95%** |

The real-frame experiment uses a fixed ALIKED-N16 descriptor and mutual nearest-neighbor matching across detectors. The detector has **307,443 network parameters** and runs at **57.6 FPS** from image input to final keypoints on an NVIDIA GeForce RTX 4070 Ti SUPER at **968 × 608**. We also evaluate repeatability on TURBID 3D and show cross-frame matching examples on EASI and HAUD.

### Qualitative results

**Keypoint repeatability on FLSea.** Yellow points are re-detected within 3 pixels. Gray points mark projected reference keypoints without a corresponding detection. M4 combines moderate turbidity and moderate Gaussian blur.

![Keypoint re-detection across eight detectors under turbidity, Gaussian blur, and mixed degradation on FLSea](assets/flsea-repeatability.png)

**Cross-frame matching on HAUD.** Yellow lines show geometric inliers. On the illustrated gravel-bed pair, the proposed detector yields 313 inliers, compared with 169 for Shi–Tomasi and 161 for R2D2.

![Cross-frame matching in aquatic plants, gravel, and large-stone scenes on HAUD](assets/haud-frame-matching.png)

## Code availability

The source code, pretrained weights, and dataset generation scripts will be publicly released upon acceptance of the paper.
