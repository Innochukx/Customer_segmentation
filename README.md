# Customer Segmentation

Clustering assignment — I grouped 2,627 customers with K-Means to find who they are and how they spend.

## Dataset

`Test.csv` — 2,627 customers, 10 columns: Age, Gender, Work_Experience, Family_Size, Ever_Married, Graduated, Profession, Spending_Score, Var_1, and ID.

## What I did

1. Loaded the data and checked it (2,627 rows, 10 columns).
2. Filled the empty cells: number columns with the median, word columns with the most common value.
3. Dropped ID and turned the six word columns into 0/1 columns (28 columns total).
4. Scaled everything with StandardScaler.
5. Used the elbow method to pick K=3.
6. Ran K-Means with 3 groups and described each one.

## What I found

| Cluster | Customers | Avg age | Work experience | Family size | Spending |
| --- | --- | --- | --- | --- | --- |
| 0 — The Spenders | 1,127 | 53.9 | 1.9 | 2.9 | 10% Low, 55% Average, 34% High |
| 1 — Low Spenders | 819 | 42.7 | 3.0 | 2.0 | 100% Low |
| 2 — Low Spenders | 681 | 27.9 | 2.4 | 3.6 | 100% Low |

Cluster 0 is the only group that spends — the other two groups are 100% low spenders. Same dataset, completely different customers. That is why segmentation matters: you market to the cluster that actually buys, and build a different strategy for the ones who don't yet.

## Files

- `clustering.ipynb` — the notebook, all 8 blocks, run top to bottom
- `Test.csv` — the dataset

## How to run it

1. Put `clustering.ipynb` and `Test.csv` in the same folder.
2. Open the notebook in VS Code.
3. Run the cells top to bottom (Run All). You need pandas and scikit-learn installed.

Built with Python, pandas, and K-Means. Learning ML by building, one project at a time.
