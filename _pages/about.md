---
permalink: /
title: "About Me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a fourth-year Ph.D. candidate in Artificial Intelligence at the [Faculty of Engineering and IT](https://eng.unimelb.edu.au/), [University of Melbourne](https://www.unimelb.edu.au/), where I am fortunate to be advised by [Dr. Feng Liu](https://fengliu90.github.io/index.html) and Dr. Liuhua Peng. I am a member of the [Trustworthy Machine Learning and Reasoning Group](https://github.com/tmlr-group) (TMLR, Melbourne).

My research strengthens the statistical foundations of modern AI through hypothesis testing and trustworthy machine learning. I am especially interested in data problems for machine learning, deep learning and large language models, where I bring statistical guarantees to questions that are usually answered by heuristics:

* **Data selection for LLM training.** Certified, selector-agnostic coreset selection for pre-training and instruction tuning, so that a small set of samples provably improves the fine-tuned model.
* **Machine-generated text detection.** Anytime-valid sequential tests (e-values / betting) that detect LLM-generated content in online streams with strict false-positive control, even under domain shift.
* **Benchmark contamination detection.** Held-out-free detection of QA benchmark leakage into LLM training data, with controlled false-positive rates.
* **Non-parametric hypothesis testing.** Two-sample and independence tests with learned kernels and representations, and their use in adversarial detection, semi-supervised representation learning and machine-unlearning evaluation.

I am currently on the job market for research scientist / applied scientist roles on data for large language models (data selection, data quality and evaluation, synthetic data, and content detection). *Please feel free to reach out for research, collaborations, or a casual chat.*

[Email](mailto:xunyetian.ml@gmail.com) / [Google Scholar](https://scholar.google.com.au/citations?user=_Juz1AsAAAAJ&hl=en&oi=ao) / [GitHub](https://github.com/yeager20001118)

# Selected Publications

(<sup>^</sup> equal contribution)

* **TriBet: Relative E-values for Online Machine-generated Text Detection**  
  **Xunye Tian**, Zhijian Zhou, Liuhua Peng, Jared Collette, Dino Sejdinovic, Yue Yang, Feng Liu  
  *NeurIPS 2026* \| [[Paper]](https://neurips.cc/virtual/2026/poster/155489)  
  A level-α sequential test that detects machine-generated text against both human and machine references with a witness score, plus a conformal test-inclusive domain-shift betting strategy. Faster and more powerful detection across 15 source LLMs and 8 proxy models while keeping false positives strictly controlled.

* **LOTTERY: Learning from Reference-Only Samples in Two-Sample Testing under Size Asymmetry**  
  **Xunye Tian**, Zhijian Zhou, Liuhua Peng, Feng Liu  
  *ICML 2026* \| [[arXiv]](https://arxiv.org/abs/2606.08460) \| [[Code]](https://github.com/yeager20001118/lottery-two-sample-testing-paper)  
  Few-shot two-sample testing under severe size asymmetry: learn representations from abundant reference data only, aggregate them with an uncertainty-guided scheme, and keep permutation-based Type-I error control with a consistent aggregated test.

* **DUAL: Learning Diverse Kernels for Aggregated Two-sample and Independence Testing**  
  Zhijian Zhou<sup>^</sup>, **Xunye Tian**<sup>^</sup>, Liuhua Peng, Chao Lei, Antonin Schrab, Danica J. Sutherland, Feng Liu  
  *NeurIPS 2025* \| [[arXiv]](https://arxiv.org/abs/2510.11140)  
  Kernel aggregation does not automatically raise test power because learned kernels can be highly redundant. DUAL builds diversity into the aggregated U-statistic and jointly learns a diverse, powerful kernel set for both two-sample and independence testing.

Other work covers certified data selection for LLM instruction tuning, benchmark contamination detection, uncertainty-aware adversarial detection, kernel closeness and relative similarity testing, and deep-kernel optimisation for two-sample tests (NeurIPS 2026, ICML 2026, UAI 2025, NeurIPS 2025, ADC 2023). The full list is on my [Google Scholar](https://scholar.google.com.au/citations?user=_Juz1AsAAAAJ&hl=en&oi=ao).

# Education

* 2023.10 - present, University of Melbourne, Ph.D. in Artificial Intelligence, advised by [Dr. Feng Liu](https://fengliu90.github.io/) and Dr. Liuhua Peng.
* 2022.3 - 2023.7, University of Melbourne, Master of Data Science (Deep Learning), High Distinction.
* 2018.7 - 2022.3, University of Melbourne, B.Sc. in Data Science.

# Honours and Awards

* NeurIPS 2026 Golden Reviewer, 2026.
* University of Melbourne AI Group Funding, 2026.
* Melbourne Research Scholarship, University of Melbourne, 2023.
* Melbourne Welcome Grant, University of Melbourne, 2023.

# Academic Service

* *Conference Reviewer:* ICML, NeurIPS, ICLR, UAI, AISTATS, AJCAI, etc.
* *Journal Reviewer:* Neural Networks (NEUNET), TMLR, TAS, etc.

# Teaching

* MAST90139: Statistical Modelling for Data Science (2025 S1, 2026 S1)
* COMP90041: Programming and Software Development (2026 S1)
* COMP90051: Statistical Machine Learning (2024 S1, 2024 S2, 2025 S1, 2025 S2)
* MAST90138: Multivariate Statistics for Data Science (2024 S2, 2025 S2)
