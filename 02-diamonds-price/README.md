# Diamonds: What Determines the Price?

Regression on about 54k diamonds. Notebook: `diamonds_price.ipynb`.

**Approach:** removed 23 rows with impossible dimensions, explored the skewed price distribution, used explicit ordinal encoding for cut/colour/clarity, compared linear and tree models, checked overfitting and cross-validated the best two.

**Results (test set)**

| Model | R² | MAE | RMSE |
|---|---|---|---|
| Hist Gradient Boosting | 0.983 | $275 | $517 |
| Random Forest | 0.982 | $261 | $527 |
| Linear (log price) | 0.952 | $455 | $867 |
| Linear (raw price) | 0.912 | $787 | $1,174 |

**Findings**
- Carat dominates price (correlation 0.92; near-linear in log-log space).
- Better cuts look cheaper on average only because they are smaller stones; after controlling for size, cut matters very little.
- Predicting log(price) improves the linear model a lot.

**Limitations:** 146 duplicate rows kept (may appear in both train and test); no certification or seller data.
