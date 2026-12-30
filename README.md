# Aqueous Solubility Prediction (ESOL) with RDKit & Scaffold-Split ML

Predicting experimental aqueous solubility ($\log S$, mol/L) of small organic molecules from SMILES strings using RDKit physicochemical descriptors, Morgan fingerprints (ECFP4), Bemis–Murcko scaffold validation, and SHAP interpretability.

## Scientific Motivation
Aqueous solubility is a primary ADME bottleneck in early drug discovery. Standard random train/test splits often place structural analogues from the same chemical series in both training and test sets, artificially inflating model accuracy. This project quantifies that leakage and evaluates true out-of-scaffold generalisation across linear and tree-based models.

## Dataset & Feature Engineering
* **Source:** MoleculeNet ESOL (Delaney) dataset — **1,117** unique canonicalised small molecules across **269** distinct Bemis–Murcko scaffolds after SMILES validation and deduplication.
* **Leakage prevention:** Delaney's pre-computed ESOL predictions were held out strictly as an external reference benchmark; all model features were computed directly from canonical SMILES.
* **Features:** 10 RDKit physicochemical descriptors (`MW`, `MolLogP`, `TPSA`, `NumHDonors`, `NumHAcceptors`, `NumRotatableBonds`, `RingCount`, `NumAromaticRings`, `FractionCsp3`, `HeavyAtomCount`) + 2,048-bit Morgan fingerprints (`radius=2`, ECFP4).

## Validation Strategy: Random vs. Murcko Scaffold Split
* **Random 80/20 split:** **130** test molecules (**58.0%**) share a core ring scaffold with the training set.
* **Bemis–Murcko 80/20 split:** **0** shared scaffolds (**0.0%** leakage), directly testing generalisation to novel chemical series.

## Model Benchmark Results
| Split | Model | RMSE | MAE | $R^2$ |
| :--- | :--- | :---: | :---: | :---: |
| Random | Ridge (Combined) | 0.791 | 0.558 | 0.850 |
| Random | Random Forest (Combined) | 0.624 | 0.465 | 0.907 |
| Random | XGBoost (Descriptors only) | 0.636 | 0.461 | 0.903 |
| Random | XGBoost (Combined) | 0.592 | 0.450 | 0.916 |
| Random | Delaney ESOL ref (benchmark) | 0.921 | 0.696 | 0.796 |
| **Scaffold** | Ridge (Combined) | 1.081 | 0.863 | 0.726 |
| **Scaffold** | Random Forest (Combined) | 0.937 | 0.709 | 0.794 |
| **Scaffold** | XGBoost (Descriptors only) | 0.947 | 0.732 | 0.790 |
| **Scaffold** | **XGBoost (Combined)** | **0.895** | **0.691** | **0.812** |
| **Scaffold** | Delaney ESOL ref (benchmark) | 1.134 | 0.882 | 0.699 |

![Predicted vs Actual Solubility](figures/pred_vs_actual.png)

## Error Analysis & Chemical Interpretability
* **Generalisation gap:** Moving from random to Murcko scaffold splitting increased `XGBoost (Combined)` RMSE from **0.592** ($R^2 = 0.916$) to **0.895** ($R^2 = 0.812$), demonstrating how random splits overstate performance when 58.0% of test compounds share training scaffolds. Even on unseen scaffolds, `XGBoost (Combined)` outperformed Delaney's reference ESOL equation (RMSE **0.895** vs. **1.134**).
* **SHAP insights:** Lipophilicity (`MolLogP`) and molecular size (`MW`, `HeavyAtomCount`) are the dominant negative drivers of solubility, whereas polar surface area (`TPSA`) increases predicted solubility—aligning with classical medicinal-chemistry intuition (General Solubility Equation).
* **Chemical failure modes (Top 5 scaffold-split errors):**
  * *Under-predicted solubility — polyhydroxylated sugars & glycosides* (**Sucrose**, **Raffinose**, **Amygdalin**; abs. error 2.42–2.73 log units): High molecular weights (342–504 Da) pushed tree predictions downward despite extreme hydrophilicity (`MolLogP` −3.11 to −7.57, `TPSA` 190–269 Å²) and sparse representation of carbohydrate scaffolds in training.
  * *Over-predicted solubility — high crystal-lattice energy solids* (**Uric acid**, abs. error 2.52; **Teflubenzuron**, abs. error 2.29): Uric acid is a classic "brick-dust" compound—small (`MW` 168) and hydrophilic (`MolLogP` −1.77), yet poorly soluble ($\log S = -3.93$) due to planar aromatic stacking and strong intermolecular H-bonding in the solid state, which 2D descriptors alone cannot capture without melting-point data.

![Residuals Analysis](figures/residuals_analysis.png)
![SHAP Feature Importance](figures/shap_summary.png)

## Repository Structure
* `01_eda_and_baseline.ipynb` — SMILES validation, canonicalisation, Lipinski EDA, and Ridge regression baseline.
* `02_modeling_scaffold_and_shap.ipynb` — Murcko scaffold split, Ridge/RF/XGBoost benchmarks, residual error analysis, and SHAP interpretability.
* `figures/` — Exported evaluation and interpretability figures.
* `requirements.txt` — Python dependencies.
