# Project ONEIRIS Research Archive (`AGENTS.md`)

## Project

`project-oneiris` is Project ONEIRIS's primary signal-physics research archive (`reanalysis/`, `volume-iii/`, `volume-iv/`, `volume-v/` through Lab #53 / Report 61, `literature-web-audit/`, `preprint/`, `sdk/`, `verification/`).

## Canon Truth ("Newest Fact Wins")

- **Regulatory Status:** Strictly scientific research and general-wellness signal processing — **NOT** FDA-cleared or clinical diagnostic software.
- **v1.1 Clinical PSG Re-Audit (`oudiette`, `246` 60s segments, `63` subjects, `7,380` 2s frames):**
  - Explicit `4–8 Hz` `thetaFrac` lifted subject-level Wake vs. N1/N2 ROC AUC from `0.6857` to `0.8514` (`p < 1e-6`).
  - `dfa = 0.8457` (`p < 1e-6`), `deltaFrac = 0.8337`, `alphaFrac = 0.8330`, `slopeBB = 0.7384`.
  - Standalone `wkViolation` (`Δ_WK`): `AUC = 0.5740` (`p = 0.281`, non-significant standalone classifier; acts as companion nonlinearity/stability guard).
  - `v2` gate + `0.5–45 Hz` front-end + auto-EOG reduced raw Wake cues by `65.4%` (`52 → 18`) with `0.41%` artifact frames auto-skipped.
- **v1.0 S3 Benchmark Baseline (`literature-web-audit/02_CLEAN_REAUDIT_RESULTS.md` — historical baseline; `ds004504` awaits v1.1 S3 re-run):**
  - Overnight anti-startle (`OpenNeuro ds005555` BOAS, `126` nights / `985.3` hrs): `2.57×` lower Wake hazard (`10.07% → 3.92%`), `78/126` zero-Wake nights, `123/126` zero-N3 nights.
  - 60s resting cortical screen (`ds004504`, `N = 88`, `6.0×MAD` rejection, strictly in-fold Youden): 4-ch AD vs. CN `AUC = 0.8745`, 2-ch `0.8218`; `PSEN1-E280A` (`ds007427`, `N = 43`) 5-fold CV `AUC = 0.7292`; non-demented PD (`ds002778`, `N = 31`) cleanly null (`AUC = 0.51–0.62`).
  - 5-min HRV heart-age clock (`PhysioNet nsr2db`, `N = 54` ambulatory): 5-fold CV `r = 0.5975`, `MAE = 7.06` yrs. **Mandatory caveat:** posture-sensitive — inverts sign during supine rest (`N = 120`, `r = +0.3126`).
- **Retracted / Never Cite as Current:**
  - Never cite the retracted pre-audit RBD `−0.412` cliff (clean re-audit is `−0.1105`).
  - Never present `wkViolation` as a standalone sleep-stage classifier or conflate `v1.0 S3` metrics with `v1.1`.

## Scientific Invariants & Never

- Enforce `.agents/skills/oneiris-scientific-rigor/SKILL.md` on every experiment and reanalysis script (`4–8 Hz` explicit theta, `6.0×MAD`, in-fold Youden, subject-level collapse, `19`-IAAFT surrogates, HRV posture metadata check).
- Never invent `N`, p-values, dataset citations, or test passes; always preserve raw reproducible JSON outputs under `reanalysis/data/` or `verification/`.
