# Human CCEP/ECoG Small-Sample Causal Manifold Modeling

## Method Summary and Validation Contract

Version: 2.0  
Date: 2026-12-02

## 1. Scope

This document summarizes a staged modeling approach for human intracranial electrocorticography (ECoG) during single-pulse electrical stimulation (SPES), with an emphasis on clinical CCEP datasets such as OpenNeuro `ds004080`.

The primary goal is:

> Predict the physical ECoG response after a known stimulation pulse from pre-stimulus neural history and the known stimulation plan, and test the prediction on trials, stimulation sites, sessions, and patients that were not used for fitting or model selection.

The approach is not a claim of whole-brain simulation, clinical efficacy, or identification of biological connectivity from latent coordinates.

## 2. Experimental Paradigm

`ds004080` is not a cognitive task dataset. The recorded condition is resting clinical SPES:

- a bipolar pair of electrodes receives a single pulse;
- all other ECoG contacts are recorded;
- the pulse is typically 1 ms and monophasic in this dataset;
- nominal current is commonly reported from 2 to 8 mA;
- many nominal current values are marked as suggested and may differ from the delivered current;
- no cue-delay-choice, correct-error, or behavioral task labels are available.

The analysis unit is a pulse-aligned trial:

- history: pre-stimulus ECoG and known stimulation history;
- input: known stimulation site, nominal current, pulse width, and event timing;
- artifact/early window: 0 to 150 ms after pulse onset;
- main late-response window: 150 to 1000 ms;
- optional early N1 window: approximately 9 to 100 ms, analyzed separately with a dedicated artifact strategy.

An N1 component is the first prominent negative CCEP deflection. It is an observation-level early response marker, not a direct measure of anatomical connectivity.

## 3. Causal Forecasting Contract

Forecast inputs:

- ECoG history strictly before the prediction onset;
- known or planned future stimulation events;
- stimulation contact pair;
- pulse width;
- nominal current as a condition covariate;
- available metadata describing session/background state when known at prediction time.

Forbidden inputs:

- future ECoG samples;
- a state inferred from future observations;
- normalization, PCA, dPCA, CEBRA, or alignment statistics fitted on the test run;
- condition outcomes chosen after seeing responses;
- interpolation of missing artifacts as if they were observed neural signal.

The forecast and evaluation interfaces must be separate. Training may use labels, but inference cannot receive future neural measurements.

## 4. Preprocessing Principles

### 4.1 Timing and units

- Read events from BIDS `events.tsv`.
- Use `trial_type=electrical_stimulation` and `sub_type=SPESclin`.
- Preserve the distinction between the planned pulse, hardware trigger, and actual delivered output.
- Preserve source sampling rate and resample only after an explicit anti-aliasing filter.
- Convert voltage to a single physical unit such as microvolts before modeling.

### 4.2 Stimulation artifacts

- Handle the pulse and immediate recovery before temporal filtering.
- Use a narrow sample-and-hold or bounded interpolation around the direct pulse.
- Exclude direct stimulation contacts from target scoring.
- Consider excluding nearby contacts when evidence supports volume conduction.
- Record invalid masks per time and channel.
- Do not use a broad cross-trial template subtraction for CCEP analysis when the template would remove the evoked CCEP itself.

### 4.3 Filters

For forecasting, use causal filters or filters with strictly finite prior support.

Recommended waveform branch:

- causal highpass around 0.5 Hz;
- causal notch or line-noise removal where needed;
- causal lowpass around 40 Hz;
- output grid around 128 Hz.

Do not use `filtfilt` for a causal forecast model. A zero-phase analysis may be reported as retrospective diagnostics, but not as input to a forward causal model.

### 4.4 Artifact masks

Artifacts should remain explicit masks, not be replaced by zeros.

If a clinical artifact overlaps any part of a target interval:

- mark the affected time samples invalid;
- exclude those samples from loss and scoring;
- retain the trial and its failure metadata instead of silently dropping it;
- do not include artifact-contaminated history in model input.

## 5. Reference Choice

The original dataset reference should be retained as the primary reference for comparability with the source CCEP literature.

Possible sensitivity analyses:

- group CAR within a physically defined grid or strip;
- spatial median reference;
- bipolar reference when adjacent-contact geometry is known;
- Laplacian reference only when true physical adjacency is known or defensible.

Reference operations should:

- use only good ECoG channels;
- remove the two direct stimulation contacts from the reference calculation for each trial;
- occur after stimulation artifact handling;
- be compared using N1 morphology, late-waveform prediction, and spatial coherence.

Reducing pairwise correlation alone is not sufficient evidence that a reference is better. A reference can reduce spatial coherence while also attenuating focal physiological responses.

## 6. Feature Banks

### 6.1 \(X_\text{wave}\): physical waveform

Purpose:

- primary prediction target;
- preserves polarity, N1 sign, latency, and complete temporal morphology;
- measured in physical units.

Typical representation:

- 16 selected ECoG channels;
- 128 Hz;
- 150-1000 ms;
- returned to microvolts for scoring.

### 6.2 \(X_\text{env2}\): energy manifold

For each selected narrow band:

\[
z(t)=x(t)+i\mathcal{H}[x(t)]
\]

\[
p(t)=|z(t)|^2
\]

Use:

\[
e(t)=\log_{10}(p(t)+\epsilon)
\]

with window averaging and explicit validity masks.

Purpose:

- smoother low-dimensional representation;
- stable representation of energy and variance;
- input to PCA, dPCA, SFA, DMD, and soft-constrained latent trajectories.

Limitations:

- removes polarity and absolute phase;
- cannot reconstruct N1 alone;
- is not a substitute for physical waveform prediction.

### 6.3 \(X_\text{phase}\): complex phase branch

Use narrowband analytic signals and Hermitian covariance only when:

- phase consistency is repeatable across trials;
- complex modes are not severely degenerate;
- phase differences survive surrogate testing;
- phase alignment is stable across runs;
- electrode geometry supports a spatial-gradient interpretation.

Complex PCA requires explicit gauge fixing. A phase difference is not automatically a propagation direction or anatomical connection.

### 6.4 High-frequency envelope

When raw sampling and hardware filters support it, a high-gamma envelope branch, for example 65-140 Hz, may be analyzed as an auxiliary observation of local population activity.

This branch:

- does not permit a 128 Hz low-pass waveform to be described as high-gamma waveform prediction;
- must be processed from the original high-rate signal;
- requires its own filtering and artifact mask;
- should be tested as a separate feature ablation.

## 7. Frequency Bands

### 7.1 Primary policy

Fixed classical bands are the first-line shared representation:

| Band | Range |
|---|---|
| theta | 4-8 Hz |
| alpha | 8-13 Hz |
| beta | 13-30 Hz |
| low gamma | 30-40 Hz in a 40 Hz / 128 Hz branch |

For a high-rate branch with adequate anti-aliasing and signal quality, higher gamma bands may be added separately.

### 7.2 Data-driven bands

Subject-specific bands may be estimated with a fixed-band baseline, but:

- estimate them from pre-stimulus resting/background windows;
- never use the 0-150 ms evoked transient as the band-discovery signal;
- do not concatenate trial windows without accounting for discontinuities;
- stratify sampled trials across stimulation sites and regions;
- fit them only in training data;
- compare their boundaries on an independent run;
- require downstream predictive benefit before promotion.

The frequency-band count should not be forced merely to match a classical five-band taxonomy. If peak evidence supports two bands, report two bands rather than relabeling a forced five-band partition.

When a 40 Hz low-pass is applied, 30-45 Hz should not be described as fully observed. Use 30-40 Hz or define a separate higher-bandwidth branch.

## 8. Site, Current, and Time

For a balanced \(site \times time\) tensor:

- `site`: bipolar stimulation-contact pair or a prespecified anatomical group;
- `time`: fixed post-stimulus time bins or windows;
- repeated trials: equal or explicitly balanced across sites.

### dPCA

Standard dPCA requires a complete condition-by-trial tensor. It is appropriate for:

\[
\text{feature} \times \text{stimulation site} \times \text{trial} \times \text{time}
\]

when every retained site has the same usable trial count.

SPES creates a channel-level missing-data issue because the directly stimulated pair differs across trials. Standard dPCA cannot directly consume trial-specific channel masks. Options are:

1. aggregate each anatomical region from non-stimulated channels;
2. construct a complete fixed observation space;
3. use an explicit missing-data latent-variable model;
4. avoid dPCA when neither is defensible.

### Current as a dPCA factor

`current` should not be treated as a universal dPCA factor merely because the events file contains current values.

It is identifiable only if:

- the same stimulation site is tested at multiple current levels;
- current levels are repeated;
- the site-by-current design is sufficiently balanced;
- actual delivered current is known well enough for the intended claim.

