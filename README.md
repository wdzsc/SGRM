# SGRM

## Semantic-Guided Region-to-Point Matching for Multimodal Remote Sensing Images

**Shaochen Zhang<sup>1</sup>, Bin Luo<sup>1</sup>, Jun Liu<sup>1</sup>, Zhitao Fu<sup>2</sup>, Shiliang Zhu<sup>1</sup>, Wei Wang<sup>1</sup>, and Xin Su<sup>3</sup>**

<sup>1</sup> State Key Laboratory of Information Engineering in Surveying, Mapping and Remote Sensing, Wuhan University  
<sup>2</sup> Faculty of Land Resources Engineering, Kunming University of Science and Technology  
<sup>3</sup> School of Artificial Intelligence, Wuhan University

> [!IMPORTANT]
> **Release status:** The manuscript is currently under review. This repository contains project information only. The source code, pretrained models, configuration files, and complete usage instructions will be released after the paper is accepted.

## Overview

Multimodal remote sensing image matching is challenging because images acquired by different sensors can exhibit substantial nonlinear radiometric differences, geometric deformations, temporal changes, speckle noise, and inconsistent spatial resolutions. Most existing methods search for pixel-level correspondences across the entire image. When only part of an image pair is genuinely related, comparisons between irrelevant regions introduce matching redundancy and false correspondences.

**SGRM** is a semantic-guided region-to-point matching framework that changes this workflow from global pixel comparison to a coarse-to-fine semantic matching process. It first establishes region-level correspondences between semantically consistent areas and then performs point matching only within mutually matched region pairs. This design reduces the correspondence search space and suppresses false matches between unrelated regions.

<p align="center">
  <img src="assets/motivation-and-performance.png" alt="Comparison between global pixel matching and SGRM-guided local point matching" width="100%">
</p>

<p align="center"><em>SGRM replaces whole-image pixel comparison with semantic region matching followed by local point matching. The radar charts summarize its benefits across multiple point matchers.</em></p>

## Method

<p align="center">
  <img src="assets/framework.png" alt="Overall framework of SGRM" width="100%">
</p>

<p align="center"><em>Overall framework of SGRM.</em></p>

SGRM consists of four main stages:

1. **Open-vocabulary region extraction**  
   Text prompts guide semantic segmentation to obtain candidate regions with explicit category labels. Region preprocessing removes excessively small or narrow regions that may interfere with matching.

2. **Cross-modal region description**  
   A region descriptor network integrates local structural features with semantic features from a foundation model. Positional, geometric, and category encodings are incorporated to construct region representations with both structural discriminability and cross-modal stability.

3. **Semantic-guided region matching**  
   Region correspondence estimation is restricted to candidates from the same semantic category. This reduces ineffective cross-category comparisons and produces region priors with improved accuracy and coverage.

4. **Region-to-point matching**  
   Existing point matchers are applied independently within mutually matched region pairs, and the resulting local correspondences are merged to obtain the final pixel-level matches.

## Highlights

- A semantic-guided region-to-point framework designed for multimodal remote sensing imagery.
- Explicit semantic-category constraints that reduce the region correspondence search space at its source.
- A cross-modal region descriptor combining structural, semantic, positional, geometric, and category information.
- A plug-and-play region prior that can guide handcrafted, learned sparse, detector-free, and dense point matchers.
- Improved region correspondence quality and coverage, together with more accurate and spatially complete point matches.

## Experiments

The method is evaluated on four representative multimodal matching scenarios:

| Modality pair | Source dataset | Test pairs | Primary challenge |
|---|---|---:|---|
| Optical-depth | GLIFT | 18 | Appearance versus geometric structure |
| Optical-near-infrared | VEDAI | 1,268 | Cross-spectral differences |
| Optical-optical | LEVIR-CD | 637 | Temporal and land-cover changes |
| Optical-SAR | OS-DATASET | 424 | Large differences in imaging mechanisms |

The experiments compare SGRM with representative region matching methods and evaluate its compatibility with 11 point matchers spanning multiple technical paradigms. Across the tested matcher and modality combinations, SGRM increases the number of correct matches by **32.68% to 966.47%**. It also generally improves recall, precision, localization accuracy, and image matching success rate, while providing more complete region coverage than existing region-to-point baselines.

### Region Matching

SGRM is compared with MESA and DMESA using average overlap ratio (AOR), average matching precision (AMP), area coverage ratio (ACR), and the average number of matched regions (AN).

<p align="center">
  <img src="assets/region-matching-table.png" alt="Quantitative comparison of region matching methods" width="100%">
</p>

SGRM achieves the best results across all reported region-matching metrics on the optical-near-infrared, optical-optical, and optical-SAR data. On optical-depth data, it provides the highest region coverage and the largest number of region matches, while retaining more high-overlap correspondences under the strict AMP thresholds.

<p align="center">
  <img src="assets/region-matching-results.png" alt="Qualitative region matching comparison among MESA, DMESA, and SGRM" width="100%">
</p>

<p align="center"><em>Qualitative region matching results. Red, yellow, blue, and green boxes denote building, road, water, and other regions, respectively.</em></p>

### Region-Guided Point Matching

The SGRM region priors are evaluated with 11 representative point matchers, including handcrafted, learned local-feature, and detector-free methods. Across 44 matcher-modality combinations:

- The number of correct matches is improved in **all 44 experiments**, by **32.68% to 966.47%**.
- Recall improves in **42** experiments, precision in **38**, and RMSE in **39**.
- For MINIMA<sub>XoFTR</sub>, the number of correct matches increases by **84.09%**, **79.56%**, **142.23%**, and **283.84%** on optical-depth, optical-near-infrared, optical-optical, and optical-SAR data, respectively.

<p align="center">
  <img src="assets/point-matching-results.png" alt="Point matching results before and after SGRM guidance" width="100%">
</p>

<p align="center"><em>Point matching results before and after SGRM guidance. The first row of each modality shows the original MINIMA<sub>XoFTR</sub> results, and the second row shows the SGRM-guided results.</em></p>

### Ablation Study

The threshold analysis balances region correspondence quality, coverage, and matching quantity. The region confidence threshold is set to **0.3**, and the positive-sample threshold in the loss function is set to **0.6**.

<p align="center">
  <img src="assets/ablation-region-confidence.png" alt="Region matching confidence threshold analysis" width="48%">
  <img src="assets/ablation-positive-threshold.png" alt="Positive sample threshold analysis" width="48%">
</p>

## Release Plan

The following materials are planned for release after acceptance:

- Source code for region extraction, description, matching, and region-guided point matching
- Training and evaluation configurations
- Pretrained model checkpoints
- Dataset preparation and evaluation instructions
- Reproducible scripts for the main experiments and ablation studies
- Example results and visualization utilities

Please watch this repository for release updates.

## Citation

The final citation will be added after publication. For the current manuscript, please use:

```bibtex
@unpublished{zhang2026sgrm,
  title  = {SGRM: A Semantic-Guided Region-to-Point Matching Method for Multimodal Remote Sensing Images},
  author = {Zhang, Shaochen and Luo, Bin and Liu, Jun and Fu, Zhitao and Zhu, Shiliang and Wang, Wei and Su, Xin},
  note   = {Manuscript under review},
  year   = {2026}
}
```

## Contact

For questions about this work, please contact **Jun Liu** at `liujunand@whu.edu.cn` or **Wei Wang** at `kinggreat24@whu.edu.cn`.

## License

No source code has been released at this stage. The code license will be announced together with the official release after paper acceptance.
