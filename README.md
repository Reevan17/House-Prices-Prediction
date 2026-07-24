# 🏠 House Prices Prediction

A machine learning project based on Kaggle's House Prices dataset.

## 📌 Project Goal

Predict house sale prices using regression models while learning the complete machine learning workflow from data exploration to model optimization.

## 📂 Project Structure

- `01_EDA.ipynb` – Exploratory Data Analysis
- `02_Data_Preprocessing.ipynb` – Data Cleaning & Feature Engineering
- `03_Baseline_Model.ipynb` – Baseline Regression Model
- `04_Model_Comparison.ipynb` – Comparing Multiple Models
- `05_Hyperparameter_Tuning.ipynb` – Model Optimization
- `06_Final_Submission.ipynb` – Kaggle Submission

## ✅ Progress

- [x] Exploratory Data Analysis
- [x] Data Preprocessing
- [x] Baseline Model
- [ ] Model Comparison
- [ ] Hyperparameter Tuning
- [ ] Final Submission

## 📊 Exploratory Data Analysis Highlights

- Explored dataset structure
- Investigated missing values
- Analyzed numerical and categorical features
- Studied feature correlations
- Visualized the target variable distribution
- Identified important predictors such as:
  - OverallQual
  - GrLivArea
  - GarageCars
- Investigated outliers and neighborhood effects

## 🛠️ Data Preprocessing Highlights

- Removed unnecessary features (`Id`)
- Checked for duplicate records
- Handled missing values using:
  - Median
  - Mode
  - Zero imputation
  - `"None"` for missing categorical features
- Applied one-hot encoding to categorical variables
- Combined train and test datasets before encoding to maintain consistent feature columns
- Split the processed data back into training and test sets
- Produced a clean dataset with **302 engineered features** ready for modeling

## 📈 Baseline Model Results

- Trained a Linear Regression model
- Evaluated using MAE, MSE, RMSE, and R² Score
- Generated the first Kaggle submission

## 📚 Libraries Used

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn *(used from Notebook 3 onwards)*

## 🚀 Next Step

Train a baseline regression model and evaluate its performance before experimenting with more advanced algorithms.