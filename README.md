# 🚗 Ford Car Price Prediction using Machine Learning

## 📌 Project Overview

This project aims to predict the selling price of used Ford cars using Machine Learning regression algorithms.

The model learns patterns from historical car data and predicts prices based on features such as manufacturing year, mileage, tax, fuel type, transmission, engine size, and other attributes.

The primary objective was to understand and implement an end-to-end supervised Machine Learning workflow.

## 🎯 Objectives

- Understand and explore the dataset.
- Perform data cleaning and preprocessing.
- Analyze relationships between features and car prices.
- Train and evaluate multiple regression algorithms.
- Apply Cross-Validation.
- Optimize model hyperparameters using GridSearchCV.
- Evaluate the final model using regression metrics.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| NumPy | Numerical operations |
| Pandas | Data manipulation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning |
| Joblib | Model saving and loading |
| Jupyter Notebook | Development environment |

## 📂 Project Workflow

### 1. Data Understanding and EDA
- Inspected dataset structure and data types.
- Analyzed statistical summaries.
- Checked missing values and duplicates.
- Studied feature distributions and relationships.
- Visualized important patterns using Matplotlib and Seaborn.

### 2. Data Preprocessing
- Handled data quality issues.
- Applied One-Hot Encoding to categorical features.
- Applied feature scaling.
- Split the dataset into training and testing sets.

### 3. Model Training

Trained and compared the following regression algorithms:

- Linear Regression
- Ridge Regression
- Lasso Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor

### 4. Model Evaluation

Evaluated models using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

### 5. Cross-Validation

Used K-Fold Cross-Validation with 5 splits to evaluate model consistency and compare performance across different training and validation folds.

### 6. Hyperparameter Tuning

Applied:
- RandomizedSearchCV
- GridSearchCV

GridSearchCV was used to search for a better combination of Random Forest hyperparameters.

### 7. Model Analysis

- Actual vs Predicted Price visualization
- Residual analysis
- Residual distribution
- Feature importance analysis

## 📊 Model Performance

### Final Model: Random Forest Regressor

| Metric | Score |
|---|---:|
| MAE | 833.52 |
| MSE | 1,426,187.22 |
| RMSE | 1,194.23 |
| R² Score | 0.9364 |

The tuned Random Forest achieved an R² score of approximately **93.64%** on the test dataset.

### Model Comparison

| Model | Cross-Validation Mean R² |
|---|---:|
| Linear Regression | 0.8372 |
| Ridge Regression | 0.8372 |
| Lasso Regression | 0.8373 |
| Decision Tree | 0.8817 |
| Random Forest | 0.9229 |
| Gradient Boosting | 0.9073 |

*Note: The model comparison table shows the original models' 5-fold cross-validation scores. The final Random Forest was subsequently tuned using GridSearchCV.*

## ⚙️ Best Random Forest Parameters

```python
{
    'model__max_depth': 20,
    'model__max_features': 'sqrt',
    'model__min_samples_leaf': 1,
    'model__min_samples_split': 5,
    'model__n_estimators': 200
}
```

## 💾 Saving and Loading the Model

The trained model was saved using Joblib.

```python
import joblib

# Save model
joblib.dump(best_rf_grid, "ford_random_forest.pkl")

# Load model
loaded_model = joblib.load("ford_random_forest.pkl")
```

## 🚀 How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/SyedNaveedAhmed/ford-car-price-prediction.git
```

### 2. Navigate to the project directory

```bash
cd Ford-Car-Price-Prediction
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the environment

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn joblib jupyter
```

### 6. Run Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and execute the cells.

## 📚 Key Learnings

Through this project, I gained practical experience in:

- Understanding and preparing real-world datasets.
- Exploratory Data Analysis.
- Feature encoding and scaling.
- Training multiple regression algorithms.
- Understanding Cross-Validation.
- Hyperparameter optimization.
- Evaluating regression models.
- Analyzing model errors and feature importance.
- Saving and loading trained Machine Learning models.

## 🔮 Future Improvements

- Build a prediction interface using Streamlit or FastAPI.
- Experiment with additional regression algorithms.
- Improve feature engineering.
- Deploy the model as a web application.
- Evaluate performance on unseen real-world car listings.

## 👨‍💻 Author

**Syed Naveed Ahmed**

B.Tech Computer Science and Engineering

Interested in Machine Learning, Deep Learning, and Artificial Intelligence.

---

*This project was developed as part of my journey toward learning and building practical Machine Learning applications.*
