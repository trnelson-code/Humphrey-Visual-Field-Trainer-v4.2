# HVF Trainer Pro v4.2 validation

Change:
- Only 15 Flash Check uses direct response accuracy.
- 24-2, 30-2, and 10-2 always use HVF-style FP/FN/fixation catch-trial statistics.
- Numeric point-count selections reduce the number of stimulus locations but keep clinical-style reliability calculations.

Expected:
- 24-2 + 10 points should not run 117 trials.
- It will run 10 stimulus locations plus a small number of FP/FN/fixation catch trials.
- Report should show HVF-style False positives, False negatives, and Fixation losses.
