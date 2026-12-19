# CataGrade-X · Experimental revision

This directory records the supplied CataGrade-X training, recovery, and analysis work for the study of joint ordered cataract grading and continuous severity estimation from color fundus photographs. It supplements rather than replaces the original notebooks at the repository root.

## Workflow and notebook guide

| Notebook | Purpose | Compute and inputs |
| --- | --- | --- |
| [01 — Targeted training](notebooks/catagrade-x-01-targeted-reviewer-training.ipynb) | Recover original protocol; targeted Stage A/Stage B training, matched single-scale control and field-of-view experiments | GPU; original reports, datasets, checkpoint outputs as applicable; may require multiple sessions |
| [02 — Analysis](notebooks/CataGradeX_02_Reviewer_Analysis_FIXED.ipynb) | Analyze the historical and newly trained predictions separately | CPU; original reports and Notebook 01 outputs |
| [03 — ConvNeXt-T Joint](notebooks/catagrade-x-notebook-3-convnext-t-joint.ipynb) | Train or recover the matched ConvNeXt-T joint baseline, calibration and paired comparisons | GPU; original reports, images, and Notebook 01 outputs |
| [04 — Final consolidation](notebooks/catagrade-x-04-final-consolidation-standalone.ipynb) | Consolidate numeric results, verify ConvNeXt OOF summaries against saved predictions and produce figures | CPU; original full reports, recovery, final-analysis and joint-result archives or extracted folders |
| [Targeted recovery experiments](notebooks/catagrade-x-targeted-recovery-and-reviewer-experim.ipynb) | Earlier targeted recovery and analysis implementation | GPU; original reports and datasets |
| [Hash-verified recovery](notebooks/cataract-recovery.ipynb) | Earlier recovery notebook; validates image matches and reuses available checkpoints | GPU; original reports, images and optional weights |
| [Coding revision v3](notebooks/CataGradeX_Reviewer_Revision_v3.ipynb) | Standalone reconstructed implementation from manuscript; **not** original source | GPU; original binary/severity/inner CSV manifests and images |

Run notebooks 01 → 02 → 03 → 04 for the targeted workflow. The final three are alternative/earlier recovery or reconstructed implementations, not additional mandatory steps. Read each notebook's configuration before running: most expect Kaggle-style mounted inputs and paths, original reports, dataset access, and saved experiment outputs that are **not** included in this public revision. Use the original three-seed (42, 123, 2026) reports and locked split manifests; do not recreate or randomly substitute splits. Enable internet for ImageNet weight downloads only if needed. The ConvNeXt run records its environment in [environment.json](results/convnext_joint/environment.json); some historical code expects a different timm version.

## Results and evidence

- [Final revision tables (CSV and LaTeX)](results/final_revision/tables/) — consolidated grade/severity results, comparison and confidence intervals, calibration, uncertainty/referral, efficiency, robustness, and audit summaries.
- [ConvNeXt-T joint comparison](results/convnext_joint/) — historical and new/verified recovery provenance kept explicit.
- [Final analysis](results/final_analysis/) — aggregate sensitivity analyses, calibration, domain generalization and separate retraining results.
- [Recovery status](results/recovery/analysis_status.json) and [earlier analysis status](results/reviewer_tables/analysis_status.json) — historical snapshots; older records may list work that later snapshots completed.
- [Source manifest](results/source_manifest.csv) maps included members of all seven supplied archives to retained files, with SHA-256 checksums of published bytes. Byte-identical content is stored once; different versions of a table remain separately accessible via the manifest.

### Example: calibrated severity analysis

The supplied three-seed aggregate comparison reports:

| Model | Severity MAE (mean ± SD) | Grade accuracy | Balanced accuracy | Macro-F1 |
| --- | ---: | ---: | ---: | ---: |
| Swin-T standard joint (historical) | 0.6764 ± 0.0032 | 68.09% | 64.80% | 62.46% |
| CataGrade-X (historical) | 0.6456 ± 0.0072 | 72.01% | 70.51% | 68.08% |
| ConvNeXt-T Joint (new or verified recovery) | 0.6488 ± 0.0151 | 75.22% | 68.35% | 67.40% |

Source: [comparison summary](results/convnext_joint/convnext_joint_comparison_summary.csv). Different models lead on different endpoints; this is not evidence of universal superiority. Standard deviations are across the three seeds, not confidence intervals. The single-scale control has a separate retraining comparison in the consolidated tables.

![Aggregate severity MAE, mean and SD across seeds](results/final_revision/figures/severity_mae.png)

[Confusion matrix for seed 2026 only](results/final_revision/figures/confusion_seed2026.pdf) — not the three-seed mean.

## Evaluation limits and public sharing

- The supplied CSDI severity analysis covers 187 images in 173 duplicate groups under five locked folds. Verified patient identifiers were unavailable; duplicate-group separation is not verified patient-disjoint evaluation.
- External binary evaluation does not establish external validation of five-grade or continuous severity predictions. Calibration and referral do not establish clinical safety.
- Original versus retrained checkpoints, raw versus calibrated conditions, and historical versus later analyses must be interpreted separately. Earlier pending-status files are archived as historical evidence, not current completion statements.
- This is a public research-only collection. Raw fundus images, per-image labels, predictions and split records, file/hash diagnostics, model weights, confidential reviewer correspondence, response drafts and unpublished manuscript text are not included. The public consolidation notebook retains numeric analysis and figure generation; its private editorial cells have been omitted or replaced. Notebook output cells were cleared to minimize personal/image-level content.
- The original artifacts remain authoritative. These notebooks were syntax-checked, not rerun on the GPU in this upload; full reproducibility requires the original controlled inputs and dependencies, and appropriate permissions to access them.

See the repository root for the ongoing project status.
