# Sleep Health and Lifestyle Analysis

**Author:** Yogendra Prasad Luitel\
**Project Type:** Exploratory Data Analysis and Machine Learning --
Regression\
**Dataset Source:** Kaggle

## 1. Project Overview

This project explores a Sleep Health and Lifestyle dataset downloaded
from Kaggle and develops machine learning regression models to predict
**Quality of Sleep**.

The project covers data inspection, cleaning, exploratory data analysis
(EDA), preprocessing, model training, model comparison,
cross-validation, final evaluation, and feature-importance analysis.

The selected model is the **Extra Trees Regressor**.

## 2. Author

**Yogendra Prasad Luitel**

-   M.Ed. (2021), Sukuna Multiple College, Sundarharaincha, Morang
-   B.Ed. (2016), Edenburgh College, Biratnagar, Morang
-   Professional background: Teaching

## 3. Project Objectives

-   Inspect and clean the dataset.
-   Explore patterns in sleep and lifestyle variables.
-   Examine relationships between lifestyle factors and sleep quality.
-   Prepare numerical and categorical features for machine learning.
-   Train and compare regression algorithms.
-   Evaluate model performance using MAE, RMSE, and R².
-   Identify the features that contribute most to model predictions.

## 4. Dataset Description

The dataset contains **374 observations**.

### Target Variable

-   `Quality of Sleep`

### Input Features

-   `Gender`
-   `Age`
-   `Occupation`
-   `Sleep Duration`
-   `Physical Activity Level`
-   `Stress Level`
-   `BMI Category`
-   `Systolic BP`
-   `Diastolic BP`

`Person ID` was excluded from model training because it is an
identifier.

### Data Preparation

-   Checked missing values and duplicate records.
-   Standardized `Normal Weight` to `Normal` in `BMI Category`.
-   Split the original `Blood Pressure` field into `Systolic BP` and
    `Diastolic BP`.
-   Checked numerical variables for outliers using the IQR method.
-   No IQR outliers were detected in the numerical features checked.
-   Split the data into training and testing sets using an 80:20 ratio
    (`random_state=42`).
-   Used `StandardScaler` for numerical features and `OneHotEncoder` for
    categorical features through a `ColumnTransformer` and `Pipeline`.

## 5. Exploratory Data Analysis

The project includes:

-   Dataset inspection and descriptive statistics
-   Histograms and box plots
-   Categorical count plots
-   Correlation heatmap
-   Scatter plots

Important observed correlations:

-   Sleep Duration and Quality of Sleep: approximately **+0.88**
-   Stress Level and Quality of Sleep: approximately **-0.90**
-   Stress Level and Sleep Duration: approximately **-0.81**

These correlations show associations in this dataset; they do not
establish cause and effect.

## 6. Machine Learning Models

Nine regression algorithms were trained and compared:

1.  Linear Regression
2.  Ridge Regression
3.  Lasso Regression
4.  Decision Tree Regressor
5.  Random Forest Regressor
6.  Extra Trees Regressor
7.  Gradient Boosting Regressor
8.  Support Vector Regressor (SVR)
9.  K-Nearest Neighbors Regressor

### Evaluation Metrics

-   **MAE:** Mean Absolute Error --- lower is better.
-   **RMSE:** Root Mean Squared Error --- lower is better.
-   **R² Score:** Coefficient of determination --- higher is generally
    better.

## 7. Model Comparison

Test-set results:

  Model                           MAE     RMSE   R² Score
  -------------------------- -------- -------- ----------
  Decision Tree                0.0267   0.1633     0.9823
  Random Forest                0.0480   0.1683     0.9812
  Extra Trees                  0.0319   0.1761     0.9794
  Gradient Boosting            0.0486   0.1863     0.9770
  Ridge Regression             0.1252   0.2107     0.9706
  Linear Regression            0.1152   0.2113     0.9704
  K-Nearest Neighbors          0.0613   0.2129     0.9700
  Support Vector Regressor     0.1247   0.2779     0.9488
  Lasso Regression             1.0398   1.2021     0.0422

