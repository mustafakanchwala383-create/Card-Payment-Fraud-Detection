# Card Payment Fraud Detection: Rules vs Machine Learning

A fraud detection model built in Python on 60,000 synthetic card payments with a 1.1% fraud rate.

## What it does
- Compares fraud rates by feature (new device, foreign merchant, night-time use, spend vs usual)
- Tests a fixed rule set against logistic regression and gradient boosting
- Scores models on precision, recall and PR-AUC, which suit rare events better than accuracy
- Sets the alert threshold on cost, weighing missed fraud against a EUR 4 review cost per alert

## Key results (test set)
- At the same alert volume as the rules, the model catches 63% of fraud against 52% for the rules
- Logistic regression: ROC-AUC 0.95, PR-AUC 0.52

## Tools
Python, pandas, scikit-learn, matplotlib

## Note
The data is synthetic, generated in the notebook with a fixed random seed. No real customer data is used.
