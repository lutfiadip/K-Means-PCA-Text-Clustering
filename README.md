# Dimensionality Reduction Impact on K-Means Text Clustering: A Multi-Seed Stability and Performance Analysis

📌 **Overview**
This repository contains the complete, reproducible experimental pipeline for evaluating the impact of Principal Component Analysis (PCA) variance thresholds on K-Means document clustering. Using a balanced subset of the 20 Newsgroups dataset, this study investigates the trade-offs between feature dimensionality reduction, memory efficiency, cluster compactness (internal metrics), alignment with ground-truth categories (external metrics), and initialization stability across multiple random seeds.

📊 **Dataset & Experimental Design**
- **Source Dataset**: 20 Newsgroups (sklearn.datasets.fetch_20newsgroups), stripped of metadata (headers, footers, quotes).
- **Selected Categories (6 Classes, 500 documents each = 3,000 documents)**:
  1. comp.graphics
  2. rec.sport.baseball
  3. sci.med
  4. sci.space
  5. talk.politics.misc
  6. talk.religion.misc
- **Text Vectorization**: TF-IDF (max_features=5000, min_df=2, max_df=0.95, sublinear_tf=True, L2-normalized).

- **PCA Scenarios Evaluated**:
  - No PCA (Baseline: 5,000 features)
  - PCA 50% (394 components)
  - PCA 60% (566 components)
  - PCA 70% (784 components)
  - PCA 80% (1,065 components)
  - PCA 90% (1,457 components)
  - PCA 95% (1,748 components)

- **Evaluation Protocol**: Each scenario is evaluated across 5 distinct initialization seeds ([10, 20, 30, 42, 50]) with n_init=10 and k=6.

📈 **Key Experimental Findings**
1. **Optimal Trade-off at PCA 90%**: Retaining 90% cumulative variance reduces feature dimensionality by 70.86% (from 5,000 to   1,457 dimensions) and dense matrix memory footprint from 120.00 MB to 34.97 MB, while maintaining external clustering performance comparable to the full-dimensional baseline (ARI = 0.1880 ± 0.0269 vs. 0.1872 ± 0.0120; NMI = 0.3520 ± 0.0259 vs. 0.3511 ± 0.0154).
2. **Internal Metric Behavior**: Silhouette scores in the reduced PCA space increase monotonically as dimensionality decreases (peaking at PCA 50% with 0.0212), illustrating the mitigation of distance concentration in high-dimensional Euclidean spaces.
3. **Semantic Overlap**: Contingency analysis reveals strong cluster purity for distinct domains (rec.sport.baseball and comp.graphics), whereas sociopolitical and religious discussions (talk.politics.misc and talk.religion.misc) exhibit substantial lexical overlap.
