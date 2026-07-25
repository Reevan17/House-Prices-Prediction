# 🏠 House Prices Prediction

A machine learning project based on Kaggle's **House Prices: Advanced Regression Techniques** competition.

## 📌 Project Goal

Predict house sale prices using regression models while learning the complete machine learning workflow from data exploration to model optimization.

## 🏆 Final Results

| Metric                  |                         Value |
| ----------------------- | ----------------------------: |
| **Best Model**          | Tuned Random Forest Regressor |
| **Engineered Features** |                           302 |
| **Public Kaggle Score** |                   **0.14633** |

---

## 📂 Project Structure

* `01_EDA.ipynb` – Exploratory Data Analysis
* `02_Data_Preprocessing.ipynb` – Data Cleaning & Feature Engineering
* `03_Baseline_Model.ipynb` – Baseline Regression Model
* `04_Model_Comparison.ipynb` – Comparing Multiple Regression Models
* `05_Hyperparameter_Tuning.ipynb` – Model Optimization
* `06_Final_Submission.ipynb` – Final Kaggle Submission

## ✅ Progress

* [x] Exploratory Data Analysis
* [x] Data Preprocessing
* [x] Baseline Model
* [x] Model Comparison
* [x] Hyperparameter Tuning
* [x] Final Submission

---

## 📊 Exploratory Data Analysis Highlights

* Explored dataset structure
* Investigated missing values
* Analyzed numerical and categorical features
* Studied feature correlations
* Visualized the target variable distribution
* Identified key predictors including:

  * OverallQual
  * GrLivArea
  * GarageCars
* Investigated outliers and neighbourhood effects

---

## 🛠️ Data Preprocessing Highlights

* Removed unnecessary feature (`Id`)
* Checked for duplicate records
* Handled missing values using:

  * Median imputation
  * Mode imputation
  * Zero imputation
  * `"None"` for missing categorical values
* Applied one-hot encoding to categorical variables
* Combined training and test datasets before encoding to ensure consistent feature columns
* Split the processed dataset back into training and test sets
* Produced a clean dataset with **302 engineered features**

---

## 📈 Baseline Model

* Trained a **Linear Regression** model
* Evaluated using:

  * MAE
  * MSE
  * RMSE
  * R² Score
* Generated the first Kaggle submission

**Baseline Kaggle Score:** **0.19446**

---

## ⚖️ Model Comparison

Compared multiple regression models using the same train/validation split.

| Model                       |          RMSE |  R² Score |
| --------------------------- | ------------: | --------: |
| Linear Regression           |     65,389.72 |     0.443 |
| Decision Tree Regressor     |     43,357.99 |     0.755 |
| **Random Forest Regressor** | **28,713.83** | **0.893** |

The Random Forest Regressor achieved the best validation performance and was selected for further optimisation.

---

## 🎯 Hyperparameter Tuning

Optimised the Random Forest model using **RandomizedSearchCV** with **5-fold Cross Validation**.

### Best Hyperparameters

* `n_estimators = 300`
* `max_depth = 20`
* `min_samples_split = 5`
* `min_samples_leaf = 1`

### Kaggle Results

| Model                     | Public Kaggle Score |
| ------------------------- | ------------------: |
| Linear Regression         |             0.19446 |
| Random Forest (Default)   |             0.14709 |
| **Random Forest (Tuned)** |         **0.14633** |

The tuned Random Forest achieved the best Kaggle score and was selected as the final model.

---

## 📚 Libraries Used

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 🎉 Project Outcome

This project demonstrates a complete end-to-end machine learning workflow for a regression problem.

Throughout the project, I learned how to:

* Perform exploratory data analysis (EDA)
* Clean and preprocess real-world datasets
* Handle missing values appropriately
* Engineer and encode features
* Build and evaluate regression models
* Compare multiple machine learning algorithms
* Optimise models using hyperparameter tuning
* Apply cross-validation
* Generate Kaggle competition submissions
* Track and manage the project using Git and GitHub

The final tuned Random Forest model improved the Kaggle public score from **0.19446** (Linear Regression baseline) to **0.14633**, demonstrating the impact of model selection and hyperparameter optimisation.
