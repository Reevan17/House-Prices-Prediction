# 🏠 House Prices Prediction

A machine learning project based on Kaggle's **House Prices: Advanced Regression Techniques** competition.

## 📌 Project Goal

Predict house sale prices using regression models while learning the complete machine learning workflow from data exploration to model optimization.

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
* [ ] Final Submission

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

## 🛠️ Data Preprocessing Highlights

* Removed unnecessary features (`Id`)
* Checked for duplicate records
* Handled missing values using:

  * Median
  * Mode
  * Zero imputation
  * `"None"` for missing categorical features
* Applied one-hot encoding to categorical variables
* Combined training and test datasets before encoding to ensure consistent feature columns
* Split the processed dataset back into training and test sets
* Produced a clean dataset with **302 engineered features** ready for modelling

## 📈 Baseline Model

* Trained a **Linear Regression** model
* Evaluated using:

  * MAE
  * MSE
  * RMSE
  * R² Score
* Generated the first Kaggle submission
* **Kaggle Score:** **0.19446**

## ⚖️ Model Comparison

Compared multiple regression algorithms using the same train/validation split.

| Model                       |          RMSE |  R² Score |
| --------------------------- | ------------: | --------: |
| Linear Regression           |     65,389.72 |     0.443 |
| Decision Tree Regressor     |     43,357.99 |     0.755 |
| **Random Forest Regressor** | **28,713.83** | **0.893** |

### 🏆 Selected Model

* **Random Forest Regressor**
* Validation RMSE: **28,713.83**
* Kaggle Score: **0.14709**

## 🎯 Hyperparameter Tuning

Optimized the Random Forest model using **RandomizedSearchCV** with **5-fold Cross Validation**.

### Tuned Hyperparameters

* `n_estimators = 300`
* `max_depth = 20`
* `min_samples_split = 5`
* `min_samples_leaf = 1`

### Results

| Model                     | Kaggle Score |
| ------------------------- | -----------: |
| Linear Regression         |      0.19446 |
| Random Forest (Default)   |      0.14709 |
| **Random Forest (Tuned)** |  **0.14633** |

The tuned Random Forest achieved the best Kaggle score and was selected as the final model.

## 📚 Libraries Used

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

## 🚀 Upcoming Work

* Train the final model on the complete training dataset
* Generate the final Kaggle submission
* Document project conclusions and key learnings
* Finalize the repository for GitHub portfolio
