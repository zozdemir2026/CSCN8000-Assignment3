# CSCN8000 – Assignment 3

**Course:** Artificial Intelligence Algorithms and Mathematics  
**Author:** Zeynep Ozdemir

## Overview

This assignment explores data preprocessing, supervised machine learning, association rule mining and unsupervised clustering using Python and Jupyter Notebook. It is divided into two parts covering six questions.

## Part A – Classification and Association Rule Mining

| Question | Description |
| --- | --- |
| 1 | Inspect the Heart Disease dataset, check missing values and duplicates, remove outliers using the Interquartile Range (IQR) method and visualize distributions with boxplots. |
| 2 | Convert categorical features into numerical values using one-hot encoding. |
| 3 | Evaluate standalone Logistic Regression and Random Forest models and their bagging versions using stratified 5-fold cross-validation. Compare mean accuracies. |
| 4 | Apply the Apriori algorithm, generate association rules and display the top 10 rules ranked by lift, including LHS, RHS, support and confidence. |

### Classification Results

The Heart Disease dataset was reduced from 918 to 702 records after IQR outlier removal. One-hot encoding increased the number of columns from 12 to 21, including the target variable.

| Model | Mean cross-validation accuracy |
| --- | ---: |
| Logistic Regression | 85.32% |
| Random Forest | **85.89%** |
| Bagging Logistic Regression | 85.61% |
| Bagging Random Forest | 85.75% |

Standalone Random Forest achieved the highest mean accuracy in this experiment. Bagging slightly improved Logistic Regression but did not improve Random Forest.

### Apriori Results

- Transactions: 2,000
- Unique items: 30
- Minimum support: 0.01
- Minimum confidence: 0.30
- Frequent itemsets: 1,237
- Association rules: 434

The strongest rule was **{bread, green grapes} → {butter}**, with 1.55% support, 40.79% confidence and a lift of approximately 2.28.

## Part B – Clustering

The Iris dataset contains 150 flowers. Only petal length and petal width are used for clustering.

| Question | Description |
| --- | --- |
| 5 | Apply the elbow method using WCSS, select three clusters, perform K-Means clustering and visualize clusters and centroids. |
| 6 | Create a dendrogram using Ward's linkage, perform Agglomerative Clustering with three clusters and visualize the results. |

### Clustering Results

| Cluster | K-Means | Agglomerative Clustering |
| --- | ---: | ---: |
| 0 | 48 | 54 |
| 1 | 50 | 50 |
| 2 | 52 | 46 |
| **Total** | **150** | **150** |

Both methods produced three groups based on petal measurements. The smaller-petal group was clearly separated, while the medium- and larger-petal groups were closer together.

## Datasets

- **Heart Disease:** `heart.csv` — [Heart Failure Prediction Dataset on Kaggle](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction)
- **Apriori:** `apriori_dataset.csv` — provided in the course resources.
- **Iris:** loaded directly using `sklearn.datasets.load_iris()`.

## Technologies and Libraries

- Python 3 and Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- SciPy
- MLxtend

## How to Run

Install the required libraries:

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn scipy mlxtend
```

The notebook reads the CSV files using `../data/heart.csv` and `../data/apriori_dataset.csv`. Use a directory layout like the following, or adjust those paths to match your repository:

```text
repository/
├── README.md
├── data/
│   ├── heart.csv
│   └── apriori_dataset.csv
└── notebooks/
    └── Zeynep_Ozdemir_Assignment_3.ipynb
```

1. Place both CSV datasets in the `data` directory.
2. Open the assignment notebook in Jupyter Notebook.
3. Restart the kernel and run all cells in order.
4. Review the outputs, visualizations and interpretations.

To generate an HTML version, run the following from the notebook directory (using the actual notebook filename):

```bash
jupyter nbconvert --to html Zeynep_Ozdemir_Assignment_3.ipynb
```

## Conclusion

In this assignment, I learned how different supervised and
unsupervised machine learning algorithms work.

I understood that the main purpose of data cleaning,
preprocessing and model comparison is to prepare quality
data and find the most suitable model for our problem.

I also learned that increasing model complexity does not
always provide better results. Machine learning helps us
make predictions, discover patterns and group similar data
to support decision-making.