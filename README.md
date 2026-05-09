# Prediction of rain using Linear Regression, Logistic Regression, K-Nearest Neighbor Classification and Decision Tree Classification

## Description

This program predicts whether it will rain tomorrow in various locations across Australia using machine learning classification and regression models. It covers data loading, preprocessing, model training (Linear Regression for a 'regression' approach and Logistic Regression, K-Nearest Neighbors, Decision Tree for classification), and model evaluation.

## Data Source

The dataset used in this project is the Australian Weather Dataset, available on Kaggle:

*   **Source:** [Kaggle - Weather Dataset Rattle Package](https://www.kaggle.com/datasets/jsphyg/weather-dataset-rattle-package)

## Data Preprocessing

The preprocessing steps include:

*   **Missing Value Handling:** Rows with missing values (NaN) are dropped to ensure data quality.
*   **Feature Selection:** A set of features for prediction are selected.
*   **Categorical Feature Encoding:** Categorical features like 'Location', 'WindGustDir', 'WindDir9am', 'WindDir3pm', and 'RainToday' are converted into numerical representations using `LabelEncoder`.
*   **Numerical Feature Scaling:** Numerical features are scaled using `StandardScaler` to normalize their ranges.
*   **Target Variable Encoding:** The target variable 'RainTomorrow' is also encoded using `LabelEncoder`.

## Models Used

### Regression Model (for 'RainTomorrow' as a continuous prediction)

*   **Linear Regression:** A basic regression model to predict a numerical 'RainTomorrow' value which shows the likelihood of rain.

### Classification Models (for 'RainTomorrow' as a binary prediction - Yes/No)

*   **Logistic Regression:** A classification algorithm for binary classification.
*   **K-Nearest Neighbors (KNN) Classifier:** An algorithm that classifies by finding k closest neighbors.
*   **Decision Tree Classifier:** A tree-based model with leaf nodes representing Yes/No in this case.

## Evaluation Metrics

### For Regression Model

*   **R2 Score (R-squared):** Measures how well the regression line fits the data points. A higher R2 score, closer to 1, indicates a better fit.

### For Classification Models

*   **Precision:** The ratio of correctly predicted positive observations to the total predicted positive observations. High precision relates to a low false positive rate.
*   **Recall:** The ratio of correctly predicted positive observations to all observations. High recall relates to a low false negative rate.
*   **F1 Score:** The weighted average of Precision and Recall. It tries to find the balance between precision and recall, often used when class distribution is uneven.

## Results

### Linear Regression Model
-   **R2 Score:** 0.367

### Classification Models (Predicting RainTomorrow)

#### Logistic Regression:
-   Precision: 0.732
-   Recall: 0.540
-   F1 Score: 0.621

#### K-Nearest Neighbors (KNN):
-   Precision: 0.690
-   Recall: 0.529
-   F1 Score: 0.599

#### Decision Tree:
-   Precision: 0.657
-   Recall: 0.525
-   F1 Score: 0.584
