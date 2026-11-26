# EEG Motor-Imagery BCI

Dataset-based BCI/BMI project — no hardware. Decode imagined movement from EEG, on public data.

**Status:** setup only, in progress. No results yet. Coding starts after JLPT N5 (6 Dec 2026).

## Goal

Take raw EEG and build a rigorous motor-imagery classifier, end to end:
load → preprocess → features → classify → evaluate honestly.

This is a learning project, built in public, to develop real BCI/EEG familiarity.

## Dataset

**BCI Competition IV-2a** (via MOABB), the standard motor-imagery benchmark:

- 9 subjects, 4 classes: left hand / right hand / feet / tongue
- 22 EEG channels + 3 EOG, 250 Hz
- 2 sessions per subject (288 trials each)

Data is **not** committed here. It downloads on first run via MOABB into `data/` (git-ignored). See `data/README.md`.

## Milestones

- **M1 — Baseline:** CSP + LDA, within-subject cross-validation. Target: reproduce ~70% accuracy.
- **M2 — Beat it:** EEGNet or Riemannian geometry (pyRiemann), same evaluation protocol so the comparison is fair.
- **M3 — Write-up:** methods, results per subject, what didn't work, in `docs/`.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Python 3.11+.

## Layout

```
src/          pipeline code (loading, preprocessing, CSP/LDA, evaluation)
notebooks/    exploration, one question per notebook
data/         downloaded data only, git-ignored
docs/         learning plan + write-up
```

## Learning

See `docs/learning-plan.md` — theory alongside the build, not before it.
Each milestone has the theory it needs, and a check for when it's understood.
