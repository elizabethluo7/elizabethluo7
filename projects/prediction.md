# Predicting match outcomes from dating app data

**CIS 5450 · Team project · Polars, pandas, DuckDB, scikit-learn**

Our first decision tree was roughly **60% accurate** but missed positive matches. That made it a useful example of how overall accuracy can hide poor performance on the outcome we cared about.

I cleaned and transformed more than 50,000 records from the Kaggle Dating App Behavior Dataset 2025. Our team split interest lists with regular expressions, encoded categorical features and compared logistic regression, a decision tree and a random forest.

## What changed with tuning

We used a stratified 80/20 split and examined precision and recall for each class. Randomized search optimized for accuracy and reduced the F1 score for positive matches. In our decision tree experiments, Bayesian tuning raised weighted F1 from **0.64 to 0.72**. We also bootstrapped test predictions to estimate how sensitive that score was to the sample.

## Did photo count matter?

We tested whether match rates differed by photo count. A chi-square test gave **χ² = 2.19, p = 0.13**. We found insufficient evidence of an association in this dataset. The analysis also couldn’t tell us whether changing an individual profile’s photos would change its outcome.

[Back to portfolio](https://github.com/elizabethluo7)
