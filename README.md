## Binary Classification Experiment: Prediabetes Identification

In addition to the main three-class classification task, I conducted a separate binary classification experiment to investigate how machine learning models perform when identifying prediabetes cases.

### 1. Objective

The goal of this experiment was to identify individuals with prediabetes (Class 1) by treating them as the positive class.

For this experiment, the original target labels were transformed as follows:

- **Positive (1):** Prediabetes
- **Negative (0):** No Diabetes and Diabetes

This binary setup was explored separately from the main three-class classification task.

### 2. Experimental Approach

I compared two training strategies:

**Baseline Models**
- CatBoost
- XGBoost
- Random Forest
- Soft Voting Classifier

These models were trained using the original imbalanced training data.

**Undersampling Models**

To address class imbalance, I applied random undersampling to the majority class in the training data, producing a balanced 50:50 training set.

The test set was kept unchanged to preserve the original class distribution and provide a more realistic evaluation.

### 3. Results

The following table compares the baseline models with the models trained using undersampling.

| Model | Accuracy | ROC-AUC | Prediabetes Recall | F2-score | Precision |
|---|---:|---:|---:|---:|---:|
| CatBoost (Baseline) | 0.9799 | 0.6813 | 0.00% | 0.0000 | 0.00% |
| XGBoost (Baseline) | 0.9799 | 0.6743 | 0.00% | 0.0000 | 0.00% |
| Random Forest (Baseline) | 0.9799 | 0.6473 | 0.00% | 0.0000 | 0.00% |
| Soft Voting (Baseline) | 0.9799 | 0.6732 | 0.00% | 0.0000 | 0.00% |
| Soft Voting (Undersampling) | 0.5489 | 0.6753 | 72.03% | 0.1342 | 3.16% |
| XGBoost (Undersampling) | 0.5505 | 0.6743 | 71.27% | 0.1333 | 3.14% |
| Random Forest (Undersampling) | 0.5474 | 0.6683 | 71.38% | 0.1327 | 3.12% |
| CatBoost (Undersampling) | 0.5539 | 0.6716 | 69.98% | 0.1318 | 3.10% |

### 4. Key Observations

- The baseline models achieved high accuracy but failed to identify prediabetes cases at the default classification threshold.
- Undersampling substantially increased prediabetes recall, allowing the models to identify approximately 70–72% of positive cases.
- This improvement came with a considerable reduction in precision and overall accuracy.
- The Soft Voting Classifier achieved the highest recall (72.03%) and F2-score (0.1342) among the undersampling models.
- Despite the improvement in recall, the low precision indicates that many predicted prediabetes cases were false positives.

These results demonstrate the trade-off between identifying more minority-class samples and generating false-positive predictions.

### 5. Model Interpretability

I also explored model interpretability using SHAP (SHapley Additive exPlanations) to investigate the contribution of individual features to the model's predictions.

The features with the highest mean absolute SHAP values included:

| Feature | Mean Absolute SHAP Value |
|---|---:|
| Age | 0.33 |
| BMI | 0.31 |
| High Cholesterol | 0.26 |
| General Health | 0.22 |
| Income | 0.13 |
| High Blood Pressure | 0.09 |

The results suggest that Age, BMI, High Cholesterol, and General Health were among the most influential features in the model's predictions.

SHAP values describe the contribution of features to model predictions; they should not be interpreted as evidence of causal relationships.

### 6. Conclusion

The binary classification experiment highlighted the difficulty of identifying prediabetes in a highly imbalanced dataset.

Although the baseline models achieved high accuracy, they failed to detect positive cases at the default threshold. Applying random undersampling improved minority-class recall considerably, but this came at the cost of low precision and reduced accuracy.

The findings emphasize that accuracy alone is not sufficient for evaluating models on imbalanced datasets. Metrics such as recall, precision, F2-score, and ROC-AUC provide a more informative assessment of model performance.

This experiment is a separate investigation alongside the main three-class classification task, which retains its focus on distinguishing between no diabetes, prediabetes, and diabetes.
