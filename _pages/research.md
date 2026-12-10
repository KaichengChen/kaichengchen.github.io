---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
redirect_from:
  - /research
---

## Working Papers

<div class="paper">
  <h3 class="paper__title">"Linear Regression with Common Unobserved Heterogeneity"</h3>
  <p class="paper__authors">with <strong>Hugo Freeman</strong></p>
  <p class="paper__meta">First circulation <strong>2026</strong> · arXiv:2610.25589</p>
  <p class="paper__links">
    <a class="chip" href="https://arxiv.org/html/2610.25589v1">arXiv</a>
  </p>
  <details class="paper__abstract">
    <summary>Abstract</summary>
    <p>We study inference on common slope parameters in linear panel models with two-way unobserved heterogeneity. In linear regression, bias arises from unobserved heterogeneity that is shared between the residual and the covariates. Our common unobserved heterogeneity (CUH) estimator targets this common variation directly: it searches over functionals of the residualised outcome for variation that also resides in the covariates, and seeks to further project out only bias-inducing variation. This makes the estimator less sensitive to weak outcome factors while avoiding the complete removal of exogenous variation in covariates that is unrelated to the confounding heterogeneity. We develop a weak-factor theory based on a singular-value strength index and establish root-NT asymptotic normality of the cross-fitted CUH estimator. Under homoskedastic errors, its asymptotic variance is no larger than that of a common correlated effects factor estimator. Simulations and empirical applications illustrate the resulting bias–variance trade-off and the gains from selectively removing common variation.</p>
  </details>
</div>

<div class="paper">
  <h3 class="paper__title">"Fixed-smoothing Uniform Inference for Quantile Regression"</h3>
  <p class="paper__authors">with <strong>Antonio F. Galvao, Seunghwa Rho, Timothy J. Vogelsang, Jungmo Yoon</strong></p>
  <p class="paper__meta">First circulation <strong>2026</strong> · arXiv:2609.05883</p>
  <p class="paper__links">
    <a class="chip" href="https://arxiv.org/abs/2609.05883">arXiv</a>
    <a class="chip" href="https://github.com/seunghwaRho/QRfs">R package</a>
  </p>
  <details class="paper__abstract">
    <summary>Abstract</summary>
    <p>This paper develops fixed-smoothing inference methods for time-series quantile regression that are robust to heteroskedasticity and autocorrelation. Our approach is uniformly valid over quantile levels and accounts for dependence over time and across quantiles. It enables uniform confidence bands, Wald and Sup-t tests for joint hypotheses, and tests of shape restrictions, providing a unified framework for assessing heterogeneity in quantile effects. Under weak dependence, uniform inference for quantile regression processes is non-pivotal because the limiting distributions depend on the long-run covariance structure across quantiles. To address this issue, we develop two complementary approaches. The uniform-in-tau method estimates this structure and simulates the non-pivotal limiting distribution. For certain tests involving finitely many quantiles, the stack-Wald method delivers pivotal fixed-smoothing inference. We establish the asymptotic validity of both approaches. Simulations show improved size control over existing HAC-based procedures while maintaining good power. An application to stock-return prediction reveals substantial heterogeneity in predictive effects.</p>
  </details>
</div>

<div class="paper">
  <h3 class="paper__title">"Cross-Fitting-Free Debiased Machine Learning with Multiway Dependence"</h3>
  <p class="paper__authors">with <strong>Harold D. Chiang</strong></p>
  <p class="paper__meta">First circulation <strong>2026</strong> · arXiv:2602.11333</p>
  <p class="paper__links">
    <a class="chip" href="https://arxiv.org/abs/2602.11333">arXiv</a>
    <a class="chip" href="https://github.com/KaichengChen/fullsampleDML-r">R package</a>
    <a class="chip" href="https://github.com/KaichengChen/fullsampleDML-python">Python package</a>
  </p>
  <details class="paper__abstract">
    <summary>Abstract</summary>
    <p>This paper develops an asymptotic theory for two-step debiased machine learning (DML) estimators in generalised method of moments (GMM) models with general multiway clustered dependence, without relying on cross-fitting. While cross-fitting is commonly employed, it can be statistically inefficient and computationally burdensome when first-stage learners are complex and the effective sample size is governed by the number of independent clusters. We show that valid inference can be achieved without sample splitting by combining Neyman-orthogonal moment conditions with a localisation-based empirical process approach, allowing for an arbitrary number of clustering dimensions. The resulting debiased GMM estimators are shown to be asymptotically linear and asymptotically normal under multiway clustered dependence. A central technical contribution of the paper is the derivation of novel global and local maximal inequalities for empirical processes indexed by general classes of functions for separately exchangeable arrays, which underpin our theoretical arguments and are of independent interest.</p>
  </details>
</div>