In many clinical SPES runs, each site is tested at one current level. Across patients, current is often confounded with protocol, pathology, anatomy, and site.

When current is not crossed with site:

- current and site main effects are not separable;
- site-by-current interaction cannot be estimated;
- a dPCA current component is not interpretable.

Use current as a continuous or categorical input covariate in regression or a controlled latent-dynamics model, or restrict it to runs with an explicit repeated-current design.

## 9. Linear Representation Toolkit

### PCA

Run PCA separately on:

- physical waveform;
- envelope-squared features.

Use training-only statistics and test projection.

### dPCA

Use for balanced stimulation-site by time structure. Treat it as a descriptive decomposition unless its latent features improve an independent forecasting endpoint.

### SFA

Use on envelope or other smooth representations, not directly on high-frequency raw waveforms.

### jPCA

Fit on PCA-reduced condition-mean trajectories after evidence of rotation. Compare skew-symmetric explanatory power with phase-randomized or time-shifted surrogates.

### DMD

Apply to low-dimensional latent or condition-mean trajectories. Report modal frequency and damping, but do not infer an attractor from a one-second transient alone.

### CCA and Procrustes

Use for cross-run or anatomically matched cross-patient alignment after freezing the representation. Never fit test-run rotation before declaring a held-out result.

### CEBRA

Use as a secondary nonlinear embedding after PCA/dPCA and controlled latent models. Compare with identical inputs and decoders. Supervised CEBRA measures representational capacity and requires held-out labels for any generalization claim.

## 10. Input-Conditioned Soft-Constrained Manifold

A manageable first model represents future latent trajectories with a smooth basis:

\[
z(t)=\sum_k \phi_k(t)a_k
\]

\[
a=f_\theta(h_\text{history}, u_\text{plan}, \text{site})
\]

\[
\hat y(t)=D_\psi z(t)
\]

where:

- \(h_\text{history}\) contains only pre-onset data;
- \(u_\text{plan}\) contains known future stimulation;
- \(a\) is a low-dimensional coefficient vector;
- \(\phi_k(t)\) is a fixed or learned smooth temporal basis;
- the decoder returns physical ECoG values.

Illustrative soft penalties:

- waveform reconstruction error;
- envelope representation error;
- temporal smoothness;
- SFA-like slow-feature penalty;
- low-order/DMD residual;
- regional spatial-graph smoothness;
- input-kernel smoothness;
- cross-run subspace alignment;
- parameter regularization;
- uncertainty/calibration.

Cross-run or cross-site alignment penalties must use only training runs, pseudo-runs, or training folds. A sealed test run cannot participate in fitting those penalties.

The constraints are inductive biases, not measured physiology. Required ablations include:

- unconstrained waveform PCA;
- waveform only;
- envelope only;
- combined waveform and envelope;
- one constraint at a time;
- all soft constraints;
- no history input;
- no stimulation-site input;
- no graph constraint;
- no cross-run alignment.

## 11. Model Ladder

The method should be evaluated in order:

1. condition/site template;
2. causal persistence or history-only baseline;
3. causal input FIR;
4. causal ARX or autoregressive state baseline;
5. waveform PCA;
6. envelope-squared PCA;
7. balanced site-by-time dPCA;
8. soft-constrained latent trajectory;
9. ordinary linear state-space model;
10. nonlinear candidate such as CTRNN/coRNN;
11. complex-phase branch if qualified;
12. hierarchical shared dynamics with patient-specific readouts.

Each model must expose:

- exact inputs available at prediction time;
- output units and time axis;
- number of parameters or a comparable complexity measure;
- training and validation protocol;
- random seeds;
- failure behavior;
- saved predictions before scoring.

Naming must match implementation. A direct multi-output ridge model should not be called an ARX model, and a site-conditioned DCT regression should not be called an input FIR without the corresponding convolution/recursion structure.

## 12. Validation

### 12.1 Within-subject

- split complete trials by condition and time;
- purge overlapping pre-processing support windows;
- use training for fitting;
- use validation for hyperparameters;
- freeze model and predictions before opening test outcomes.

### 12.2 Cross-run

Fit on one complete run and evaluate the frozen model on another complete run.

No run used for model selection may later be called an independent replication.

### 12.3 Cross-site

Leave-one-stimulation-site-out is a useful spatial generalization test, but it is not equivalent to an unseen patient.

For a strict test:

- re-estimate normalization, PCA, band definition, and channel selection inside each training fold;
- exclude all trials of the held site from every data-dependent step;
- report per-site metrics;
- call the result within-patient unseen-site interpolation, not zero-shot whole-brain modeling.

### 12.4 Cross-patient

Use grouped patient-level holdout. A shared model must have:

- shared input encoding;
- shared dynamics or latent basis;
- patient-specific observation maps;
- optional low-rank patient dynamics offsets;
- patient-balanced metrics;
- leave-one-patient-out or grouped cross-validation.

Two patients are a case series, not a population study.

## 13. Metrics

Primary waveform metrics:

- condition-balanced MSE in physical units;
- RMSE;
- skill against a frozen condition-template baseline;
- N1 amplitude error;
- N1 latency error;
- response onset, peak, and recovery timing.

Auxiliary metrics:

- band-envelope error;
- spatial-pattern correlation;
- cross-region covariance;
- subspace angle and Procrustes residual;
- interval coverage;
- distribution score.

Do not combine waveform and spike/rate metrics into an arbitrary single score. For each modality, define its own primary endpoint and report tradeoffs.

## 14. Required Statistical Controls

- patient-balanced aggregation;
- site-balanced aggregation;
- bootstrap or hierarchical resampling by patient/site;
- paired tests for competing models on identical trials;
- label/site permutation tests;
- temporal shuffles or phase surrogates appropriate to each claim;
- multiple-comparison correction;
- seed robustness;
- predeclared minimum effect size;
- complete negative results.

For dPCA, a p-value comparing the tuned embedding to a site-shuffled null does not test whether tuning improves over fixed bands. A fixed-vs-tuned claim requires a paired permutation or bootstrap on the difference.

## 15. Non-Claims

Do not claim:

- whole-brain prediction from a partial ECoG montage;
- clinical efficacy or treatment selection;
- direct anatomical connectivity from statistical coupling;
- biological E/I identity from latent dimensions;
- arbitrary stimulation generalization from a single current or site;
- unseen-patient generalization from within-patient leave-site-out testing;
- calibrated probabilities when only point predictions were fitted;
- accurate point-neuron firing times from ECoG envelopes;
- 500 Hz prediction from a 40 Hz low-pass model.

## 16. Minimal Pilot Sequence

1. Audit BIDS metadata, events, units, coordinates, artifacts, and source hashes.
2. Build causal waveform and envelope tensors with per-time masks.
3. Verify N1 timing against an independent reference implementation.
4. Freeze condition-template, persistence, FIR, and ARX baselines.
5. Run waveform and envelope PCA.
6. Run balanced site-by-time dPCA as a descriptive analysis.
7. Train the soft-constrained latent trajectory model.
8. Compare with linear SSM and nonlinear RNN candidates under comparable information.
9. Evaluate on a held-out run.
10. Repeat the frozen protocol on a second patient or a held-out site.
11. Report all failures, uncertainty, support limits, and negative controls.

## 17. Interpretation

Low dimensionality is selected by an objective and validated by a task. It is not a property that should be assumed from a small embedding alone.

The most useful objectives for CCEP are:

- predictive sufficiency for the physical future waveform;
- sensitivity to the known stimulation plan;
- stability across independent runs;
- reproducible spatial geometry;
- calibrated uncertainty;
- a small number of patient-specific deviations around a shared population prior.

Slowness is only one possible regularizer. Stability, input relevance, reconstruction, and prediction should be tested separately.

## 18. Reference Pilot Status

An initial external pilot executed this design on one adult and one child CCEP run.

Useful findings:

- the N1 timing pipeline agreed closely with an independent CCEP derivative for the adult case;
- a balanced site-by-time envelope decomposition was possible;
- direct linear state-space rollout was unstable in both cases;
- a smooth, input-conditioned latent-trajectory model produced small positive development-set skill in both cases;
- the child model's largest ablations were removal of stimulation-site information and spatial graph smoothing.

Important limitations:

- each test set contained one trial per stimulation site;
- each patient contributed one run;
- there was no independent-run replication;
- the tuned-band and fixed-band forecasting results were effectively tied;
- the reported dPCA p-value tested the tuned representation against a shuffled-site null, not tuned against fixed bands;
- leave-site-out normalization and representation components were partly estimated before holding out the site;
- local artifacts covering less than one quarter of a trial were not explicitly masked per time sample.

