# Dataset and evaluation audit

**Status:** Open — documentation-only review, December 17, 2026.

This audit describes the version of the notebook and dataset inspected on branch main before the documentation update (commit e330c96828cb45aa19cfc5fef9575f0514d42563). No model was retrained or executed during the audit.

## Findings

| ID | Severity | Finding | Recommended action |
| --- | --- | --- | --- |
| E1 | Critical | All 15,832 evaluation images have identical Git blob hashes to files in the 27,558-image training set. | Deduplicate before splitting; group by patient/source if metadata is available. |
| E2 | Critical | The same testing_set generator is passed as validation_data in training and used for final evaluation. | Establish separate train, validation and untouched test splits. |
| E3 | High | Shuffled generators are used for feature extraction or prediction, followed by labels from generator.classes in original order. The saved CNN 1 classification report is around 50% despite a much higher evaluate() score. | Use non-shuffled evaluation/feature generators and verify prediction-label alignment. |
| E4 | High | Ensemble voting uses argmax on outputs that include single-neuron sigmoid predictions. | Convert sigmoid probabilities to binary labels with an explicit threshold; handle softmax outputs separately if applicable. |
| E5 | High | Single-image inference does not apply the same rescaling as training and checks equality to 1 rather than a threshold. | Use consistent preprocessing and thresholding. |
| E6 | High | The notebook saves or loads model variables/files out of order and references untracked artifacts. | Reorder the workflow, document artifacts and verify execution from a fresh kernel. |
| E7 | Medium | No fixed random seeds; dependency versions do not establish the exact historical runtime. | Record environment, set seeds, and test a reproducible run. |
| E8 | Medium | Dataset provenance and redistribution terms are unverified. | Confirm source/release/license and replace tracked full dataset with documented acquisition steps once safe. |

## Dataset verification

The recursive Git tree was filtered to image files under training_set and testing_set. Image blob SHA values were compared across splits. Non-image files (including Thumbs.db) were excluded.

- Training: 27,558 images, all distinct by blob hash.
- Evaluation: 15,832 images, all distinct by blob hash within that split.
- Evaluation images also in training: 15,832 (100%).
- Distinct image blobs across both splits: 27,558.

Exact hash matching does not detect all possible near-duplicates or patient-level overlap. The findings apply to the published snapshot; any separate later experiments must be verified against their own data and code.

## Evaluation acceptance checklist

- [ ] Verify dataset provenance and permitted use.
- [ ] Create reproducible, non-overlapping splits.
- [ ] Check exact duplicates, near-duplicates and patient grouping where feasible.
- [ ] Use validation data for model selection only.
- [ ] Evaluate the final model on an untouched test set.
- [ ] Align labels with predictions and validate class mapping.
- [ ] Report confusion matrix, class-wise precision/recall/F1, accuracy and ROC-AUC where appropriate.
- [ ] Discuss false negatives and limitations; avoid clinical claims.
- [ ] Run from a clean environment and record dependencies, seeds and model artifacts.

## Scope

This is a research/educational prototype. Saved notebook results are historical observations, not evidence of generalization. The original notebook and dataset were deliberately preserved during the documentation update.
