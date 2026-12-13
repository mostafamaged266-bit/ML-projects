# Machine Learning Portfolio


Three end-to-end projects on classic public datasets. Each one covers the same workflow: data quality checks, exploratory analysis, feature engineering, a leakage-safe scikit-learn pipeline, model comparison with cross-validation, honest evaluation on a held-out test set, and written conclusions with limitations.


| # | Project | Task | Best result |
|---|---|---|---|
| 1 | [Titanic survival](01-titanic-survival/) | Binary classification | ~83% CV accuracy (baseline 61.7%) |
| 2 | [Diamond price](02-diamonds-price/) | Regression | R² 0.983, MAE about $275 |
| 3 | [Car fuel efficiency](03-mpg-fuel-efficiency/) | Regression (small data) | CV R² 0.871, MAE about 1.8 mpg |


## Skills shown
- Pandas data cleaning, missing values, outlier and data-error detection
- EDA with Matplotlib and Seaborn, including explaining surprising findings (e.g. why "Ideal" diamonds look cheaper)
- Feature engineering (title extraction, family size, ordinal grades, log transforms)
- scikit-learn `Pipeline` and `ColumnTransformer` to avoid data leakage
- Linear models, Random Forest and Gradient Boosting; cross-validation; overfitting checks; permutation importance


## Run it
```bash
pip install -r requirements.txt
jupyter lab
```
Open a notebook inside its project folder (the CSV file sits next to it).


## Data sources
Titanic: [Kaggle Titanic competition data](https://www.kaggle.com/c/titanic/data). Diamonds: the [ggplot2 diamonds dataset](https://ggplot2.tidyverse.org/reference/diamonds.html). MPG: the [UCI Auto MPG dataset](https://archive.ics.uci.edu/dataset/9/auto+mpg). All are public teaching datasets.