## 8. Cross-Validation

Five-fold cross-validation was performed on the training data for the
three leading tree-based models.

  Model             Mean Cross-Validation R²
  --------------- --------------------------
  Extra Trees                     **0.9598**
  Random Forest                       0.9586
  Decision Tree                       0.9365

Extra Trees achieved the highest mean cross-validation R² among these
three models and was selected as the final model. Decision Tree had the
highest single test-set R², so model selection considered
cross-validation as well as test performance.

## 9. Final Model Performance

**Selected Model: Extra Trees Regressor**

  Metric                     Score
  ------------------- ------------
  MAE                       0.0319
  RMSE                      0.1761
  Test R² Score         **0.9794**
  Mean 5-Fold CV R²     **0.9598**

The test R² indicates that the model explained approximately 97.94% of
the variation in Quality of Sleep on this particular test split. Results
on new data may differ.

## 10. Feature Importance

The top reported feature-importance values were:

  Feature                     Importance
  ------------------------- ------------
  Stress Level                    0.5659
  Sleep Duration                  0.2840
  Age                             0.0232
  BMI Category_Normal             0.0209
  Occupation_Doctor               0.0208
  Occupation_Accountant           0.0174
  Physical Activity Level         0.0131
  Occupation_Scientist            0.0105
  Occupation_Teacher              0.0068
  Diastolic BP                    0.0066

Stress Level and Sleep Duration together account for approximately
**84.99%** of the model's reported feature importance. Feature
importance describes how the fitted model uses input features; it does
not prove causation.

## 11. Visualizations

The notebook contains visualizations such as:

-   Histograms
-   Box plots
-   Categorical count plots
-   Correlation heatmap
-   Scatter plots
-   Actual vs. Predicted plot
-   Residual plot
-   Top 10 Feature Importance plot

## 12. Tools and Libraries

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Scikit-learn
-   Jupyter Notebook

## 13. How to Run the Project

1.  Clone or download this repository.

2.  Open the project folder in VS Code or Jupyter Notebook.

3.  Install the required libraries:

    ``` bash
    pip install pandas numpy matplotlib seaborn scikit-learn jupyter
    ```

4.  Open the `.ipynb` notebook.

5.  Make sure the dataset CSV file is in the path used by the notebook,
    or update the file path.

6.  Run the notebook cells from top to bottom.

## 14. Suggested Repository Structure

``` text
Sleep-Health-and-Lifestyle-Analysis/
│
├── README.md
├── sleep_health_analysis.ipynb
├── sleep_health.csv
└── requirements.txt
```

Use the actual notebook and dataset filenames in your repository.
Include the dataset only if its Kaggle licence and sharing terms permit
redistribution. Otherwise, provide the Kaggle dataset page as the source
and explain how to obtain it.

## 15. Limitations

-   The dataset contains 374 observations, so results may not generalize
    to all populations.
-   Cross-validation was performed for the three leading tree-based
    models, not all nine models.
-   The reported test results come from one train-test split.
-   `Quality of Sleep` is a discrete score. Ordinal or classification
    approaches could also be explored depending on the research
    objective.
-   Correlation and feature importance do not establish causal
    relationships.
-   Independent validation on additional data is recommended.

## 16. Conclusion

Nine regression algorithms were compared to predict Quality of Sleep.
Extra Trees Regressor was selected based on its highest mean five-fold
cross-validation R² score among the three leading tree-based models
(0.9598). On the test set, it achieved an R² score of 0.9794, MAE of
0.0319, and RMSE of 0.1761.

Stress Level and Sleep Duration were the most influential features in
the model's predictions, together accounting for approximately 84.99% of
total feature importance. The results are promising for this dataset,
but further validation using independent data is recommended.

------------------------------------------------------------------------

**Disclaimer:** This project is for educational and analytical purposes
only. It is not a medical diagnostic tool.

**Dataset citation:** Kaggle --- Sleep Health and Lifestyle dataset. Add
the exact Kaggle dataset URL and uploader details before publishing this
repository.