Consequently, the pilot supports implementation feasibility and motivates further work. It does not yet provide confirmatory evidence that subject-specific bands outperform fixed bands or that the latent model generalizes to new runs or patients.


---

## 19. Expert Critique Review and Revised Architecture (Version 1.1 Addendum) / 专家意见复核与架构修订

> **Scope / 适用范围:** This section extends and partially supersedes the assumptions in Sections 6–10 and 18. It separates confirmed design errors from plausible but unverified mechanistic explanations.
>
> **范围：** 本节扩展并部分修订第 6–10 节与第 18 节中的假设。这里明确区分“已经成立的设计错误”和“合理但尚未验证的机制解释”。

### 19.1 Executive verdict / 总体结论

The critique identifies three structural problems correctly:

1. a single straight-line 1/f correction is not adequate for a spectrum with a knee and regional spectral differences;
2. a compact real-valued voltage subspace does not naturally represent cross-regional phase offsets or travelling waves;
3. signed low-pass voltage and log band power should not be forced into one shared linear latent space.

These are reasons to redesign the representation and comparison protocol. They are not, by themselves, proof that any one of them caused the child jPCA result, the fixed-versus-tuned tie, or the small envelope ablation effect. Those causal attributions remain hypotheses until tested with factorial or ablation experiments.

这份意见准确抓到了三个结构性问题：第一，带拐点的无标度谱不能只用一条 log–log 直线去趋势；第二，实值低位电压空间不能自然紧凑地表示跨区相位差和行波；第三，有符号低通电压与频段对数功率不应被强行解释成同一个线性潜变量。

但这些问题只能支持“必须重构表示与比较协议”，不能单独证明它们就是幼儿 jPCA 不旋转、fixed 与 tuned 得分相同、或包络消融增益小的唯一原因。凡是因果归因，都应保留为待检验假设。

### 19.2 Claim-by-claim assessment / 逐项判断

| Expert claim / 专家意见 | Assessment / 判断 | Calibrated conclusion / 校准后的结论 |
|---|---|---|
| A first-order flatten_1f fit fails on a knee-shaped child spectrum and may create a broad false residual hump. | **Accepted as a major modeling risk.** A straight line cannot jointly represent a low-frequency plateau and a steeper high-frequency decay. | Refit the aperiodic component with a knee/power-law model. Whether the exact 4–25 Hz hump was artificial must be shown from residual spectra rather than assumed. |
| 用一阶直线 flatten_1f 拟幼儿拐点谱，可能制造宽大的假凸包。 | **接受为重要建模风险。** 不能用一条直线同时表示低频平台与高频陡降。 | 应改为拐点/广义幂律拟合；但“恰好形成 4–25 Hz 假凸包”仍需由残差谱与峰检测结果证明。 |
| Global channel averaging and a ±2.5 Hz shift cap impose adult band structure on children. | **Accepted as a serious design risk.** Spatial averaging can erase region-specific spectra, and the shift cap can prevent genuine developmental boundary changes. | Band discovery must be hierarchical and region-aware. The performance consequence is plausible but must be demonstrated, not inferred from the tie alone. |
| 全脑平均与 ±2.5 Hz 微调上限把成人频带结构强加给儿童。 | **接受为严重设计风险。** 空间平均会抹去区域谱差异，平移上限会妨碍真实的发育性边界变化。 | 应做分层、分区频带发现；它对性能的影响是合理假设，但不能只凭得分并列就断言因果。 |
| Child drowsiness or light sleep produced a large slow wave and therefore blocked jPCA rotation. | **Plausible confound, not established.** Large CCEP amplitude can also reflect current, impedance, electrode geometry, pathology, medication, or development. Absence of rotation is not specific to sleep. | Encode vigilance and pathology as measured covariates. Do not state “sleep caused jPCA failure” without state evidence and sensitivity analyses. |
| 幼儿困倦/浅睡导致大慢波，因此 jPCA 不旋转。 | **合理混杂假设，但未成立。** 大波幅也可能来自电流、阻抗、电极几何、病理、药物或发育。jPCA 不旋转并不能特异指向睡眠。 | 应把觉醒状态和病理作为实测协变量；没有状态证据与敏感性分析时，不能写成“睡眠导致 jPCA 失败”。 |
| Real-valued SVD causes phase cancellation across channels and trials. | **Mathematically correct as a limitation.** Complex phases become redundant sin/cos pairs or cancel under zero-lag linear mixing. The effect is strongest for phase-locked waves and phase-jittered oscillatory responses. | Real voltage PCA remains a valid negative/control model, but not a compact physiological oscillation model. Its exact contribution to M4 must be isolated experimentally. |
| 实值 SVD 会造成跨通道与跨试次相位相消。 | **作为局限在数学上成立。** 复相位会变成冗余的 sin/cos 分量，或在零延迟的线性混合中相消，尤其影响锁相波与相位抖动振荡。 | 实值电压 PCA 可以作为对照，但不能作为紧凑的生理振荡模型；其对 M4 的实际贡献仍需受控消融。 |
| Concatenating waveform and log power into one PCA is fundamentally ill-posed. | **Accepted as a structural defect.** A signed first-order quantity and a nonnegative second-order energy contain different information; high-gamma is absent from a 40 Hz waveform. One shared linear latent is not identifiable in general. | Replace hard concatenation with separate targets and, only if needed, an explicit nonlinear coupling model. This defect alone does not prove it caused every observed score difference. |
| 把波形与对数功率硬拼接进同一个 PCA 存在根本错配。 | **接受为结构缺陷。** 一阶有符号量与二阶非负能量承载不同信息，40 Hz 波形也不含 high-gamma。一般情况下无法用同一线性潜变量同时辨识二者。 | 应改为分离终点，必要时再做显式非线性耦合。该缺陷也不能单独证明所有得分现象都由它造成。 |
| Split slow signed potential and band-envelope targets. | **Accepted as the primary redesign.** Each target needs its own observation model, baseline, loss, and validation endpoint. | Do not compare one target’s metric against another. A dual-manifold result must beat both slow-only and envelope-only baselines. |
| 把慢电位与频段包络拆成两个终点。 | **接受为主要重构方向。** 每个终点都应有自己的观测模型、基线、损失和验证指标。 | 不能用一个终点的指标替代另一个；双流形必须同时超过 slow-only 与 envelope-only 基线才有意义。 |
| Use complex SVD or analytic DMD for 4–30 Hz phase-locked activity. | **Accepted only as a restricted branch.** Complex bases can absorb fixed spatial phase offsets, but they do not solve arbitrary trial-to-trial phase jitter or permit anatomical direction claims. | Require repeatable phase locking, gauge fixing, surrogate tests, causal preprocessing, and a held-out comparison against real PCA. |
| 对 4–30 Hz 锁相活动使用复 SVD 或解析 DMD。 | **仅接受为受限分支。** 复基可以吸收固定空间相位差，但不能解决任意跨试次相位抖动，也不能据此声称解剖传导方向。 | 需满足相位一致性、gauge 固定、替代检验、因果预处理，并在留出数据上与实值 PCA 对比。 |
| Add knee fitting and regional clustering to band discovery. | **Accepted.** Use generalized power-law or knee fits, robust to peaks and line noise, with partial pooling across patients and regions. | Fit only in training/background data, freeze candidate bands, and require independent-run predictive benefit. Avoid an unrestricted peak search that overfits. |
| 加入拐点拟合与分区聚类。 | **接受。** 应使用抗峰、抗线噪声的广义幂律/拐点模型，并在患者和区域间做部分池化。 | 只能在训练/背景数据上拟合，冻结候选频带，并在独立 run 上验证预测收益；避免无限搜索频带造成过拟合。 |
| Enable IED detection and vigilance stratification. | **Accepted as necessary nuisance control.** Delta/beta ratio alone is not a sufficient state measure. | Combine all available indicators, retain medications and clinical state, and report state-stratified and state-adjusted sensitivity analyses. |
| 启用 IED 检测与觉醒状态分层。 | **接受为必要的混杂控制。** 仅用 delta/beta 比不足以定义觉醒状态。 | 应综合所有可用指标，保留用药与临床状态记录，并报告分层与调整后的敏感性分析。 |

### 19.3 Corrected interpretation of the child result / 幼儿结果的修正解释

The child jPCA result should not be treated as evidence for one mechanism. A slow monophasic transient, heterogeneous site responses, limited condition trajectories, PCA truncation, and genuinely weak rotation can all reduce jPCA rotation. The first defensible conclusion is therefore narrower:

> In the current child run, condition-mean trajectories did not show reliable rotational structure under the chosen representation and preprocessing.

Only after state stratification and representation ablation can one ask whether this is attributable to vigilance, slow-wave dynamics, bandwidth choice, or no rotation.

