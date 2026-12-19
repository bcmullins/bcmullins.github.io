---
layout: post
title: "New Paper - PRIME: A Modular Approach for Private Synthetic Data"
categories: DifferentialPrivacy NewPaper
mathjax: true
---

I have a [new paper](https://arxiv.org/abs/2612.02183) out with my colleagues from UMass Amherst, which studies the problem of scalable private tabular synthetic data. Differentially private synthetic data allows users to work with a dataset that preserves the statistical properties of the original data while ensuring individual privacy. Typical approaches to synthetic data generation work by first privately measuring a set of statistics from the original dataset, then learning a model of the data distribution that matches those noisy statistics, and finaly sampling synthetic records from that model. However, as the number of measurements grows, the model learning step for principled approaches such as [Private-PGM](https://arxiv.org/abs/1901.09136) becomes computationally intractable. This limits the applicability of these methods to sparse collections of measurements; however, state-of-the-art query answering mechanisms such as [ResidualPlanner](https://arxiv.org/abs/2305.08175) and [AIM+GReM](/fast-private-adaptive-queries) produce dense collections of measurements that are incompatible with existing synthesis tools.

PRIME overcomes this challenge by separating the density of the measurements from learning the data distribution. Our method generates a compact pool of candidate records and efficiently re-weights them to match the noisy statistics and maximize entropy with respect to the restricted support. This modular design unlocks fast, high-fidelity synthetic data from query anwering methods that were previously impractical to use for data generation.

Abstract:
>Generating differentially private (DP) synthetic tabular data remains a challenge, particularly when leveraging state-of-the-art query-answering mechanisms like ResidualPlanner or AIM+GReM. These mechanisms offer high utility through dense measurement collections $\mathcal{M}$; however, they are incompatible with existing synthesis tools. Specifically, graphical-model-based synthesis via PrivatePGM becomes intractable as the collection of private measurements becomes dense. We introduce PRIME (Private Re-weighting of Initial Model Estimates), a scalable framework that decouples the synthesis process from the complexity of the measurement set by restricting the support to a subset of the overall domain. PRIME transforms the synthesis problem into a convex re-weighting task over a support set of size $K$. This formulation achieves an $\mathcal{O}(K \cdot \| \mathcal{M} \|)$ per-iteration complexity, providing a drop-in solution for synthesis from any collection of privatized measurements. We show that, when provided the same measurements, PRIME achieves error comparable to PrivatePGM while handling dense measurement sets where PrivatePGM fails. We prove that PRIME's expected loss approaches PrivatePGM's optimum at rate $\mathcal{O}(e^{D_2}/K)$, where $D_2$ measures the mismatch between the support generator and the target distribution. This theoretical relationship is demonstrated in an ablation study. Further empirical evaluation demonstrates that PRIME enables high-fidelity synthesis from query-answering mechanisms that were previously unusable for data generation.


The preprint is available on [arXiv](https://arxiv.org/abs/2612.02183). This paper appeared at [NeurIPS 2026](https://nips.cc/Conferences/2026).

<figure style="margin: 20px 0px">
    <div style="display: flex; justify-content: center; gap: 15px">
        <img src="/images/blog/paintings/Marly-Sisley-1876.jpg">
    </div>
    <figcaption style="text-align: center; font-size: 12px;"><a href="https://en.wikipedia.org/wiki/Flooding_at_Port-Marly">Flooding at Port-Marly (1876)</a> by <a href="https://en.wikipedia.org/wiki/Alfred_Sisley">Alfred Sisley</a></figcaption>
</figure>