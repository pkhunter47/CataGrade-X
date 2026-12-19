# CataGrade-X: Multiscale Transfer for Joint Cataract Grading and Severity Estimation from Fundus Photographs

![Animated CataGrade-X research banner — illustrative artwork, not a study image or result](catagrade-x-research-banner.svg)

**Status: Ongoing research**

CataGrade-X investigates how color fundus photographs can support both ordered cataract grading and severity estimation.

## Approach

The project uses a two-stage multiscale Swin Transformer. It first learns binary cataract detection features, then transfers those features to predict five ordered cataract grades and a continuous severity score from 0 to 10. The study also examines calibration and robustness to image perturbations.

## Dataset and evaluation scope

The manuscript evaluates the approach on the Cataract Severity and Diagnostic Image Dataset (CSDI). It uses duplicate-group-separated folds. Patient identifiers could not be verified, so patient-disjoint evaluation cannot be claimed. The severity analysis uses one cohort, and independent validation under the same grading rubric remains future work.

## Repository contents

- `CataGrade-X_Reviewer_Recovery_Fixed.ipynb` — reviewer-recovery notebook.
- `catareg-all-seed.ipynb` — original all-seed experiment notebook.
- Full reports and experiment outputs are attached to the [research materials pre-release](https://github.com/pkhunter47/CataGrade-X/releases/tag/research-materials-2026-12).

## Experimental revision and reproducibility

The [revision research package](revision/README.md) contains seven source notebooks, deduplicated aggregate experiment tables (CSV and LaTeX), and aggregate result figures. It covers the targeted recovery runs, matched multiscale versus single-scale control, ConvNeXt-T joint baseline, calibration, uncertainty/referral, robustness, and image-format and field-of-view sensitivity analyses.

- [Training and analysis notebooks](revision/notebooks/)
- [Consolidated severity results](revision/results/final_revision/tables/severity_main.csv)
- [ConvNeXt-T joint comparison](revision/results/convnext_joint/convnext_joint_comparison_summary.csv)
- [Aggregate severity MAE figure](revision/results/final_revision/figures/severity_mae.png)
- [Artifact source manifest](revision/results/source_manifest.csv)

Historical results and newly recovered or retrained experiments are reported separately. The materials are research evidence, not a clinical validation or an independent replication. Image-level data, fundus examples, and confidential correspondence are not included in this public revision.

## Project status

This work is ongoing and under journal consideration. The release is marked as a pre-release because the research is not final. Journal acceptance has not been claimed.
