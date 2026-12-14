# Customer Segmentation with Clustering

Unsupervised segmentation of 68,300 e-commerce customers into five behavioural groups using k-means, with the number of clusters chosen by the elbow method, silhouette scores and hierarchical clustering, and the result visualised with PCA and t-SNE.

**Tools:** Python, pandas, NumPy, scikit-learn, SciPy, seaborn, Matplotlib, Jupyter

## Business problem

Knowing its customers lets a retailer market more efficiently, improve retention and allocate resources where they matter most. The aim of this project is to group an international e-commerce company's customers by how they buy, so that each segment can be targeted with the right marketing.

## Data

A transnational e-commerce data set (SAS, 2024) of 951,669 order lines from customers on five continents, covering 2012 to 2016. Each row is one product in one order.

**Preprocessing:** missing values were only in address fields (city, postal code, state/province), which don't affect the features used, so they were filled with "Unknown". The 21 duplicate rows were kept, because without product IDs they may be genuine separate items in the same order.

**Feature engineering:** order lines were aggregated into one row per customer with five features:

| Feature | What it measures |
|---|---|
| Frequency | Number of unique orders placed |
| Recency | Days since the last order (as at 31 December 2016) |
| CLV | Customer lifetime value: total spend over the period |
| Avg_Unit_Cost | Average unit cost of items bought |
| Age | Customer age in years |

## Approach

1. **EDA:** descriptive statistics, histograms, box plots and a correlation matrix. Frequency and CLV are strongly correlated (0.88), and both are right-skewed with genuine high-value outliers, so the features were standardised rather than trimmed.
2. **Choosing k:** the elbow method pointed to 4 to 6 clusters, silhouette scores peaked at **k = 5** (0.265), and a dendrogram from hierarchical clustering (Ward linkage, 30,000-customer sample) suggested 4 to 5.
3. **Segmentation:** k-means with k = 5 on the standardised features.
4. **Visualisation:** box plots of each feature by cluster, and 2D projections with PCA and t-SNE.

<p align="center">
  <img src="images/elbow_method.png" width="45%" alt="Elbow method plot of WCSS against number of clusters">
  <img src="images/silhouette_scores.png" width="45%" alt="Silhouette score for k from 2 to 10, peaking at 5">
</p>

## Results: five customer segments

| Cluster | Segment | Orders | Days since last order | CLV | Avg unit cost | Avg age |
|---|---|---|---|---|---|---|
| 2 | High-value loyal customers | 25.8 | 122 | $4,894 | $83 | 39 |
| 4 | Younger regular customers | 9.9 | 230 | $1,648 | $74 | 28 |
| 0 | Older regular customers | 8.8 | 227 | $1,412 | $71 | 60 |
| 1 | Occasional premium buyers | 4.3 | 573 | $1,586 | $180 | 45 |
| 3 | Lapsed customers | 4.0 | 1,116 | $611 | $64 | 48 |

*Cluster means.*

- **High-value loyal customers** order most often, spend the most and bought most recently: the segment to protect.
- **Younger and older regular customers** buy in almost the same way and differ mainly by age, which matters for how they are reached.
- **Occasional premium buyers** order rarely but buy the most expensive items.
- **Lapsed customers** haven't ordered in about three years on average and have the lowest value.

![Box plots of each feature by cluster](images/boxplots_by_cluster.png)

<p align="center">
  <img src="images/pca_clusters.png" width="48%" alt="Clusters plotted on the first two principal components">
  <img src="images/tsne_clusters.png" width="48%" alt="Clusters plotted on a 2D t-SNE projection">
</p>

PCA shows clusters 1, 2 and 3 as clearly separated, with clusters 0 and 4 overlapping, as expected from their similar buying behaviour. t-SNE separates the groups more clearly, with cluster 2 the most compact, supporting the five-cluster solution, though it is much slower to compute.

## Repository contents

```
├── customer_segmentation_clustering.ipynb   # Full analysis notebook with outputs
├── report/
│   └── customer_segmentation_report.pdf     # Written report for stakeholders
├── images/                                  # Charts used in this README
├── requirements.txt                         # Python packages needed to run the notebook
└── README.md
```

## How to run

The notebook loads the data directly from a URL, so no download is needed. Open it in [Google Colab](https://colab.research.google.com/) (File > Upload notebook) and run all cells, or run it locally:

```bash
pip install -r requirements.txt
jupyter notebook customer_segmentation_clustering.ipynb
```

The silhouette analysis and t-SNE run on all 68,300 customers, so expect the full notebook to take several minutes.

## About

Completed by **Sylvia Poon** as a mini-project for the University of Cambridge Data Science Career Accelerator (Course 1, Week 6). The business scenario is fictitious; the data set is real.

**Data reference:** SAS, 2024. CUSTOMERS_CLEAN [Data set]. SAS. Last revised on 15 December 2021.
