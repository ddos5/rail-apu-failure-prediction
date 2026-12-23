# Rail APU failure prediction

Predicting failures of rail air production units from sensor data. University project for Intelligent Data Analysis at FIIT STU, 2026, made in a pair (teammate not named at his request). The notebook is in Slovak.

## Who did what

| Part | Author |
|---|---|
| Preprocessing, own ID3 decision tree, scikit-learn models (3.1, 3.2) | Tymofii Spivak |
| Hyperparameter tuning, strategy evaluation, model selection, final pipeline (3.3, 3.4) | teammate |
| Decisions and conclusion | both |

## Approach

- 13 194 readings after removing duplicates, about 12 % of them failures
- Train/test split and 5-fold cross-validation grouped by unit, so one unit is never in both parts
- Main metric is average precision (PR-AUC), because failures are rare
- The test set was used only once, after the model was selected

## Results

| Model | CV PR-AUC |
|---|---|
| Random baseline | 0.121 |
| Own ID3 | 0.407 |
| Logistic regression (selected) | 0.461 |
| Voting ensemble | 0.472 |

The selected model reached PR-AUC 0.448 and ROC-AUC 0.811 on the test set. We chose logistic regression because the ensemble was only 0.011 better and needed three models.

Joining the unit registry helped the most. Treating the motor current value 99 as an error code also improved logistic regression.

## Tools

Python, pandas, scikit-learn, Matplotlib, seaborn, Jupyter

The dataset is not included, so the notebook shows saved outputs but cannot be run without it.