幼儿 jPCA 结果不能用来证明单一机制。单向慢波的恢复段、异质位点响应、有限的条件轨迹数、PCA 截断以及真实存在的弱旋转，都可能降低 jPCA 的旋转度。因此目前最稳妥的结论只能是：

> 在当前幼儿 run、当前预处理和当前表示下，条件平均轨迹没有呈现可靠旋转结构。

只有在完成状态分层与表示消融后，才能进一步判断它来自觉醒状态、慢波动力学、频带选择，还是本来就没有明显旋转。

Likewise, the fixed-versus-tuned tie and the small envelope ablation change are consistent with the proposed M7 design defect, but they do not prove it. The redesign should make the comparison identifiable by separating targets and using target-specific baselines.

同样，fixed 与 tuned 几乎并列、包络消融变化很小，确实与 M7 的联合线性潜变量缺陷相容，但不能单独证明该缺陷。重构后的比较必须通过分离终点与目标特异的基线使效应可识别。

### 19.4 Revised three-track observation architecture / 修订后的三轨观测架构

| Track / 轨道 | Signal target / 信号终点 | Representation and dynamics / 表示与动力学 | Main claim boundary / 主要声明边界 |
|---|---|---|---|
| A. Slow signed potential | Causal low-pass voltage below approximately 4 Hz; preserve polarity, latency, amplitude and recovery. | Site-conditioned template plus low-rank residual; smooth basis; soft temporal and spatial regularization. | Predict signed slow field potential. Do not call it a complete oscillation model. |
| A. 慢电位 | 约 4 Hz 以下的因果低通电压，保留极性、潜伏期、波幅与恢复过程。 | 位点条件模板加低秩残差；平滑基；时间与空间软正则。 | 只声明有符号慢场电位预测，不把它当作完整振荡模型。 |
| B. Band-power envelope | Causal band-limited power or log power from 4 to 140 Hz, divided by validated bands and regions. | Independent envelope manifolds; SFA-like slowness; damping; graph smoothness; optional low-rank input effects. | Predict population power modulation. Do not infer point-neuron firing or anatomical connectivity. |
| B. 频段包络 | 4–140 Hz 的因果频段功率或对数功率，按验证后的频带和脑区分组。 | 独立包络流形；SFA 类慢特征；阻尼；图平滑；可选低秩输入效应。 | 只声明群体功率调制预测，不推断单神经元放电或解剖连接。 |
| C. Optional phase-resolved branch | Narrow-band analytic signals only where inter-trial phase consistency and repeatability are demonstrated. | Complex basis with gauge fixing; circular phase statistics; complex DMD only on stable runs. | Phase differences are not automatically propagation direction or connectivity. |
| C. 可选相位分支 | 仅在跨试次相位一致性与可重复性成立时，对窄带解析信号建模。 | 固定 gauge 的复基；圆形相位统计；仅在稳定 run 上做复 DMD。 | 相位差不自动等于传播方向或连接强度。 |

The high-gamma band must remain a separate original-rate observation. It cannot be generated from, or linearly co-identified with, a waveform already low-pass filtered at 40 Hz.

high-gamma 必须始终是由原始高采样率数据构造的独立观测，不能由已经 40 Hz 低通的波形生成，也不能假定与它共享同一个线性低维生成空间。

### 19.5 Frequency-system redesign / 频段系统重构

Required sequence:

1. Remove line noise and known artifacts before spectral fitting.
2. Fit a generalized knee/power-law aperiodic model on pre-stimulus or inter-trial background data. A representative form is log Pap(f) = b − log(k + f^χ), with robust alternatives such as FOOOF-style or IRASA-style fitting.
3. Exclude strong rhythmic peaks from the aperiodic fit.
4. Estimate regional and subject-level peaks after aperiodic subtraction; use partial pooling instead of independent overfitting per electrode.
5. Compare flat, single-knee, and multi-component aperiodic models in training data.
6. Freeze candidate bands before test evaluation.
7. Do not force the result to have five bands. Preserve two, three, or region-specific counts when supported.
8. Do not use the 0–150 ms evoked transient to discover the bands.
9. Require fixed-versus-tuned improvement on the same trials, target, model family, regularization budget, and scoring rule.

执行顺序应为：

1. 先处理线噪声与明确伪迹；
2. 在刺激前或试次间背景数据上拟合广义拐点/幂律无标度模型；
3. 拟合时排除明显节律峰；可采用 FOOOF、IRASA 或等价稳健方法作为模型比较；
4. 去无标度成分后再估计区域与个体峰，并进行部分池化；
5. 在训练数据中比较直线、单拐点与多成分模型；
6. 冻结候选频带后再进入测试；
7. 不强迫得到五个频段，证据支持两个、三个或区域不同数量时就如实报告；
8. 不使用 0–150 ms 诱发瞬态发现频带；
9. fixed 与 tuned 必须在同一批试次、同一终点、同一模型族和同等正则预算下比较。

Global channel averaging before band discovery should be treated as a sensitivity analysis, not the primary biological representation. A defensible hierarchy is electrode → anatomical region → grid/strip → patient, with shrinkage when data are sparse.

频带发现前直接做全脑通道平均应降级为敏感性分析。更合理的层级是电极 → 解剖大区 → grid/strip → 患者，并在样本稀疏时使用收缩估计。

### 19.6 If the two tracks are coupled / 双轨如何耦合

The first model should keep the tracks separate. Coupling is justified only after each track has a working baseline. If coupling is introduced, use an explicit mechanism rather than concatenation:

- slow-state modulation of envelope gain;
- phase-amplitude or amplitude-amplitude coupling computed with circular statistics;
- a bilinear gate z_env,b(t) = z_env,b(t) + G_b z_slow(t) z_env,b(t);
- a low-rank state-space model with separate observation maps for voltage and log power;
- heteroscedastic noise and target-specific masks.

第一版应保持两轨独立。只有当每一轨都已有可工作的基线后，才考虑耦合。耦合必须使用显式机制，例如慢状态对频段增益的调制、基于圆形统计的相位–幅值或幅值–幅值耦合、双线性门控、具有不同观测映射的联合状态空间模型，以及目标特异的噪声与缺失掩码。

A single latent Z is acceptable only if the model explicitly learns separate nonlinear observation functions for signed voltage and nonnegative power. Linearly assuming Y_wave = D_w Z and Y_env = D_e Z is not sufficient.

同一个潜变量 Z 只有在模型为有符号电压和非负功率分别学习非线性观测映射时才可能成立；不能仅靠 Y_wave = D_w Z 与 Y_env = D_e Z 两个线性映射就假定它合理。

### 19.7 Phase-resolved modeling conditions / 相位分辨建模条件

Complex PCA/SVD is not a universal replacement for real PCA. Before promoting it, require:

- statistically repeatable inter-trial phase locking in the same band and region;
- stable phase offsets across trials or an explicit trial-level phase model;
- gauge/phase-reference convention fixed using training data only;
- causal analytic filtering for forecasting, or explicit labeling as a retrospective analysis;
- comparison against real PCA with the same rank and predictive capacity;
- surrogate tests for phase structure and cross-region phase differences.

复 PCA/SVD 不是实值 PCA 的普遍替代。升级前至少要求：同频段同区域存在可重复的跨试次锁相；相位偏置稳定或有显式试次级相位模型；相位参考只在训练数据中固定；预测任务使用因果解析滤波，或明确标为回顾性分析；在相同秩与预测容量下比较实值 PCA；并用替代数据检验相位结构与跨区相位差。

It is also necessary to distinguish evoked phase-locked activity, non-phase-locked power responses, and spontaneous oscillatory state. The word “induced” should be used only when this distinction is supported by phase-locking measurements.

还必须区分锁相诱发活动、非锁相功率响应与自发振荡状态。只有在相位一致性指标支持时，才使用“induced/non-phase-locked”这一术语；否则应称为 power or envelope response。

### 19.8 Vigilance, pathology, and stimulation confounds / 觉醒状态、病理与刺激混杂

The large child amplitude is a warning signal, not a diagnosis. The revised protocol must test, where data permit:

- pre-stimulus delta/beta or delta/alpha ratio;
- spectral slope and spectral entropy;
- sleep/wake or sedation documentation;
- antiseizure medications and medication changes;
- IEDs, afterdischarges, and post-stimulation slowing;
- electrode impedance, contact size, and stimulation geometry;
- delivered versus nominal current and pulse width;
- epileptogenic-zone labels and resection boundaries;
- time within the recording and preceding stimulation history.

