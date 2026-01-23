# xai-failure-analysis

Explainable AI–Driven Failure Analysis of Machine Learning Models
# Overview

Most machine learning projects focus on improving accuracy, but accuracy alone does not tell us how or why a model makes mistakes. In real-world systems, understanding model failures is often more important than improving overall performance.

In this project, I take a failure-centric approach to machine learning. Instead of explaining correct predictions, I focus specifically on false negatives—cases where individuals who earn more than $50K are incorrectly predicted as earning less. Using Explainable AI (XAI) techniques, I analyze why different models fail on these cases and what patterns drive those failures.

The goal is to show that model errors are systematic and interpretable, not random.

🧾Objectives

Train machine learning models on a real-world dataset

Identify and isolate systematic failure cases

Apply explainable AI methods to understand model decisions

Compare linear and non-linear models from a failure perspective

Demonstrate the importance of explainability beyond accuracy metrics

🗂️ Dataset

UCI Adult Income Dataset

Binary classification task:

Income >50K

Income ≤50K

After preprocessing:

~30,000 samples

~95 features after one-hot encoding

Dataset includes demographic, education, occupation, and employment-related attributes

📈Models Used
<Logistic Regression >

Linear and highly interpretable

Relies on a small number of dominant features

Tends to make conservative predictions

<Random Forest >

Non-linear, tree-based ensemble model

Captures complex feature interactions

More flexible but still prone to structured failures

❌Failure Case Definition

This project focuses on false negatives:

Individuals who actually earn more than $50K but are predicted by the model as earning ≤$50K.

These errors are critical because they represent systematic underestimation, especially for individuals with non-traditional income patterns.

📉Explainability Approach

SHAP (SHapley Additive exPlanations) is used to explain model behavior

Failure cases are analyzed separately for:

Logistic Regression (linear explanations)

Random Forest (non-linear explanations)

SHAP beeswarm plots visualize:

Feature importance

Direction of influence

Variability across failure cases

Rather than explaining the entire dataset, explanations are intentionally focused on failure subsets to highlight meaningful patterns.

📈Key Observations

Random Forest failures are driven by non-linear interactions between features such as marital status, age, occupation, capital gain, and working hours.

Logistic Regression relies heavily on a small set of linear features, including education level and marital status, leading to conservative predictions.

Both models struggle with high-income individuals who do not follow typical demographic or employment patterns.

Explainability reveals that these failures are structured, indicating opportunities for model improvement and bias mitigation.

🚀 Future Work

Extend the analysis to false positives

Apply explainability methods to deep learning models

Incorporate fairness and bias metrics

Explore strategies to reduce systematic model failures

🧾 Conclusion

This project demonstrates that explainable AI can be used not only to interpret model predictions, but also to understand why models fail. By shifting focus from accuracy to failure analysis, we gain deeper insights into model behavior and move closer to building reliable, transparent, and trustworthy AI systems.

✍️ Final Note

This project was intentionally designed to emphasize reasoning, interpretability, and failure analysis, rather than leaderboard-style performance. The goal is to reflect real-world ML thinking, where understanding mistakes is often more valuable than achieving marginal accuracy gains.
