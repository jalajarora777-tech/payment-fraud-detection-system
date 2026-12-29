
FRAUD DETECTION SYSTEM


Project README · Problem statement, methodology, results and technology
Project type Machine Learning · Binary Classification · Fraud Risk Scoring
Dataset transactions_project.csv · 20,060 simulated transaction records
Target fraud (1 = fraudulent, 0 = genuine)
Environment Google Colab / Jupyter Notebook
Submission note: This PDF is supplementary documentation only. The assignment requires one completed Google Colab
.ipynb notebook, run from top to bottom with all outputs visible. Submit the notebook, not this PDF, as the graded
deliverable.
Fraud Detection System · Project README Page 2
1. Project Overview
Digital payment platforms must decide quickly whether each transaction should be approved, sent for manual review, or
blocked. Fraud is rare, but the financial impact of missing fraud can be much higher than the cost of reviewing a genuine
payment. This project builds a reproducible machine-learning workflow to identify suspicious transactions and support
risk-based decisions.
Problem Statement
The raw transaction data contains duplicates, inconsistent category labels, missing values and impossible values. The
project cleans the data, compares classification approaches fairly under class imbalance, selects a decision threshold using
explicit error costs, and provides a function that returns a risk percentage and an operational action for an individual
transaction.
Project Objectives
•
Prepare a reliable transaction table and engineer an amount_ratio feature.
•
Build preprocessing and train/test workflows without leaking test information.
•
Compare Logistic Regression, Random Forest and Gradient Boosting using fraud-aware metrics and cross-validation.
•
Tune Random Forest and choose a threshold that minimizes the specified total error cost.
•
Evaluate Isolation Forest, inspect feature importance and implement APPROVE / REVIEW / BLOCK scoring.
2. Dataset Description
The project uses transactions_project.csv, a simulated practice dataset containing 20,060 transaction rows. It is not real
payment-platform data and does not represent actual customers or real fraud events.
Field group Examples / purpose
Transaction timing hour, day_of_week
Payment details amount_usd, merchant_category, payment_method
Device and account device_type, is_new_device, account_age_days
Behavioural signals txns_last_24h, avg_amount_30d, failed_logins_24h
Location and network distance_from_home_km, is_international, country_mismatch, ip_risk_score
Target fraud — 1 for fraud, 0 for genuine
The transaction identifier (txn_id) is excluded from model features. The engineered feature amount_ratio is amount_usd
divided by avg_amount_30d.
3. Data Preparation and Methodology
•
Cleaning: remove exact duplicates, standardise category labels using strip and title case, and remove rows where
amount_usd is not positive or account_age_days is negative.
• Missing values: fill account_age_days, distance_from_home_km and ip_risk_score with their medians.
•
Features: use 14 numeric columns (including amount_ratio) and three categorical columns.
•
Preprocessing: StandardScaler for numeric columns and OneHotEncoder(handle_unknown='ignore') for categorical
columns, combined with ColumnTransformer.
•
Split: 75% training and 25% test using stratification and random_state=42.
•
Cross-validation: 5-fold StratifiedKFold with shuffle=True and random_state=42.
•
Class imbalance: compare class_weight='balanced' and training-only oversampling. The test set is not oversampled.
4. Models and Evaluation
Model Role in the project
Logistic Regression Baseline classifier; also evaluated with balanced class weights and training-only oversampling.
Random Forest Ensemble classifier; evaluated and tuned using GridSearchCV with average precision.
Fraud Detection System · Project README Page 3
Model Role in the project
Gradient Boosting Second supervised ensemble for comparison.
Isolation Forest Unsupervised anomaly-detection model fitted without fraud labels.
Evaluation Metrics
Accuracy measures overall correctness; Precision measures how many flagged transactions are actually fraud; Recall
measures how much fraud is detected; PR-AUC summarises the precision-recall trade-off and is especially useful when
fraud is rare; ROC-AUC measures ranking separation between fraud and genuine transactions. PR-AUC is important
because high accuracy alone can hide poor fraud detection.
5. Cost-Sensitive Threshold and Action Policy
The project assigns a cost of $200 to a missed fraudulent transaction (false negative) and $5 to a genuine transaction
incorrectly flagged for review (false positive). Total Cost = $200 × FN + $5 × FP.
The Random Forest grid search uses 200 trees, class_weight='balanced_subsample', 5-fold stratified cross-validation and
average_precision scoring. The threshold is selected from out-of-fold training probabilities, not from the test set, to avoid
using test information for model decisions.
Risk probability Decision Meaning
Below selected threshold APPROVE Allow transaction under the current model policy.
At/above selected threshold and below 0.60 REVIEW Send transaction to manual review.
0.60 or higher BLOCK Block transaction under the configured policy.
6. Key Reference Findings
The figures below are the assignment's pinned reference values and expected tolerance bands, not a claim that this PDF independently reran
the user's notebook. Confirm final values against the visible output of the completed notebook.
Area Reference result
Cleaning 20,060 starting rows; 60 duplicates removed; 14 impossible rows removed; 19,986 rows retained.
Fraud prevalence 331 frauds; fraud rate approximately 0.0166 (1.66%).
Task 2 split 14,989 training rows and 4,997 test rows; 248 training frauds and 83 test frauds.
Best CV model Random Forest; mean cross-validated PR-AUC approximately 0.456.
Tuned Random Forest Best parameters: max_depth=14, min_samples_leaf=20; best CV PR-AUC approximately 0.502.
Tuned test metrics Accuracy 0.9632; Precision 0.244; Recall 0.578; PR-AUC 0.496; ROC-AUC 0.901.
Cost threshold Approximately 0.28; test cost decreases from $7,745 at 0.50 to $6,875 at the selected threshold.
Isolation Forest PR-AUC 0.066; ROC-AUC 0.784.
Top RF features amount_ratio (0.260), amount_usd (0.162), hour (0.091).
Example transactions Txn A: risk 2.4 / APPROVE; Txn B: 88.6 / BLOCK; Txn C: 76.0 / BLOCK.
Test-set actions APPROVE 4,441; REVIEW 450; BLOCK 106. Fraud counts: 22 / 18 / 43 respectively.
7. Technology Stack
Technology Use
Python 3 Core programming language.
Google Colab / Jupyter Notebook Notebook-based development, execution and presentation of results.
pandas Loading, cleaning, transforming and summarising tabular transaction data.
NumPy Numerical operations, threshold calculations and array-based predictions.
Matplotlib / Seaborn Visualising fraud counts, category rates, distributions and threshold costs.
scikit-learn Preprocessing, pipelines, model training, cross-validation, grid search and evaluation metrics.
8. Repository Structure and How to Run
Fraud Detection System · Project README Page 4
Recommended project folder structure:
fraud_project/
■■■ data/
■ ■■■ transactions_project.csv
■■■ fraud_detection_project.ipynb
1 Open Google Colab and upload the CSV file in the expected data location.
2 Open fraud_detection_project.ipynb and confirm DATA_PATH points to the CSV.
3 Select Runtime → Restart session, then Run all.
4 Check that every cell completes without errors, plots and printed outputs are visible, and results_1 through results_5
are populated.
5 Save and submit the single completed .ipynb notebook as required by the assignment.
9. Limitations and Responsible Use
•
The dataset is simulated, so results do not establish real-world fraud detection performance.
•
Feature importance describes how the fitted Random Forest uses variables; it does not prove that a feature causes
fraud.
•
Fraud patterns and attack strategies can change over time. A deployed system would need monitoring, validation and
periodic retraining.
•
The $200 and $5 cost assumptions are simplified project settings. A real organisation should estimate costs with its own
operational and financial data.
•
A model score should support, not replace, appropriate human review, governance, security and fairness checks.
10. Conclusion
This project demonstrates an end-to-end fraud analytics workflow: data quality checks, feature engineering, imbalanced
classification, model comparison, cost-sensitive threshold selection and transaction-level risk scoring. The tuned Random
Forest is the strongest supervised model in the pinned reference results, while the three-way action policy provides a simple
operational interface for approving, reviewing or blocking transactions. Further validation on representative real-world data
would be necessary before production use.
Prepared from the supplied project problem statement and project structure guide. The completed notebook remains the primary assessed
deliverable.
