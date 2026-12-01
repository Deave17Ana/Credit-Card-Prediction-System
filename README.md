# Credit Card Default Prediction

**Problem:** Help a bank identify customers at risk of credit card default.

**Approach:** EDA, chi-square tests, feature encoding and SMOTE, then Random Forest, KNN and neural network (ANN) classifiers over six payment-status classes.

**Result:** Validation accuracy was 82% (KNN), 80% (Random Forest) and 70% (ANN). Random Forest was selected and scored 79% on the test set. This is below the 88% from always predicting the majority class (status 0), and recall on higher-risk classes is mostly weak, so the model is not ready for lending decisions. Next steps: better class-imbalance handling and evaluation on recall and F1.

**Files:** `CC Final.pdf` (report), `Final V1.ipynb.zip` (notebook). The input data is not included.

**Tools:** Python, scikit-learn, imbalanced-learn