幼儿的大波幅是混杂警报，而不是诊断。修订方案应在数据允许时检查刺激前 delta/beta 或 delta/alpha、谱斜率与谱熵、睡眠/清醒或镇静记录、抗癫痫药物、IED、afterdischarge、刺激后慢化、阻抗与电极几何、实际与标称电流、致痫区标签，以及刺激历史和记录时间。

State variables must be observable before prediction time. A whole-run sleep label estimated retrospectively may be used for stratification or sensitivity analysis, but not as a future-informed model input.

状态变量必须在预测时点之前可观测。整段 run 结束后才能确定的睡眠标签可以用于分层或敏感性分析，但不能作为包含未来信息的模型输入。

### 19.9 Minimum validation gates / 最低验证门槛

The redesign should advance only through the following gates:

1. **Spectral gate:** the knee-aware aperiodic model must explain background spectra better than a straight line without creating uncontrolled arbitrary bands.
2. **Slow-track gate:** the soft-constrained slow potential model must beat or match the frozen site-template baseline and improve peak/amplitude error.
3. **Envelope-track gate:** the multi-band envelope manifold must beat persistence/template and fixed-band baselines on matched trials.
4. **Dual-track gate:** any joint coupling must outperform slow-only and envelope-only models under identical information and parameter budgets.
5. **Phase gate:** complex models are retained only when phase locking is repeatable and held-out phase-sensitive prediction improves.
6. **State gate:** claimed age or developmental effects must survive state, medication, current, impedance, and pathology adjustment or clear stratification.
7. **External gate:** run-level and patient-level replication must use frozen hyperparameters and representations; leave-one-site-out from one run is not sufficient.
8. **Statistical gate:** report paired site-level effects, bootstrap or hierarchical intervals, patient-balanced aggregates, and all negative results.

重构后的推进顺序至少包括：

1. 谱模型门槛：拐点模型优于直线模型，且不会产生不受控的任意频带；
2. 慢电位门槛：软约束慢电位模型应超过或匹配冻结位点模板，并改善峰幅/潜伏期误差；
3. 包络门槛：多频段包络流形应在同一批试次上超过 persistence/template 与 fixed-band 基线；
4. 双轨门槛：联合模型必须在相同信息与参数预算下同时优于慢电位单轨与包络单轨；
5. 相位门槛：只有跨试次锁相可重复且留出数据相位预测改善时才保留复模型；
6. 状态门槛：年龄/发育效应必须在状态、用药、电流、阻抗与病理调整后仍成立；
7. 外部门槛：run 与 patient 复验必须冻结超参数和表示；
8. 统计门槛：报告位点配对效应、层级区间、患者平衡汇总以及全部负结果。

No claim that STAR bands outperform fixed bands should be made without a paired fixed-versus-tuned estimate and interval on identical trials. No claim that a model captures development should be made from two patients.

没有同一批试次上的 fixed–tuned 配对差异与区间，就不能声称 STAR 优于固定频带；没有足够患者层级数据，也不能从两例患者声称捕捉到发育效应。

### 19.10 Additional improvements beyond the critique / 批评之外的补充

The revised problem is larger than replacing PCA. It also requires:

- causal, target-specific envelope construction with documented filter delay;
- per-time × channel masks in preprocessing, loss, and scoring;
- explicit separation of physical amplitude metrics from z-scored sensitivity analyses;
- hierarchical mixed-effects or partial-pooling models for multiple patients;
- patient-specific observation maps and low-rank dynamics offsets around a shared prior;
- uncertainty estimates for waveform, peak latency, and envelope trajectories;
- frozen baseline predictions before opening test outcomes;
- source hashes, seeds, environment locks, and automated tests;
- terminology that distinguishes model targets from biological quantities.

修订问题不只在于替换 PCA，还必须包括：目标特异的因果包络与滤波延迟记录；预处理、损失和评分中的逐时间 × 通道掩码；物理波幅指标与 z-score 敏感性分析分离；多患者层级/部分池化模型；共享先验下患者特异的观测映射与低秩动力学偏移；波形、峰潜伏期与包络轨迹的不确定性；在看到测试结果前冻结基线预测；数据哈希、随机种子、环境锁定与自动测试；以及明确区分模型目标与生理量。

### 19.11 Final position / 最终立场

The expert critique is valuable and should materially change the modeling plan. Its strongest contributions are the rejection of hard waveform–envelope concatenation, the need for phase-aware methods when phase is meaningful, and the need to replace straight-line aperiodic fitting with knee-aware, region-aware spectral modeling.

The parts that should remain hypotheses are the single-cause explanations of the child results. Vigilance, pathology, stimulation amplitude, and non-rotational slow recovery must be measured and compared before any one of them is assigned causal status.

The revised program should therefore be: separate targets, explicit coupling, phase-aware but restricted dynamics, knee-aware hierarchy, state and pathology adjustment, and frozen external validation.

这位专家的意见很有价值，并应实质性改变建模计划。最强的部分是：拒绝波形–包络硬拼接；在相位确有信息时采用相位感知方法；以及用拐点与区域感知的谱模型替代直线无标度拟合。

应保留为假设的，是对幼儿结果的单因果解释。觉醒状态、病理、刺激幅度与无旋转慢恢复都必须被测量并相互比较后，才能给其中任何一项赋予因果地位。

因此修订后的研究纲领应是：终点分离、显式耦合、相位感知但受限的动力学、拐点感知的层级谱模型、状态与病理调整，以及冻结的外部验证。

---

## 20. IMRO v4 Evidence Review and Corrected Research Contract (Version 2.0 Addendum) / IMRO v4 证据审计与修订研究合同

> **Status / 状态:** This section supersedes any earlier statement that the v4 two-case analysis has established late-response manifold return, attractor geometry, Hopf bifurcation, functional-silence equivalence, or cross-patient model validity. The detailed audit is stored with the figures at `ccep_imro_2026-12-02/IMRO_V4_EVIDENCE_REVIEW_2026-12-02.md`.
>
> **状态：** 本节取代此前关于 v4 双病例分析已经证明“晚期回归流形”“吸引子几何”“Hopf 分岔”“无响应等价于仍有功能”或“跨患者模型有效”的任何表述。完整审计与图集位于 `ccep_imro_2026-12-02/IMRO_V4_EVIDENCE_REVIEW_2026-12-02.md`。

### 20.1 Executive verdict / 总体判断

IMRO v4 is a substantial, runnable, unusually transparent developmental prototype. Its strongest components are the N1/white-matter anchoring, multimodal F1 representation, explicit site-versus-state response operator, and the preservation of negative results. It is not yet a validated unified brain-dynamics model.

The decisive empirical limitation is that the operator succeeds early and fails late:

| Stage / 阶段 | Adult held-out Skill | Adult unseen-site Skill | Adult cross-run Skill | Child held-out Skill | Child unseen-site Skill | Child cross-run Skill |
|---|---:|---:|---:|---:|---:|---:|
| N1 15–100 ms | +31.69% | +11.34% | +12.48% | +4.19% | +9.09% | +11.65% |
| Mid 150–500 ms | +26.42% | +10.97% | +5.18% | +2.51% | +1.74% | +8.45% |
| Late 500–1000 ms | +0.05% | +3.03% | −1.71% | −20.56% | −1.51% | −2.03% |

Therefore, the current evidence supports short-horizon/early-response predictability, not a validated late recovery law. This conclusion must remain explicit in every abstract, title, and slide.

IMRO v4 是一套工程量完整、可运行且表达透明的开发性原型。最有价值的部分是早期 N1 与白质束长度对照、F1 多模态表征、刺激位点与刺激前状态分离的响应算子，以及对负结果的保留。但它还不是已经验证的统一脑动力学模型。

最关键的经验事实是：模型在早期和部分中期有预测信号，在晚期失败。因此，当前证据支持短时程/早期响应预测，不支持已经建立晚期恢复定律。后续标题、摘要和图注必须保持这一边界。

### 20.2 What is scientifically valuable / 真正有价值的创新

1. **N1 as an anatomical constraint.** The tract length and N1 latency calculation gives the model a measurable, falsifiable early endpoint. This is substantially stronger than beginning with an unrestricted latent model.
2. **Multimodal response representation.** Combining early signed voltage, high-frequency activity, and ITPC is a useful way to avoid reducing a response to one peak amplitude.
3. **Explicit response-operator factorization.** Separating a site term from a pre-stimulus state term is interpretable and compatible with clinical prediction.
4. **Clinical-confound awareness.** The team correctly recognizes that current, functional anatomy, vigilance, IEDs, and electrode coverage can masquerade as network effects.
5. **Negative-result transparency.** Direct SSM instability and late-stage prediction failure are present in the outputs rather than hidden.
6. **Reproducible engineering.** The source compiles, the v3 rigor tests pass, outputs are versioned, and the figures expose the calculations.

