# Car Fuel Efficiency (MPG)

Regression on 398 cars from 1970 to 1982. Notebook: `mpg_fuel_efficiency.ipynb`.

**Approach:** median imputation of 6 missing horsepower values inside the pipeline, five models compared by 5-fold cross-validation on the training set (the test set is used only for the final check), permutation importance.

**Results**

| Model | CV R² | Test R² | Test MAE |
|---|---|---|---|
| Gradient Boosting | 0.871 | 0.892 | 1.78 mpg |
| Random Forest | 0.852 | 0.924 | 1.52 mpg |
| Linear (log mpg) | 0.844 | 0.895 | 1.77 mpg |
| Linear | 0.803 | 0.845 | 2.29 mpg |

**Findings**
- Weight and model year are the main drivers; horsepower and displacement overlap heavily with weight.
- Modelling log(mpg) clearly helps linear models, and a simple model gets close to the ensembles.

**Limitations:** only 398 rows (noisy test split) and old cars, so do not apply to modern vehicles.
