# Clustering-Assignment-
## Project Overview

This repository contains my **PW Skills Clustering Assignment** from the Data Science with GenAI / Python Machine Learning module.

The assignment focuses on **Unsupervised Machine Learning** and covers important clustering algorithms and dimensionality reduction techniques through both theoretical questions and practical implementations.

The major techniques covered in this assignment are:

* K-Means Clustering
* Hierarchical Clustering
* Agglomerative Clustering
* DBSCAN
* PCA
* t-SNE
* Silhouette Score
* Elbow Method
* Inertia
* Cluster Visualization

---

## Objectives

The main objectives of this assignment are:

* Understand the concept of Unsupervised Learning.
* Understand how K-Means clustering works.
* Implement K-Means on different datasets.
* Understand Hierarchical Clustering.
* Implement Agglomerative Clustering.
* Understand dendrograms and linkage criteria.
* Implement DBSCAN clustering.
* Identify noise and outliers using DBSCAN.
* Understand the importance of feature scaling.
* Determine the optimal number of clusters.
* Use the Elbow Method.
* Evaluate clustering using Silhouette Score.
* Apply PCA for dimensionality reduction.
* Apply t-SNE for visualization.
* Compare different clustering algorithms.
* Visualize clustering results.

---

## Assignment Structure

### Part A — Theoretical Questions

The notebook contains **20 theoretical questions (Q1–Q20)** covering:

1. Unsupervised Learning
2. K-Means Clustering
3. Dendrogram in Hierarchical Clustering
4. K-Means vs Hierarchical Clustering
5. DBSCAN vs K-Means
6. Silhouette Score
7. Limitations of Hierarchical Clustering
8. Feature Scaling in K-Means
9. Noise Detection in DBSCAN
10. Inertia in K-Means
11. Elbow Method
12. Density in DBSCAN
13. Hierarchical Clustering with Categorical Data
14. Negative Silhouette Score
15. Linkage Criteria
16. K-Means with Different Cluster Sizes/Densities
17. DBSCAN Parameters
18. K-Means++ Initialization
19. Agglomerative Clustering
20. Silhouette Score vs Inertia

---

## Part B — Practical Implementation

The notebook contains **28 practical questions (Q21–Q48)**.

### K-Means Clustering

* K-Means with synthetic `make_blobs` data
* K-Means on Wine dataset
* K-Means on Breast Cancer dataset
* K-Means on Digits dataset
* K-Means on overlapping clusters
* K-Means cluster center visualization
* K-Means with different values of K
* K-Means with PCA
* K-Means with t-SNE
* K-Means evaluation using Silhouette Score
* K-Means evaluation using Inertia

### Hierarchical / Agglomerative Clustering

* Agglomerative Clustering on Iris dataset
* Dendrogram visualization
* Average linkage
* Complete linkage
* Single linkage
* Agglomerative Clustering on synthetic datasets
* Agglomerative Clustering on Breast Cancer dataset
* Agglomerative Clustering on Digits dataset
* Agglomerative Clustering after dimensionality reduction

### DBSCAN

* DBSCAN on `make_moons`
* DBSCAN on `make_circles`
* DBSCAN on Wine dataset
* DBSCAN on Iris dataset
* DBSCAN on noisy blobs
* Detection of noise/outlier points
* Clustering datasets with varying densities

### Dimensionality Reduction

* PCA on Digits dataset
* PCA on Breast Cancer dataset
* PCA visualization
* t-SNE on Digits dataset
* t-SNE visualization before clustering

### Clustering Evaluation

* Silhouette Score
* Silhouette Coefficient
* Elbow Method
* Inertia
* Cluster size/count
* Noise point count

---

## Technologies Used

### Programming Language

**Python 3**

### Libraries

```text
NumPy
Pandas
Matplotlib
Seaborn
Scikit-learn
```

### Machine Learning Techniques

```text
K-Means Clustering
Agglomerative Clustering
Hierarchical Clustering
DBSCAN
PCA
t-SNE
Silhouette Score
Elbow Method
```

---

## Datasets Used

The assignment uses both synthetic and real-world datasets.

### Synthetic Datasets

Generated using Scikit-learn:

* `make_blobs`
* `make_moons`
* `make_circles`

### Real-World Datasets

* Iris Dataset
* Wine Dataset
* Breast Cancer Dataset
* Digits Dataset

These datasets are primarily loaded from `sklearn.datasets`.

---

## Clustering Algorithms

### 1. K-Means Clustering

K-Means divides the dataset into a predefined number of clusters.

The algorithm works by:

```text
Select K
   ↓
Initialize Centroids
   ↓
Assign Data Points
   ↓
Update Centroids
   ↓
Repeat Until Convergence
```

---

### 2. Hierarchical Clustering

Hierarchical clustering creates a hierarchy of clusters.

The assignment explores **Agglomerative Clustering**, which starts with each observation as an individual cluster and progressively merges clusters.

---

### 3. DBSCAN

DBSCAN is a density-based clustering algorithm.

It can:

