# Model Validation, Overfitting Control & Hyperparameter Tuning

## Internship Task 3 – Maincrafts Technology

### Project Overview
This project focuses on evaluating machine learning models, detecting overfitting, applying cross-validation, and performing hyperparameter tuning to improve model performance.

### Dataset
**California Housing Dataset**

- Total records: 20,640
- Number of features: 8
- Training data: 80%
- Testing data: 20%

### Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
- Google Colab

### Models Implemented
1. Linear Regression
2. Ridge Regression
3. Decision Tree Regressor
4. Tuned Decision Tree Regressor

### Key Concepts Covered
- Training and testing performance comparison
- Overfitting detection
- Feature scaling using StandardScaler
- 5-Fold Cross-Validation
- Hyperparameter tuning using GridSearchCV
- RMSE and R² evaluation metrics
- Model comparison and selection

### Hyperparameter Tuning
GridSearchCV was used to tune the Decision Tree Regressor.

**Best Parameters:**
- max_depth: 10
- min_samples_split: 2
- min_samples_leaf: 4

### Model Comparison

| Model | Test RMSE | Test R² |
|---|---:|---:|
| Linear Regression | 0.745581 | 0.575788 |
| Ridge Regression | 0.745557 | 0.575816 |
| Decision Tree | 0.702829 | 0.623042 |
| Tuned Decision Tree | 0.638736 | 0.688659 |

### Best Model
The **Tuned Decision Tree Regressor** was selected as the best model because it achieved the lowest testing RMSE (0.638736) and the highest testing R² (0.688659) among the evaluated models.

### Project Files
- `AI_ML_Task3_Model_Validation_Tuning.ipynb` – Complete implementation.
- `best_task3_model.pkl` – Saved tuned model.
- `task3_scaler.pkl` – Saved feature scaler.
- `AI_ML_Task3_Model_Validation_Tuning_Report.pdf` – Project report.

### Conclusion
This task helped demonstrate how model validation, cross-validation, and hyperparameter tuning can improve machine learning model performance and help control overfitting. The tuned Decision Tree performed better than the other evaluated models on the test dataset.

**Internship:** Maincrafts Technology  
**Task:** 3 – Model Validation, Overfitting Control & Hyperparameter Tuning
