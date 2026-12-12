# CataGrade-X: Multiscale Transfer for Joint Cataract Grading and Severity Estimation from Fundus Photographs

**Status: Ongoing research**

CataGrade-X investigates how color fundus photographs can support both ordered cataract grading and severity estimation.

## Approach

The project uses a two-stage multiscale Swin Transformer. It first learns binary cataract detection features, then transfers those features to predict five ordered cataract grades and a continuous severity score from 0 to 10. The study also examines calibration and robustness to image perturbations.

## Dataset and evaluation scope

The manuscript evaluates the approach on the Cataract Severity and Diagnostic Image Dataset (CSDI). It uses duplicate-group-separated folds. Patient identifiers could not be verified, so patient-disjoint evaluation cannot be claimed. The severity analysis uses one cohort, and independent validation under the same grading rubric remains future work.

## Project status

This work is ongoing and under journal consideration. This repository currently contains a project overview. Code, detailed reports, and unpublished experimental results are not included.
