# Learning plan — learn by building

Theory alongside each milestone, not as a separate block first.

## 0. Setup (this commit)
- Git, venv, requirements install.
- Check: `python -c "import mne, moabb, sklearn"` runs clean.

## 1. EEG fundamentals
- What EEG measures, sampling, channels, artefacts (eye blinks, muscle, line noise).
- Motor imagery: mu (8–12 Hz) and beta (13–30 Hz) event-related desynchronisation.
- Check: explain in 5 lines why CSP works for motor imagery.

## 2. Load + look at the data
- MOABB dataset `BNCI2014001`, MNE raw objects, epochs, events.
- Plot raw traces, PSD, topomaps for one subject.
- Check: one figure showing left vs right hand difference.

## 3. M1 — CSP + LDA
- Bandpass 8–30 Hz, epochs, CSP spatial filters, log-variance features, LDA.
- Within-subject 5-fold CV first.
- Check: per-subject accuracy table, mean ~70% target.

## 4. Evaluation, honestly
- Within-subject vs cross-subject (leave-one-subject-out).
- Confusion matrix, per-class scores — not just one mean number.
- Check: write down what the baseline *can't* do.

## 5. M2 — Beat the baseline
- Pick one: EEGNet (deep learning) or Riemannian geometry (pyRiemann).
- Same splits, same metric as M1, so the comparison means something.
- Check: M2 vs M1 table, with a note on why it won or didn't.

## 6. Write-up
- Methods, results, limitations. Short, in `docs/writeup.md`.
- Check: someone else can rerun M1 from the README alone.

## Pace
- After 6 Dec 2026. Small commits, one step at a time.
- No hardware needed at any stage — public datasets only.
