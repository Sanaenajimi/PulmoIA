# PulmoIA · Educational multimodal classification report

[Read the project report (PDF)](Pulmo_IA.pdf)

This repository contains the report only. It documents an educational experiment on 184 cases comparing tabular classification (random forest, XGBoost and logistic regression), a small image-only CNN and a multimodal image + tabular CNN. The source code and model artifacts are **not included here**, so the report is not independently executable from this repository. The PDF references a separate public [historical implementation](https://github.com/NAJIMISanae/cancer-detection-tp), which is accessible at review time. It is not part of this repository, and the historical deployment was not verified. The implementation is subject to the methodological limitations below.

## What the experiment demonstrates

The image-only CNN reported approximately 54% accuracy and AUC 0.38, while the fused CNN reported 100% accuracy and AUC 1.0 on the same small evaluation set. These are **not valid clinical performance estimates**. The report's discussion (pp. 28–32) identifies near-deterministic symptoms and oxygen saturation that reveal the target. Their probabilities make the multimodal branch a shortcut; the score is not evidence that the image branch learned a robust radiological signal.

The report also uses a small held-out set and the historical code uses that same set for early stopping and final evaluation. A fresh patient-level split is needed before comparing models: independent validation and test sets, out-of-fold first-stage predictions for stacking, feature/label provenance and temporal availability checks, an image ablation and independent external dataset. Resize/augmentation, seeds and source/label definitions must be documented. Transfer learning is a proposed next experiment, not a result demonstrated in this report.

## Scope

This is an experimental learning artifact, not a validated diagnostic system, medical recommendation, or deployed clinical service. No real patient records, executable model, or clinical authorization are claimed by this repository. The PDF contains screenshots of a historical environment; the repository does not require credentials.
