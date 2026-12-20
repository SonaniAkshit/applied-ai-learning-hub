# Machine Learning for Applied AI & GenAI

This study map organizes core Machine Learning concepts, data handling, preprocessing, pipelines, model intuition, and evaluation metrics into a 5-day track designed for learners building Applied AI and GenAI systems. It uses the reference playlist (`[https://www.youtube.com/watch?v=ZftI2fEz0Fw&list=PLKnIA16_Rmvbr7zKYQuBfsVkjoLcJgxHH](https://www.youtube.com/watch?v=ZftI2fEz0Fw&list=PLKnIA16_Rmvbr7zKYQuBfsVkjoLcJgxHH)`) and focuses on practical engineering intuition, scikit-learn workflows, and deployment-ready structure.

---

## 1. Day 1 — Foundations, Project Flow & Tensor Basics

* **Video 02 — AI vs. ML vs. DL for Beginners:** Distinguish artificial intelligence, machine learning, and deep learning to frame problem boundaries accurately.
* **Video 03 — Types of Machine Learning:** Understand supervised, unsupervised, and related learning paradigms and where each fits.
* **Video 09 — ML Development Life Cycle (MLDLC):** Follow the end-to-end lifecycle from problem framing and data collection to deployment and monitoring.
* **Video 11 — What are Tensors:** Build foundational intuition for multi-dimensional arrays/tensors as a bridge toward deep learning and PyTorch.
* **Video 13 — End-to-End Toy Project:** Walk through a complete baseline ML workflow to see how data, preprocessing, modeling, and evaluation connect.

---

## 2. Day 2 — Data Formats, APIs & Missing Data Handling

* **Video 15 — Working with CSV Files:** Load, inspect, and write tabular datasets reliably.
* **Video 16 — Working with JSON / SQL:** Parse structured JSON payloads (relevant to APIs and LLM/tool responses) and query relational data with SQL.
* **Video 17 — Fetching Data from an API:** Consume external HTTP/JSON endpoints—useful background for data ingestion and tool/API integration.
* **Video 19 — Understanding Your Data:** Inspect shapes, types, distributions, anomalies, and target alignment before modeling.
* **Videos 36 & 37 — Handling Missing Data (Simple Imputer):** Identify missing values and apply imputation strategies cleanly using scikit-learn's `SimpleImputer`.

---

## 3. Day 3 — Preprocessing, Feature Scaling & ML Pipelines

* **Video 24 — Feature Scaling (Standardization):** Normalize feature scales so gradient-based and distance-sensitive models behave predictably.
* **Video 26 — Encoding Categorical Data:** Convert categorical text labels into numeric representations appropriate for the feature type.
* **Video 27 — One-Hot Encoding:** Represent nominal multi-category features without introducing artificial ordinal rankings.
* **Video 28 — Column Transformer in Scikit-Learn:** Apply different transformations to specific numeric and categorical columns in a single unified step.
* **Video 29 — Machine Learning Pipelines A–Z:** Bundle preprocessing and estimators into a single reproducible `Pipeline` to prevent data leakage and simplify serving in APIs or apps.

---

## 4. Day 4 — Core Models, Optimization & Overfitting

* **Video 50 — Simple Linear Regression (Code + Intuition):** Learn continuous target prediction, line fitting, and baseline regression code in scikit-learn.
* **Video 56 — Gradient Descent Animation & Intuition:** Build visual intuition for how iterative parameter updates minimize loss without getting bogged down in heavy derivations.
* **Video 61 — Bias-Variance Trade-off (Overfitting):** Understand underfitting vs. overfitting, model capacity, and generalization—a staple technical interview topic.
* **Video 71 — Logistic Regression (Sigmoid Function):** Understand binary classification probabilities, decision thresholds, and the sigmoid mapping.

---

## 5. Day 5 — Evaluation Metrics, Tree/Clustering Models & ROC-AUC

* **Video 52 — Regression Metrics (MSE, MAE, R2):** Evaluate continuous predictions using Mean Squared Error, Mean Absolute Error, and $R^2$, and know how outliers affect each.
* **Videos 75 & 76 — Confusion Matrix, Precision, Recall, F1:** Measure classification trade-offs across false positives and false negatives—concepts that also transfer to retrieval relevance and classification/guardrail checks in AI systems.
* **Videos 80 & 91 — Decision Trees & Random Forest Intuition:** Understand non-linear splits, ensemble averaging/bagging, and practical strengths/limits on tabular data.
* **Videos 103 & 104 — K-Means Clustering (Intuition + Code):** Group unlabeled points by distance/similarity to build intuition for clustering and high-dimensional embedding groupings.
* **Video 134 — ROC Curve / ROC-AUC:** Inspect threshold-independent ranking/classification performance via True Positive Rate vs. False Positive Rate.

---

## Practical Tips & Best Practices

* **Prioritize Intuition and Code Over Heavy Math Derivations:** Focus on visual mental models, when to use each technique, and clean scikit-learn implementation rather than spending hours on manual calculus proofs during an initial pass.
* **Always Encapsulate Preprocessing in `ColumnTransformer` and `Pipeline`:** Keep feature transformations inside a pipeline so training and inference apply identical steps and avoid data leakage.
* **Inspect Data Before Choosing Models or Imputers:** Check distributions, missingness patterns, and class balance first so scaling, encoding, and imputation match the actual data.
* **Match Metrics to the Cost of Errors:** Choose precision, recall, F1, MAE, or MSE based on which mistake is costlier in the problem domain rather than relying on a single default number.
* **Watch Out for Leakage and Overfitting:** Fit transformers/scalers/imputers only on training data, and validate generalization rather than training score alone.
* **Keep Notes and Code Reproducible:** Save concise takeaways and clean scripts in your learning repository so concepts stay easy to review before projects and interviews.