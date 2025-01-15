# AttritionGuard 🛡️

A machine learning project for predicting employee attrition using Decision Tree classification. This tool helps organizations identify employees at risk of leaving and understand the key factors driving turnover.

## 📋 Project Overview

AttritionGuard analyzes employee data across 35 different features including demographics, job satisfaction, compensation, and work-life balance to predict whether an employee is likely to leave the organization. The model achieves 85% accuracy in identifying attrition patterns.

## 🎯 Key Features

- **Predictive Modeling**: Decision Tree classifier for binary attrition prediction
- **Data Visualization**: Comprehensive EDA with distribution plots and correlation analysis
- **Feature Engineering**: Automated preprocessing with one-hot encoding and MinMax scaling
- **Interpretability**: SHAP values for understanding feature importance
- **Imbalanced Data Handling**: Built-in support for handling class imbalance

## 📊 Dataset

The dataset contains 1,470 employee records with 35 features:

### Categorical Features
- BusinessTravel, Department, EducationField
- Gender, JobRole, MaritalStatus, OverTime

### Numerical Features
- Age, DailyRate, DistanceFromHome, Education
- JobSatisfaction, MonthlyIncome, YearsAtCompany
- And 20+ additional work-related metrics

### Target Variable
- **Attrition**: Binary classification (Yes/No)

## 🔍 Key Insights

From the exploratory data analysis:

1. **Travel Impact**: Employees who travel frequently have higher attrition rates
2. **Job Satisfaction**: Lower satisfaction correlates with increased turnover
3. **Distance Factor**: 39% of employees who left lived more than 10 miles from work
4. **Age Distribution**: Attrition patterns vary significantly across age groups

## 🛠️ Technologies Used

- **Python 3.x**
- **pandas** - Data manipulation and analysis
- **numpy** - Numerical computing
- **scikit-learn** - Machine learning algorithms and preprocessing
- **matplotlib & seaborn** - Data visualization
- **imbalanced-learn** - Handling imbalanced datasets
- **SHAP** - Model interpretability

## 📁 Project Structure

```
ML Project/
│
├── Model (project).ipynb    # Main Jupyter notebook with full analysis
├── README.md                # Project documentation
└── THEDATA/                 # Data directory (not included)
    ├── employee_attrition_train.csv
    └── employee_attrition_test.csv
```

## 🚀 Getting Started

### Prerequisites

Install the required packages:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn imbalanced-learn shap
```

### Running the Project

1. Clone or download this repository
2. Ensure your data files are in the correct path or update the paths in the notebook
3. Open `Model (project).ipynb` in Jupyter Notebook or JupyterLab
4. Run all cells sequentially

```bash
jupyter notebook "Model (project).ipynb"
```

## 📈 Model Performance

- **Accuracy**: 85%
- **Precision (No Attrition)**: 91%
- **Recall (No Attrition)**: 92%
- **F1-Score (No Attrition)**: 91%

### Confusion Matrix Results
- True Negatives: 240
- False Positives: 21
- False Negatives: 23
- True Positives: 10

## 🔧 Data Preprocessing Pipeline

1. **Data Cleaning**
   - Removed single-value columns (StandardHours, EmployeeCount, Over18)
   - Dropped EmployeeNumber (non-predictive identifier)

2. **Feature Engineering**
   - One-hot encoding for categorical variables
   - MinMax scaling for numerical features
   - Missing value imputation using mean strategy

3. **Train-Test Split**
   - 80% training, 20% testing
   - Random state: 42 for reproducibility

## 📊 Feature Importance

The SHAP analysis reveals the most influential features for predicting attrition:
- Monthly Income
- Overtime status
- Years at Company
- Job Satisfaction
- Distance from Home

## 🎓 Use Cases

- **HR Analytics**: Identify high-risk employees for retention programs
- **Workforce Planning**: Predict future staffing needs
- **Policy Optimization**: Understand which factors most impact retention
- **Cost Reduction**: Reduce recruitment and training costs

## 🔮 Future Improvements

- [ ] Implement additional algorithms (Random Forest, XGBoost, Neural Networks)
- [ ] Hyperparameter tuning with GridSearchCV
- [ ] Handle class imbalance with SMOTE or other techniques
- [ ] Create a web dashboard for real-time predictions
- [ ] Add cross-validation for more robust evaluation
- [ ] Feature selection to reduce dimensionality

## 📝 Notes

- The model currently handles missing values through mean imputation
- Class imbalance exists (more "No" attrition cases than "Yes")
- Consider ensemble methods for improved performance

## 👤 Author

ML Project - Academic Study Project

## 📄 License

This project is created for educational purposes.

---

**Note**: Update the data file paths in the notebook to match your local directory structure before running.