<div class="paper">
  <h3 class="paper__title">"Inference in High-Dimensional Panel Models: Two-Way Dependence and Unobserved Heterogeneity"</h3>
  <p class="paper__meta"><span class="badge">🏆 Best Student Paper Award, MEG 2024</span></p>
  <p class="paper__meta">First circulation <strong>2025</strong> · arXiv:2504.18772</p>
  <p class="paper__links">
    <a class="chip" href="https://arxiv.org/abs/2504.18772">arXiv</a>
    <a class="chip" href="/papers/TW_DML_LASSO_CRE.pdf">latest version</a>
    <a class="chip" href="/code-replication/twlasso_paneldml_replication.zip">code &amp; replication</a>
  </p>
  <details class="paper__abstract">
    <summary>Abstract</summary>
    <p>Panel data allows for the modeling of unobserved heterogeneity, significantly raising the number of nuisance parameters and making high dimensionality a practical issue. Meanwhile, temporal and cross-sectional dependence in panel data further complicates high-dimensional estimation and inference. This paper proposes a toolkit for high-dimensional panel models with large cross-sectional and time sample sizes. To reduce the dimensionality, I propose a variant of LASSO for two-way clustered panels. While being consistent, the convergence rate of LASSO is slow due to the cluster dependence, rendering inference challenging in general. Nevertheless, asymptotic normality can be established in a semiparametric moment-restriction model by leveraging a clustered-panel cross-fitting approach and, as a special case, in a partial linear model using the full sample. In an exercise of estimating multiplier using panel data, I demonstrate how high dimensionality could be hidden and the proposed toolkit enables flexible modeling and robust inference.</p>
  </details>
</div>

<div class="paper">
  <h3 class="paper__title">"Endogenous Control Bias and Correction with Nonparametric Methods"</h3>
  <p class="paper__authors">with <strong>Kyoo il Kim</strong></p>
  <p class="paper__meta">First circulation <strong>2024</strong> · arXiv:2401.14395</p>
  <p class="paper__links">
    <a class="chip" href="https://arxiv.org/abs/2401.14395">arXiv</a>
    <a class="chip" href="/code-replication/endo_controls_replication.zip">code &amp; replication</a>
  </p>
  <details class="paper__abstract">
    <summary>Abstract</summary>
    <p>Controls are often needed to make a treatment or instrument conditionally valid, yet they may be related to unobserved outcome determinants. We show that restricted parametric adjustment can fail to recover the structural average response even when the structural model is correctly specified. Under conditional independence and sufficient conditional treatment variation, flexible conditional mean methods identify the structural average response in a nonseparable model, while a control function extension accommodates endogenous treatments with conditionally valid instruments. We develop a specification test to guide the choice between restricted and flexible functional forms. Simulations and a China shock application illustrate the methods.</p>
  </details>
</div>

<div class="paper">
  <h3 class="paper__title">"Another Look at the Linear Probability Model and Nonlinear Index Models"</h3>
  <p class="paper__authors">with <strong>Robert S. Martin</strong> and <strong>Jeffrey M. Wooldridge</strong> <span class="badge">R&amp;R at <em>Econometric Reviews</em></span></p>
  <p class="paper__meta">First circulation <strong>2023</strong> · arXiv:2308.15338</p>
  <p class="paper__links">
    <a class="chip" href="https://arxiv.org/abs/2308.15338">arXiv</a>
    <a class="chip" href="/papers/LPM_CMW.pdf">latest version</a>
    <a class="chip" href="/code-replication/lpm_simulation_post.zip">code &amp; replication</a>
  </p>
  <details class="paper__abstract">
    <summary>Abstract</summary>
    <p>We reassess the linear probability model (LPM) for binary responses from the perspective of average partial effects (APEs). Under certain conditions, the LPM recovers APEs even when the true response probability is nonlinear. Outside these scenarios, we demonstrate in simulations that having a large fraction of fitted values in [0, 1] is neither necessary nor sufficient for OLS to approximate the APEs well, which contradicts the common rationale. We further investigate and refine an ad hoc trimming procedure to reduce bias for LPM, and establish its statistical properties by relating it to a numerically equivalent nonlinear least squares estimator.</p>
  </details>
</div>

## Publication

<div class="paper">
  <h3 class="paper__title">"Fixed-b Asymptotics for Panel Models with Two-Way Clustering"</h3>
  <p class="paper__authors">with <strong>Timothy J. Vogelsang</strong> · <em>Journal of Econometrics</em>, 2024, 244(1): 105831</p>
  <p class="paper__meta">First circulation <strong>2023</strong> · arXiv:2309.08707</p>
  <p class="paper__links">
    <a class="chip" href="https://arxiv.org/abs/2309.08707">arXiv</a>
    <a class="chip" href="https://www.sciencedirect.com/science/article/abs/pii/S0304407624001763">published version</a>
  </p>
  <p class="paper__code">STATA command: <code>xtregtfb</code>. Installation: type <code>net from https://kaichengchen.github.io/statafile/</code> in STATA.</p>
  <details class="paper__abstract">
    <summary>Abstract</summary>
    <p>This paper studies a cluster robust variance estimator proposed by Chiang, Hansen and Sasaki (2024) for linear panels. First, we show algebraically that this variance estimator (CHS estimator, hereafter) is a linear combination of three common variance estimators: the one-way unit cluster estimator, the "HAC of averages" estimator, and the "average of HACs" estimator. Based on this finding, we obtain a fixed-b asymptotic result for the CHS estimator and corresponding test statistics as the cross-section and time sample sizes jointly go to infinity. Furthermore, we propose two simple bias-corrected versions of the variance estimator and derive the fixed-b limits. In a simulation study, we find that the two bias-corrected variance estimators along with fixed-b critical values provide improvements in finite sample coverage probabilities. We illustrate the impact of bias-correction and use of the fixed-b critical values on inference in an empirical example on the relationship between industry profitability and market concentration.</p>
  </details>
</div>
