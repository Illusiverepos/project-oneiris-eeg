---
name: oneiris-scientific-rigor
description: >-
  Use this skill when designing, writing, or auditing ONEIRIS EEG or HRV
  signal-processing experiments, reanalysis scripts, ablation runs, or lab
  reports.
---

# ONEIRIS Scientific & DSP Rigor

Enforce non-negotiable signal-processing and statistical invariants across every ONEIRIS benchmark and reanalysis script so findings never require retraction.

## Mandatory Invariants

1. **Explicit `4–8 Hz` Theta Integration**
   - Compute `thetaFrac` by integrating power strictly across `4–8 Hz`.
   - Never use residual `1 - delta - alpha - beta`, which leaks 25–45 Hz muscle/EMG activity into theta.

2. **MAD Artifact Rejection**
   - Apply `6.0×MAD` frame/segment artifact rejection (and on-device `detectFrameArtifacts` for EOG/electrode pops when testing closed-loop gating).
   - Always log and report exact rejected frame/segment counts and percentages.

3. **Zero Test-Set Leakage**
   - Fit Youden cutoffs, scalers, and classifier weights **strictly inside training folds** (`in-fold Youden` and out-of-fold CV predictions). Never compute thresholds across the pooled dataset.

4. **Subject-Level Collapse**
   - Collapse epochs/segments to **one summary per unique subject** before computing Mann–Whitney ROC AUC and p-values so repeated measures never inflate `N` or significance.

5. **Surrogate Nulls for Nonlinear Phase Claims**
   - Any claim of nonlinear temporal/phase coupling beyond linear autocorrelation/spectrum must beat **`19`-surrogate IAAFT phase randomization** per subject/segment.

6. **HRV Posture Guard**
   - Always inspect and record subject posture metadata when running `score_heart_wk` (`Δ_WK_HRV`), and attach a `WARN` caveat for supine/resting recordings (known sign inversion, `N = 120`, `r = +0.3126`).

## Verification

- Save structured JSON outputs under `reanalysis/data/` or `verification/`.
- Re-run the exact analysis script end-to-end after the final edit and record directly observed sample counts, AUCs, p-values, and random-seed metadata.
