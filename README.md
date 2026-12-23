# Machine Learning Model Comparison

This Jupyter notebook compares four models on a customer churn dataset:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Decision Tree

The models are compared using Accuracy, Precision, Recall, F1-score and ROC-AUC. The notebook also has confusion matrices, cross-validation and a feature-importance plot.

## Data

The notebook uses `ChurnData.csv` from the IBM Machine Learning with Python course. It downloads the file into the `data` folder if it is not already there.

Dataset link:
https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-ML0101EN-SkillsNetwork/labs/Module%203/data/ChurnData.csv

## Run

Use Python 3.9 or newer.

Install the libraries:

```bash
pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter notebook
```

Open `Machine_Learning_Model_Comparison.ipynb` and run the cells from top to bottom.

An internet connection is needed the first time to download the dataset.

## Note

The four models are all tested on the same churn dataset so their results can be compared in one experiment. The project is for learning and practice.
