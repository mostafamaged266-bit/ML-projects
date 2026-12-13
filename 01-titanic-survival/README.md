# Titanic: Who Survived?

Binary classification on 891 passengers. Notebook: `titanic_survival.ipynb`.

**Approach:** EDA, engineered features (`Title`, `FamilySize`, `IsAlone`, `HasCabin`), median/most-frequent imputation and one-hot encoding inside a pipeline, stratified train/test split, 5-fold CV.

**Results**
- Baseline (always "died"): 61.7%
- Logistic Regression: 83.0% CV, 82.7% test
- Random Forest: 82.9% CV, 81.0% test

**Findings**
- Title, sex and class drive survival (Mrs 79%, Miss 70%, Master 57%, Mr 16%).
- Small families survived more than people travelling alone.
- The model recalls only 65% of actual survivors.

**Limitations:** small test set (179 rows), so differences of about 2 points are noise; `Age` imputed with the global median.