* Discover clusters automatically.
* Identify noise points.
* Handle arbitrarily shaped clusters.
* Work without specifying the number of clusters beforehand.

Important parameters include:

```text
eps
min_samples
```

---

## Dimensionality Reduction

### PCA

**Principal Component Analysis (PCA)** is used to reduce the number of dimensions while preserving as much important information as possible.

PCA is applied in the assignment to datasets such as:

* Digits
* Breast Cancer

---

### t-SNE

**t-SNE** is a nonlinear dimensionality reduction technique mainly used for visualizing high-dimensional data in lower dimensions.

The assignment uses t-SNE with the **Digits dataset** before applying clustering algorithms.

---

## Clustering Evaluation

Several techniques are used to evaluate clustering performance.

### Silhouette Score

Silhouette Score measures how well a data point fits within its assigned cluster compared with neighboring clusters.

A higher score generally indicates better-defined clusters.

---

### Inertia

Inertia measures the sum of squared distances between observations and their assigned cluster centers.

It is commonly used with the **Elbow Method** to help select an appropriate number of clusters.

---

### Elbow Method

The Elbow Method evaluates different values of K and plots the corresponding inertia.

The point where the decrease in inertia begins to slow down can provide an indication of a suitable number of clusters.

---

## Machine Learning Workflow

```text
Dataset
   ↓
Data Exploration
   ↓
Data Preprocessing
   ↓
Feature Scaling
   ↓
Dimensionality Reduction
   ↓
Clustering Algorithm
   ↓
Cluster Assignment
   ↓
Evaluation
   ↓
Visualization
   ↓
Interpretation
```

---

## Repository Structure

```text
Clustering-Assignment/
│
├── Clustering_Assignment_Solution.ipynb
│
├── README.md
│
└── requirements.txt
```

---

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Clustering-Assignment.git
```

### 2. Navigate to the Repository

```bash
cd Clustering-Assignment
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

Or install the libraries manually:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
Clustering_Assignment_Solution.ipynb
```

Run the notebook cells sequentially.

---

## requirements.txt

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter
```

---

## Practical Questions Covered

| Questions | Main Topic                           |
| --------- | ------------------------------------ |
| Q21       | K-Means with make_blobs              |
| Q22       | Agglomerative Clustering on Iris     |
| Q23       | DBSCAN with make_moons               |
| Q24       | K-Means on Wine                      |
| Q25       | DBSCAN with make_circles             |
| Q26       | K-Means on Breast Cancer             |
| Q27       | DBSCAN with varying densities        |
| Q28       | PCA + K-Means on Digits              |
| Q29       | Silhouette Score                     |
| Q30       | Hierarchical Clustering + Dendrogram |
| Q31       | K-Means with overlapping clusters    |
| Q32       | t-SNE + DBSCAN                       |
| Q33       | Agglomerative + Complete Linkage     |
| Q34       | Inertia / Elbow Analysis             |
| Q35       | Agglomerative + Single Linkage       |
| Q36       | DBSCAN on Wine                       |
| Q37       | K-Means Cluster Centers              |
| Q38       | DBSCAN Noise Detection               |
| Q39       | K-Means on make_moons                |
| Q40       | PCA + 3D K-Means                     |
| Q41       | K-Means + Silhouette Score           |
| Q42       | PCA + Agglomerative Clustering       |
| Q43       | K-Means vs DBSCAN                    |
| Q44       | Silhouette Coefficient               |
| Q45       | Agglomerative + Average Linkage      |
| Q46       | K-Means + Seaborn Pairplot           |
| Q47       | DBSCAN Noise Detection               |
| Q48       | t-SNE + Agglomerative Clustering     |

---

## Key Learning Outcomes

Through this assignment, I gained practical understanding of:

* Unsupervised Machine Learning
* K-Means Clustering
* Hierarchical Clustering
* Agglomerative Clustering
* DBSCAN
* Feature Scaling
* PCA
* t-SNE
* Silhouette Score
* Inertia
* Elbow Method
* Dendrograms
* Linkage Methods
* Noise Detection
* Outlier Identification
* Cluster Visualization
* Clustering Model Evaluation

---

## Conclusion

This assignment provided hands-on experience with **Unsupervised Machine Learning and Clustering Algorithms**.

By working with both synthetic and real-world datasets, I explored how different clustering techniques behave under different data distributions and structures.

The assignment strengthened my practical understanding of **K-Means, Hierarchical Clustering, DBSCAN, PCA, t-SNE, Silhouette Score, Inertia, and clustering visualization** using Python and Scikit-learn.

---
### Technical Skills Demonstrated

`Python` `NumPy` `Pandas` `Matplotlib` `Seaborn` `Scikit-learn` `Machine Learning` `Unsupervised Learning` `K-Means` `DBSCAN` `Hierarchical Clustering` `PCA` `t-SNE`

---

## Acknowledgement

This assignment was completed as part of the **PW Skills Data Science with GenAI / Machine Learning coursework**.

If you find this repository useful, feel free to the repository.
