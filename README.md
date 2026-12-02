    # Chronic Kidney Disease (CKD) Prediction

A Python-based academic/portfolio project exploring data analysis and
machine-learning approaches for Chronic Kidney Disease (CKD)
classification using patient health-related attributes.

> **Disclaimer:** This is an educational project, not a clinically
> validated diagnostic tool. Predictions must not be used to make
> medical decisions.

## Project objectives

-   Explore and understand the CKD dataset.
-   Clean and preprocess the data.
-   Perform exploratory data analysis (EDA).
-   Explore dimensionality reduction with Principal Component Analysis
    (PCA).
-   Implement and compare classification algorithms.

## Tools and libraries

-   Python
-   Pandas and NumPy
-   Scikit-learn
-   Matplotlib, Seaborn and Plotly

## Algorithms and techniques explored

### Classification

-   Logistic Regression
-   Random Forest
-   Support Vector Classifier (SVC)
-   K-Nearest Neighbors (KNN)

### Dimensionality reduction

-   Principal Component Analysis (PCA)

PCA is a dimensionality-reduction technique, not a classification
algorithm.

## Repository structure

``` text
Chronic-Kidney-Disease-Prediction/
├── copy_of_kidney_diseade_eda.py
├── kidneygui(2).py              # Optional GUI script
├── kidneyguiold(1).py           # Optional older GUI script
├── kidney_disease.csv           # Include only if redistribution is permitted
├── requirements.txt
└── README.md
```

Adjust filenames in this tree to match the files you actually upload.

## Setup

1.  Clone this repository:

    ``` bash
    git clone <YOUR_GITHUB_REPOSITORY_URL>
    cd Chronic-Kidney-Disease-Prediction
    ```

2.  Create and activate a virtual environment (recommended):

    ``` bash
    python -m venv .venv
    ```

    Windows:

    ``` bash
    .venv\Scripts\activate
    ```

3.  Install dependencies:

    ``` bash
    pip install -r requirements.txt
    ```

4.  Place the dataset in the project folder and update the CSV path in
    the Python script if needed.

5.  Run the analysis script:

    ``` bash
    python copy_of_kidney_diseade_eda.py
    ```

## Evaluation

The source code includes evaluation measures such as accuracy,
precision, recall, F1-score and a confusion matrix. Verify the
data-splitting and preprocessing pipeline before reporting any model
scores.

## Important validation note

Review the code before relying on its results: - Remove the target
column (`classification`) from the input features before training. - Fit
preprocessing steps only on the training data, then transform the test
data. - Ensure the transformed test matrix is used for KNN prediction. -
Avoid duplicating the full dataset before splitting into training and
test sets. - Re-run evaluation after correcting these issues.

## Dataset and attribution

Add the original dataset source, licence and attribution here. Do not
upload a dataset unless its licence or source terms permit
redistribution. If redistribution is not permitted, provide instructions
for obtaining it instead.

## Security

Do not commit passwords, email app passwords, API keys, personal data or
other secrets. Remove any hardcoded credentials from the GUI scripts and
rotate credentials that may already have been exposed.

## Author

Add your name and contact or GitHub profile here if you want to make the
repository identifiable.
