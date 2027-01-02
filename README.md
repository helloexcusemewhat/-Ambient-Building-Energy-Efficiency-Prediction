# Ambient
## Building Energy Efficiency Prediction Using Machine Learning

---

## About
Ambient is a supervised machine learning project developed to estimate the heating and cooling loads of buildings based on their physical and architectural characteristics.

The project explores the relationship between building design parameters and energy requirements by implementing and comparing three regression algorithms. It also includes feature importance analysis, model serialization, user-input-based prediction and statistical data drift detection.

## Dataset
The project uses the Energy Efficiency Dataset from the "UCI Machine Learning Repository" (https://archive.ics.uci.edu/dataset/242/energy+efficiency), as provided in the project problem statement.

The dataset consists of 768 observations, eight input features and two target variables.

The input features are:
- X1: Relative Compactness
- X2: Surface Area
- X3: Wall Area
- X4: Roof Area
- X5: Overall Height
- X6: Orientation
- X7: Glazing Area
- X8: Glazing Area Distribution

The target variables are heating load (Y1) and cooling load (Y2), measured in kWh/m².

## Methodology
The dataset was imported and examined for missing values, duplicate records and outliers using the Interquartile Range (IQR) method. No missing values, duplicates or IQR-detected outliers were identified.

Exploratory data analysis was performed using a correlation matrix, a heatmap and distribution plots for the target variables.

The eight input features and two target variables were separated, followed by an 80:20 train-test split with a fixed random state of 42.

Three regression models were developed:
- Linear Regression
- Decision Tree Regression
- Random Forest Regression

The models were trained to predict both heating and cooling loads and evaluated using Mean Absolute Error (MAE), Root Mean Square Error (RMSE) and the R-squared (R²) score.

## Results
Random Forest Regression achieved the best performance across all six evaluation metrics.

The evaluation results are as follows:

Linear Regression
- Heating: MAE = 2.182, RMSE = 3.025, R² = 0.912
- Cooling: MAE = 2.195, RMSE = 3.145, R² = 0.893

Decision Tree Regression
- Heating: MAE = 0.400, RMSE = 0.595, R² = 0.997
- Cooling: MAE = 1.273, RMSE = 2.320, R² = 0.942

Random Forest Regression
- Heating: MAE = 0.347, RMSE = 0.497, R² = 0.998
- Cooling: MAE = 1.166, RMSE = 1.906, R² = 0.961

## Feature Importance
Feature importance was extracted from the trained Random Forest model to examine the relative contribution of each input feature to its predictions.

The three most influential features were:

- Relative Compactness (X1): 0.4694
- Overall Height (X5): 0.1991
- Surface Area (X2): 0.1434

Relative Compactness had the highest feature importance. These values represent predictive contribution and do not establish causation.

## Model Serialization and Inference
The trained Random Forest model was saved using Joblib. Model serialization allows the trained model to be stored and reused without repeating the training process.

An inference component was also implemented, allowing users to manually enter the eight building characteristics and obtain predicted heating and cooling loads from the trained model.

## Data Drift Detection
The Kolmogorov-Smirnov (KS) two-sample test was used to compare the distributions of the eight input features across the training and testing datasets.

A significance level of 0.05 was used. No statistically significant distribution differences were detected across the input features.

This analysis is limited to the two subsets of the original dataset and does not represent continuous monitoring of real-world data.

## Technologies Used
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, SciPy and Joblib.

## Running the Project
The project can be executed using Jupyter Notebook or Google Colab.

Install the required libraries:
pip install pandas numpy matplotlib seaborn scikit-learn scipy openpyxl joblib

Open "Ambient.ipynb" and execute the cells sequentially. An internet connection is required to retrieve the dataset.

## Conclusion
Ambient explores the application of supervised machine learning to building energy efficiency prediction. Through the comparison of three regression algorithms, Random Forest Regression was identified as the best-performing model for estimating heating and cooling loads.

The project brings together data analysis, regression modelling, model evaluation, feature importance, inference and statistical testing within a single machine learning workflow.

#### Project Links
- "Google Colab Notebook" (https://colab.research.google.com/drive/1x8IGar1DnnVcsVRiF6KhhSu-BtA1Lxvw?usp=sharing)
- "Watch Video" (https://drive.google.com/file/d/1WjBKLTvThLybveX7aNYiEeLyDvY3V2nM/view?usp=sharing)

---

Developed by Bhavana B Iyer
B.Tech, Computer Science Engineering (Artificial Intelligence and Data Science)
SASTRA University