1. **把 N1 作为解剖约束。** 白质束长度与 N1 潜伏期提供了可测量、可证伪的早期终点，比一开始就做无限定的潜变量模型更可靠。
2. **多模态响应表征。** 同步使用早期有符号电位、高频活动与 ITPC，是避免把响应简化为单一峰幅的合理方向。
3. **显式的响应算子分解。** 将刺激位点项与刺激前状态项拆开，具有较好的可解释性和临床预测兼容性。
4. **对混杂因素的警觉。** 团队正确意识到电流、功能区、觉醒状态、IED 与电极覆盖都可能伪装成网络效应。
5. **保留负结果。** 直接 SSM 不稳定和晚期预测失败被保留，而不是被隐藏。
6. **工程可复现性。** 源码可编译，v3 严谨性测试通过，输出有版本记录，相关图也展示了计算过程。

### 20.3 What the two-patient difference does and does not show / 两例差异能证明什么

The current implementation fits two separate patient models. There is no shared cross-patient dynamics parameter, no patient random effect, and no leave-one-patient-out test. Different parameters and phase portraits between patients are therefore expected even if the model has no biological validity.

The difference can show:

- the pipeline can process and describe two trajectories;
- early prediction is positive in both cases;
- the feature sets are sensitive to patient-specific state.

It cannot show:

- that one unified model generalizes across patients;
- that age or development explains the difference;
- that the child has a shallow basin or saddle crossing;
- that the adult has a physical stable attractor;
- that IMRO recovers a common neural law.

Portrait differences are also confounded by sex, channel count, electrode coverage, run count, current, medication, pathology, IED rate, and pre-stimulus state. The two cases are not an intervention or matched cohort.

当前实现分别拟合两个患者模型。系统没有共享的跨患者动力学参数、患者随机效应或 leave-one-patient-out 检验。因此，即便模型没有生物学有效性，两个患者得到不同参数和不同相图也是预期结果。

两例差异可以说明管线能够处理两个病例、两者的早期预测均为正、特征能够反映患者特异状态；不能说明统一模型可跨患者泛化，也不能把差异归因于年龄、发育、浅势阱或跨鞍脊机制。

### 20.4 Implementation findings that change the interpretation / 会改变结论的实现事实

#### A. The pointwise validity mask is not used in IMRO v4

The v3 cache contains a `(trial × channel × time)` artifact/IED validity mask, but the v4 N1, F1, manifold, response operator, vector-field, and DMD functions do not consume it. Thus passing the v3 mask test does not make the v4 results mask-immune.

#### B. The purported slow track is not below 6 Hz

The variable is named as a slow-6-Hz filter, while the actual cutoff is 35 Hz. The representation therefore includes N1, beta, and low-gamma activity. It cannot be described as an intrinsic slow potential alone.

#### C. The two envelope bands are averaged

The `low_osc` 5–25 Hz and `high_act` 30–110 Hz envelopes are averaged into one feature. The v4 analysis therefore does not preserve the independent multi-band envelope track described in v3.

#### D. “Atlas-pooled” is currently a within-patient ROI mean

Each patient receives a separately fitted ROI model with no shared prior, hierarchical shrinking, or cross-patient holdout. The current object is better called two independently fitted ROI-pooled case models.

#### E. The late on/off result does not show selective return to M0

Absolute off-manifold energy falls by about 82.8% in the adult and 88.3% in the child. On-manifold energy falls by 88.8% and 88.1%, respectively. The off-manifold fraction actually rises from 31.4% to 40.9% in the adult and from 42.1% to 45.4% in the child. The data therefore show global decay of the evoked response, not a selective late return to M0.

#### F. The 6 mA versus 8 mA result is not a same-run paired experiment

After quality filtering, only two common electrode pairs contribute: `FB53-FB54` and `FB54-FB55`. The 6 mA trials come from `run-041456`; the 8 mA trials come from `run-041421`. This is a cross-run, same-name site contrast, not a within-run alternating-current experiment. It cannot cleanly remove state, medication, impedance, or time effects.

#### G. The phase-space analysis uses future samples

Both the empirical vector field and four-epoch DMD apply Savitzky–Golay smoothing over the full trajectory. This is retrospective and non-causal. It is acceptable only if labeled as such and kept outside the causal prediction contract.

#### H. “Autonomous recovery” is not identified

The vector field is fit over 160–1000 ms, a period that still contains stimulus-evoked network activity. The cubic terms are manually constrained to be negative, fixed points have no uncertainty, and rank/window/smoothing sensitivity is absent. The reported stable node in the adult and unstable focus in the child do not establish different basin geometry.

#### I. Quasi-potential is descriptive, not a physical energy landscape

The empirical field can be non-conservative. A least-squares scalar projection plus an added quadratic regularization is not a unique physical potential. Its shape cannot prove that one patient has a deeper or shallower attractor.

#### J. Hopf and saddle bifurcation claims are simulations

Figure 9 uses hand-selected Stuart–Landau and FitzHugh–Nagumo parameters. No bifurcation parameter was experimentally varied and no real afterdischarge event was fitted. A complex pair changing with epoch is a local descriptive stability signal, not a demonstrated bifurcation.

#### K. F1 directionality is not anatomical connectivity

ROI-level A→B versus B→A comparisons use different stimulation sites, distances, currents, and electrode coverage. Six polarity-reversal pairs are useful descriptive examples, but have no confidence intervals, permutation tests, or distance/current matching. Background HFA cannot by itself prove that a “silent” CCEP site is functionally active.

#### L. The IED detector is not clinically validated

The automated detector has not been compared with human markings. The reported child rate of roughly 238–245 events/min is extreme and may include muscle, movement, electrode, or HFA/noise events. Delta/Beta is a state index, not a diagnosis of drowsiness.

#### M. N1 reanalysis differs from the source paper

The source paper averages about ten pulses, finds the earliest threshold crossing in 9–100 ms using 3.4 SD, and excludes channels within 13 mm. The current cache retains eight pulses per site; v4 searches 10–100 ms for the most negative peak and chooses the highest-z record across runs. The direction of the result agrees, but this is not an exact same-protocol replication.

### 20.5 Agreement with the original `ds004080` paper / 与原始数据论文的关系

