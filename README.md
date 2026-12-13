# Imbalanced Classification Drill

This notebook trains a logistic regression classifier on an imbalanced synthetic dataset and evaluates it using a confusion matrix, precision, and recall. It selects a threshold on validation data to target at least 80% recall, then evaluates once on held-out test data. Accuracy can mislead because predicting every case as negative can still be about 95% accurate while missing every positive case.

## Run

Install the dependencies with `python -m pip install jupyter scikit-learn pandas matplotlib`, then run `jupyter notebook` and open `imbalanced_classification.ipynb`.
