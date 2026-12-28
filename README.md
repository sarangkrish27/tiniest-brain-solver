# Tiniest Brain Solver

A simple static website + notebook generator for GA8 Q10 "The tiniest brain".

## How it works

1. Student enters their 10 assigned characters on the website.
2. The browser generates a `.ipynb` notebook with `CHARS = "..."` already filled in.
   Nothing is uploaded; there is no backend.
3. Student runs the notebook in Google Colab (free GPU) or locally.
4. The notebook downloads EMNIST Balanced + ByClass handwriting data, trains a
   ≤400-byte model (the 1.5-mark tier), tests it on unseen nudged characters,
   retries with new seeds if needed, and saves/downloads `model.json` with a
   final accuracy/size report.

## Honest limits

- Targets the reliable ≤400-byte / 1.5-mark tier, not the 260-byte tier.
- Some character sets are harder than others; the notebook reports measured
  accuracy and warns below 95%. Students should use an exam check before
  saving and reserve their last check for Save.