The source study is van Blooijs et al., *Developmental trajectory of transmission speed in the human brain*, Nature Neuroscience 26, 537–541 (2023), DOI [10.1038/s41593-023-01272-0](https://doi.org/10.1038/s41593-023-01272-0). It analyzed 74 patients aged 4–51, established an age-related reduction of early N1 latency, and reported long-range association-fiber speeds around 1.5–3 m/s in childhood and 3–6 m/s in adulthood, with shorter U-fiber speeds. It did not establish a late attractor model or bifurcation law.

The current two cases agree in direction:

- adult AF median speed `4.43 m/s` versus child `2.04 m/s`;
- adult AF median N1 latency `26.4 ms` versus child `53.2 ms`;
- speed and FWHM show negative Spearman correlations (`−0.44` adult, `−0.33` child), although the channel records are strongly repeated and cannot be treated as independent observations;
- child speed–jitter correlation is weak and in the opposite direction (`+0.14`), so the stronger “speed determines stability” claim is not reproduced uniformly.

The original paper therefore supports the early physiological direction, not the v4 claims about late manifold return, Hopf bifurcation, F1-directed connectivity, or cross-patient model validity.

The insula paper is Quabs et al., *Functional architecture of the human insula*, Nature (2026), DOI [10.1038/s41586-026-11175-2](https://doi.org/10.1038/s41586-026-11175-2). It used 87 participants, an insula cytoarchitectonic atlas, electrical stimulation, task EEG, and directed/asymmetric connectivity analyses. The local selected ROI pools contain no insula labels. Figure 3 is therefore an insula-inspired exploratory adaptation, not a replication of that study.

### 20.6 Corrected IMRO 2.0 architecture / 修订后的 IMRO 2.0 架构

The next model should not be a single concatenated state. It should use three physically distinct tracks.

| Track | Target | Permitted methods | Claim boundary |
|---|---|---|---|
| A. Slow signed field | Strictly `<4 Hz` causal voltage | site-conditioned smooth template + low-rank residual | signed slow potential only |
| B. Band power | independent causal 4–25, 30–48, 65–140 Hz log envelopes | PCA/dPCA/SFA/graph temporal penalties | population power modulation only |
| C. Optional phase branch | narrowband analytic signals only after reproducible ITPC | complex SVD/analytic DMD with gauge fixing | no anatomical direction without reciprocal and distance controls |

The `(trial × channel × time)` mask must be applied to N1 detection, HFA, ITPC, M0, all losses, all metrics, vector fields, and DMD. Any post-stimulus smoothing must be labeled non-causal.

The first predictive comparison must use identical information and complexity budgets across:

1. condition/site template;
2. true persistence;
3. causal FIR and ARX;
4. v3 M2b site-DCT ridge;
5. slow-only and envelope-only residual manifolds;
6. response-operator ridge;
7. direct SSM;
8. nonlinear candidate.

For multiple patients, the model needs shared encoding, a shared low-dimensional basis, patient-specific observation maps, low-rank patient dynamics offsets, hierarchical partial pooling, and leave-one-patient-out evaluation.

### 20.7 Figure gallery with calibrated interpretations / `outputs1` 图集与正确解读

All figures are retained because they document the exploratory analysis. They are not all evidence for the same level of claim.

#### Figure 1 — Architecture blueprint

![IMRO architecture blueprint](ccep_imro_2026-12-02/fig01_imro_architecture_blueprint.png)

This is a research design diagram, not a result. Solid boxes should indicate implemented analyses and dashed boxes should indicate hypotheses.

#### Figure 2 — Tract length, N1 velocity, FWHM, and delay alignment

![Tract, N1 velocity, and delay alignment](ccep_imro_2026-12-02/fig02_tract_n1_velocity_and_fwhm.png)

The most defensible data figure. It qualitatively agrees with the source paper’s early N1 physiology. Inferential p-values must be replaced by site/patient-cluster resampling because the plotted “edges” are repeated site–channel records.

#### Figure 3 — F1, ITPC, polarity reversal, and background HFA

![F1 multimodal response and asymmetry](ccep_imro_2026-12-02/fig03_insula_f1_itpc_and_bidirectionality.png)

Useful for hypothesis generation. It is not an insula-paper replication, not a validated directed-connectivity matrix, and not proof that background HFA defines function. The six polarity-reversal pairs should receive matching and a proper paired uncertainty analysis.

#### Figure 4 — On/off manifold and current comparison

![On/off manifold and current comparison](ccep_imro_2026-12-02/fig04_intrinsic_manifold_on_off_decomposition.png)

The absolute energy collapse is real. Selective return to M0 is not. The current panel must be relabeled as two cross-run matched site names, not five same-run pairs.

#### Figure 5 — Response operator and nested validation

![Response operator and validation](ccep_imro_2026-12-02/fig05_response_operator_and_reachable_subspace.png)

Early and mid-stage predictions are promising. Late-stage held-out and cross-run performance are near zero or negative. The panel title should explicitly state this mixed result.

#### Figure 6 — 2D SFA vector field and nullclines

![2D phase portrait and vector field](ccep_imro_2026-12-02/fig06_2d_phase_portrait_and_vector_field.png)

This is a retrospective descriptive vector field. Its smoothing uses future samples, its cubic stability terms are imposed, and its fixed points lack uncertainty. It cannot establish that either patient has a stable physical attractor.

#### Figure 7 — 3D trajectory visualization

![3D descriptive trajectories](ccep_imro_2026-12-02/fig07_3d_neural_trajectories_pre_kick_post.png)

This is an effective visual communication of trajectory shape. `||y_perp||` is a nonnegative deviation, not a signed phase-space coordinate. Keep it as a descriptive plot.

#### Figure 8 — Apparent landscape and local DMD epochs

![Apparent landscape and DMD epochs](ccep_imro_2026-12-02/fig08_3d_quasipotential_landscape_and_epochs.png)

The surface is a regularized gradient projection, not a unique energy landscape. DMD results are local descriptive linearizations without uncertainty. “Deep” versus “shallow” basin is not established.

#### Figure 9 — Hopf and saddle simulations

![Hopf and saddle hypothesis simulations](ccep_imro_2026-12-02/fig09_hopf_and_saddle_bifurcation_simulation.png)

This is a hand-parameterized normal-form simulation. It is useful hypothesis generation, but not a fitted patient mechanism. No actual afterdischarge outcome or experimentally varied bifurcation parameter was tested.

### 20.8 Decision gates for the next study / 下一研究阶段门槛

The next iteration should not advance merely because a figure looks mechanistic. It must pass these gates:

1. **Mask gate:** corruption of any masked sample cannot change N1, F1, M0, response-operator, vector-field, or DMD outputs.
2. **Track gate:** the `<4 Hz` signed track, each envelope band, and the optional phase branch are independently validated.
3. **Early-physiology gate:** N1 latency, speed, and FWHM reproduce the source article’s definitions exactly before extension.
4. **Prediction gate:** the response operator beats site/template and v3 baselines at every stage on matched trials, with cluster-bootstrap intervals.
5. **Late-response gate:** late-stage cross-run Skill must be positive before using recovery or attractor language.
6. **State gate:** current, vigilance, IED, medication, impedance, and pathology are matched or modeled explicitly.
7. **Geometry gate:** vector fields report curl, uncertainty, rank/window sensitivity, and out-of-run fixed-point stability.
8. **Bifurcation gate:** a parameter is experimentally varied and afterdischarge is observed or predicted; otherwise the panel remains labeled simulation.
9. **Population gate:** cross-patient claims use hierarchical or leave-one-patient-out analysis on the 74-patient cohort.

### 20.9 Final classification / 最终分类

Retain as positive pilot evidence:

- N1/white-matter physiology in the direction of the source paper;
- multimodal response description;
- early/mid-stage response-operator predictability;
- negative findings on direct SSM and late-stage prediction;
- reproducible engineering and transparent output.

Retain only as exploratory hypotheses:

- functional silence;
- directional F1 asymmetry;
- two-case basin difference;
- current dose effect;
- developmental dynamics;
- Hopf/saddle mechanism.

Do not claim yet:

- a unified cross-patient model;
- selective return to an intrinsic manifold;
- physical attractor identification;
- bifurcation evidence;
- normative or population-level developmental inference.

The appropriate scientific status of IMRO v4 is therefore:

> A transparent, reproducible, two-case exploratory framework with useful early-response physiology and prediction, whose late-response dynamics and mechanistic bifurcation story remain unresolved.

> IMRO v4 目前应定位为：具有可靠早期生理锚点和短时预测价值的透明双病例探索框架；其晚期动力学与分岔机制仍未解决。

---

## 21. IMRO v5 Unified Three-Track & Curved Spectral Submanifold Verification (Version 3.0 Addendum, 2026-12-03) / IMRO v5 全掩码三轨与弯曲谱子流形验证补充报告

> **Status / 状态:** This addendum records the verified **IMRO v5** implementation on the exact same `ds004080` two-case dataset (`sub-ccepAgeUMCU02` 35Y Adult, 3 runs; `sub-ccepAgeUMCU04` 4Y Child, 2 runs; `1,956` SPES pulses), addressing the audit findings of `§20.4` and evaluating all nine decision gates of `§20.8`. For the standalone complete report with full tables and all 10 embedded figures, see [`ccep_imro_v5_2026-12-03/IMRO_V5_TWO_CASE_EXPERIMENTAL_REPORT_2026-12-03.md`](ccep_imro_v5_2026-12-03/IMRO_V5_TWO_CASE_EXPERIMENTAL_REPORT_2026-12-03.md).
>
> **状态：** 本节记录在同一批 `ds004080` 双病例 5 个 Run（`1,956` 次 SPES 脉冲）上针对 `§20.4` 全部审计缺陷与 `§20.8` 九大验证门槛完成的 **IMRO v5** 实证结果。完整独立版双病例十图十二表报告见 [`ccep_imro_v5_2026-12-03/IMRO_V5_TWO_CASE_EXPERIMENTAL_REPORT_2026-12-03.md`](ccep_imro_v5_2026-12-03/IMRO_V5_TWO_CASE_EXPERIMENTAL_REPORT_2026-12-03.md)。

### 21.1 Engineering closure & conceptual clarification / 工程闭环与“谱子流形 SSM”正本清源

1. **Full-chain mask immunity & strict three-track separation (`10/10` unit tests passing):**
   - Pointwise `(trial × channel × time)` validity masks (`trials_valid_tct`) are enforced across N1, F1, covariance, SVD/SFA, curved SSM, response operators, and causal phase-space estimators (`+1e8` masked-sample poisoning drift `= 0.0`).
   - V4's `35 Hz` slow-filter bug and 2-band envelope averaging are replaced by three strictly isolated causal tracks: **Track A (`< 4.0 Hz` slow signed field, `> 40 dB` rejection at `20 Hz`)**, **Track B (`4–30 Hz` unitary $U(1)$ co-rotating demodulated complex oscillations)**, and **Track C (`5` independent causal log-envelopes: 4 `STAR-Knee` bands + `65–140 Hz` HFA)**.
2. **Nonlinear Spectral Submanifold (`M9a/M9b`) vs Linear State-Space Model (`M8`):**
   - IMRO v5 explicitly distinguishes linear latent state-space recursion (`M8`: $z_{t+1}=Az_t+Bu_t,\;\widehat{x}_t=Cz_t$) from Haller–Ponsioen / Cenedese **Nonlinear Spectral Submanifolds** (`M9a/M9b`, $\mathcal{W}(E)$) parameterized as an exact orthogonal graph over the slow SFA tangent space ($V^\top W_2 = 0,\; V^\top W_3 = 0$).

### 21.2 Key quantitative upgrades on the same two-case dataset / 同一批双病例核心定量进展

| Verification Axis / 验证维度 | IMRO v4 Audit Baseline (`§20`) | IMRO v5 Verified Result (`ccep_imro_v5_2026-12-03/`) | Source Table |
| :--- | :--- | :--- | :--- |
| **N1 Gold Agreement & Dual Criteria** | `10–100 ms` deepest trough only; non-clustered p-values | Official `ccepData_V2.mat` median abs error **`0.277 ms`** (`94.6% / 89.5%` ≤ 2 ms; `r = 0.773 / 0.929`); Earliest vs Deepest `98.7% / 94.3%`; `500×` site-cluster bootstrap CI for speed–FWHM strictly negative (`[-0.508, -0.350]` / `[-0.392, -0.258]`); delay alignment lifts Top-2 EV `+6.4 / +5.5` pct pts | [`v5_table01`](ccep_imro_v5_2026-12-03/v5_table01_strict_n1_dual_criteria_edges.csv) |
| **`STAR-Knee` & Co-Rotating Track B** | `STAR-Knee` unused in v4; no co-rotating demodulation | Lorentzian knee `ΔBIC = +109.6` (Adult `18.0 Hz`) / `+85.5` (Child `2.8 Hz`); $U(1)$ demodulation lowers stiffness $\kappa$ to `1.80x / 1.56x`, lifts 40-ms derivative $R^2$ (`14.0% → 38.7%` / `43.6% → 50.0%`), and rescues Child 6-way prediction from **`-43.40%`** real broadband collapse to **`+8.57%` (`p = 0.006`)** | [`v5_table05`](ccep_imro_v5_2026-12-03/v5_table05_six_way_representation_ablation.csv) |
| **Curved SSM ($\mathcal{W}(E)$) Geometry** | Flat `M0` off-manifold fraction rose post-stim (`§20.4 E`) | Cubic curved SSM significantly lowers held-out off-manifold residuals in **all 6 post-stim stages** (`p <= 0.012`), led by Adult Mid **`-7.97` pct pts (`59.24% → 51.27%`, `p = 0.001`)** and Late **`-5.45` pct pts (`p = 0.001`)**, with no pre-stim overfitting in Adult (`-0.56` pct pts, `p = 0.126`) | [`v5_table06`](ccep_imro_v5_2026-12-03/v5_table06_flat_m0_vs_curved_ssm_residuals.csv) |
| **`M0–M10` Dual-Track Model Ladder** | Direct linear `M8` unstable; no curved SSM or CTRNN | Track C (5-band envelope): Adult **`M9a +57.98%` / `M9b +57.04%` (`r = 0.323`, `+49.99%` vs `M2b` `p = 0.0005`)** > `M7_v3 (+54.26%)` > `M8 (+52.56%)` > `M10 CTRNN (+37.42%)`; Child **`M9b +18.07%` (`r = 0.131`, `p = 0.0115` vs `M2b`)**. Track A (`<4 Hz`): `M9b` cures `M8 (-47.46%)` collapse (`+8.71%` Adult; **`+14.09%`** Child, `p = 0.0085` vs `M2b`) | [`v5_table02`](ccep_imro_v5_2026-12-03/v5_table02_slow_track_m0_to_m10_ladder.csv), [`v5_table03`](ccep_imro_v5_2026-12-03/v5_table03_envelope_track_m0_to_m10_ladder.csv) |
| **Horizon-Adaptive Response Operator** | Child Late collapsed to `-20.56% ~ -22.73%` | Empirical-Bayes horizon shrinkage eliminates Child Late collapse (`-22.73% → -2.21%`, 95% CI `[-5.26%, +0.71%]`), lifts Child N1/Mid to **`+11.09% / +11.10%`** (cross-run `+10.44% / +5.25%`), and lifts Adult Mid / `500–750 ms` to **`+4.89% / +7.16%`** (cross-run Mid **`+11.54%`**) | [`v5_table07`](ccep_imro_v5_2026-12-03/v5_table07_horizon_shrinkage_operator_and_reachable.csv), [`v5_table08`](ccep_imro_v5_2026-12-03/v5_table08_continuous_predictability_horizon_curve.csv) |
| **Zero-Leakage Cross-Track Gating** | Untested | Honest null: strict open-loop pre-stim predicted gating shrinks to `ΔSkill ≈ 0.00%` (phase-rotation surrogate `p = 0.996 / 1.000`) | [`v5_table04`](ccep_imro_v5_2026-12-03/v5_table04_three_track_interpretable_gating.csv) |
| **Distance-Matched F1 Asymmetry** | Unmatched ROI averages (`§20.4 K`) | `|Δd| <= 5 mm`, same-current `1000×` permutation confirms cross-lobe asymmetry (e.g., Adult `G_front_middle ↔ Supramar +0.256`, `p = 0.001`) alongside symmetric sensorimotor control (`+0.041`, `p = 0.118`) | [`v5_table12`](ccep_imro_v5_2026-12-03/v5_table12_distance_matched_f1_reciprocity.csv) |
| **Causal Curl, Rank & 1,956-Pulse AD** | Non-causal SG smoothing, scalar quasi-potential, hand-tuned Hopf (`§20.4 G–J`) | Causal curl-to-divergence ratio **`1.22` (Adult) / `0.51` (Child)** retires scalar potential metaphor; `d = 5` subspace angle (`12.86° / 9.92°`) sits at split-half noise floor (`14.69° / 10.16°`); **5-run 1,956-pulse AD scan** finds **`99.90%` (`1,954/1,956`)** pure damped relaxation (`0/968` Adult; `2/988` Child) | [`v5_table09`](ccep_imro_v5_2026-12-03/v5_table09_manifold_rank_and_splithalf_stability.csv), [`v5_table10`](ccep_imro_v5_2026-12-03/v5_table10_five_runs_afterdischarge_scan.csv) |

### 21.3 Selected IMRO v5 visual evidence highlights / V5 核心实证图精选

![IMRO-V5 Curved Spectral Submanifold Curvature and On/Off Dynamics](ccep_imro_v5_2026-12-03/v5_fig05_spectral_submanifold_curvature_and_on_off_dynamics.png)

![IMRO-V5 Dual-Track M0-M10 Model Ladder: Curved SSM vs Linear State-Space M8 and CTRNN](ccep_imro_v5_2026-12-03/v5_fig06_model_ladder_m0_to_m10_ssm_vs_statespace_ctrnn.png)

![IMRO-V5 Reachable Subspace, Horizon-Adaptive Shrinkage Operator, and Nested GP Transfer](ccep_imro_v5_2026-12-03/v5_fig08_reachable_subspace_horizon_and_nested_gp_transfer.png)

![IMRO-V5 Causal Phase-Space Curl Ratio, Rank Stability, and 1,956-Pulse Afterdischarge Scan](ccep_imro_v5_2026-12-03/v5_fig10_causal_phase_space_curl_rank_stability_and_ad_scan.png)

### 21.4 Updated scientific status (IMRO v5) / 修订后的科学定位

> **IMRO v5** upgrades the framework from an audited exploratory prototype into a **mask-immune, three-track causal and curved Spectral Submanifold (`M9a/M9b`) two-case experimental benchmark** (`10/10` unit tests, `1,956` clinical pulses). It quantitatively establishes early white-matter/N1 anchoring, `U(1)` co-rotating oscillatory stabilization, nonlinear spectral submanifold curvature in mid/late recovery, calibrated `15–500 ms` (Adult to `~750 ms`) predictability horizons, distance-matched F1 asymmetry, and `99.90%` damped relaxation across all 5 runs, while transparently retaining its honest null findings (zero open-loop gating gain, late Child floor, jPCA non-rotation) and its `N = 2` boundary ahead of 74-patient hierarchical LOPO validation.
>
> **IMRO v5** 将该框架正式升级为经过全链路掩码单测（`10/10`）与 `1,956` 次脉冲全量审计的**双病例三轨因果与非线性弯曲谱子流形（`M9a/M9b`）实证基准**，同时严格守住全部诚实负结果与 `N = 2` 不可跨患者/不可群体发育外推的科学红线；下一阶段将冻结本架构扩展至 74 例 `ds004080` 层级 LOPO 队列。
