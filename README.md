# Customer Segmentation with K-Means Clustering

Grouped 2,627 customers into 3 clusters using K-Means to find out who spends and who doesn't.

## What I did
- Loaded and explored the data (2,627 customers, 10 columns)
- Filled missing values: number columns with the median, word columns with the most common value
- Dropped ID and turned the 6 word columns into 0/1 columns with one-hot encoding (28 columns total)
- Scaled everything with StandardScaler
- Used the elbow method to pick K=3
- Ran K-Means and described each cluster

## What I found
- **Cluster 0 — The Spenders (1,127 customers, avg age 54):** 55% average spenders, 34% high spenders. The only group that spends.
- **Cluster 1 — Low Spenders (819 customers, avg age 43):** most work experience, smallest families, 100% low spenders.
- **Cluster 2 — Low Spenders (681 customers, avg age 28):** biggest families (avg 3.6), 100% low spenders.

## Files
- `clustering.ipynb` — the full notebook, step by step
- `Test.csv` — the dataset

## Tools
Python, pandas, scikit-learn (K-Means, StandardScaler)
