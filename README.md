# 🛍️ Mall Customer Segmentation using K-Means Clustering

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat&logo=python)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange?style=flat&logo=scikit-learn)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=flat&logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=flat)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0?style=flat)

An unsupervised machine learning project that segments mall customers into distinct groups based on their **Annual Income** and **Spending Score** using the **K-Means Clustering** algorithm.

---


## 🔍 Overview

Customer segmentation is a key technique in marketing analytics. This project applies **K-Means Clustering** to group mall customers based on their purchasing behavior, helping businesses tailor strategies for each customer segment.

---

## 📊 Dataset

**File:** `Mall_Customers.csv`

| Column | Description |
|--------|-------------|
| `CustomerID` | Unique customer identifier |
| `Genre` | Gender of the customer |
| `Age` | Age of the customer |
| `Annual_Income_(k$)` | Annual income in thousands of dollars |
| `Spending_Score` | Score assigned by the mall (1–100) based on spending behavior |

**Dataset Stats:**
- 200 records, 5 features
- No missing values
- Age range: 18 – 70
- Annual Income range: $15k – $137k
- Spending Score range: 1 – 99

---

## 🔄 Project Workflow

```
Data Loading → EDA → Preprocessing → Feature Selection → Elbow Method → K-Means Clustering → Visualization
```

1. **Data Loading** — Loaded `Mall_Customers.csv` using Pandas
2. **EDA** — Checked shape, dtypes, null values, and descriptive statistics
3. **Preprocessing** — Encoded `Genre` (Male=1, Female=0) using `LabelEncoder`
4. **Feature Selection** — Used `Annual_Income_(k$)` and `Spending_Score` for clustering
5. **Elbow Method** — Determined the optimal number of clusters
6. **K-Means Clustering** — Applied with `n_clusters=5`, `k-means++` initialization
7. **Visualization** — Scatter plot of clusters with centroids

---

## 📈 Elbow Method

The **Within-Cluster Sum of Squares (WCSS / Inertia)** was plotted for k = 1 to 10 to find the optimal number of clusters.

| k | Inertia |
|---|---------|
| 3 | 106,348 |
| 4 | 73,880  |
| 5 | **44,448** ✅ |
| 7 | 33,642  |

> **Optimal k = 5** was selected based on the elbow in the curve — beyond k=5, the inertia decrease becomes marginal.

---

## 🎯 Clustering Results

With `n_clusters=5`, customers were grouped into 5 distinct segments:

| Cluster | Annual Income | Spending Score | Profile |
|---------|--------------|----------------|---------|
| 0 | Medium | Medium | Average customers |
| 1 | High | High | Target customers (high value) |
| 2 | Low | High | Budget-conscious big spenders |
| 3 | High | Low | High earners, low spenders |
| 4 | Low | Low | Low priority segment |

---

## 🛠️ Technologies Used

- **Python 3.x**
- **Pandas** — Data loading and manipulation
- **NumPy** — Numerical operations
- **Matplotlib** — Plotting elbow curve and cluster scatter plots
- **Seaborn** — Pair plot for EDA
- **Scikit-learn** — `KMeans`, `LabelEncoder`

---

## ▶️ How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/mall-customer-segmentation.git
   cd mall-customer-segmentation
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```

3. **Place the dataset**

   Ensure `Mall_Customers.csv` is in the project root directory.

4. **Run the notebook or script**
   ```bash
   jupyter notebook Mall_Customer_Segmentation.ipynb
   ```

---

## 📉 Results

- **Best number of clusters:** 5 (determined via Elbow Method)
- **Final Inertia:** 44,448.45
- Customers were clearly separated into 5 meaningful segments on the Annual Income vs Spending Score plot
- Centroids were plotted to represent each cluster's center

---

## 📁 Project Structure

```
mall-customer-segmentation/
│
├── Mall_Customers.csv               # Dataset
├── Mall_Customer_Segmentation.ipynb # Jupyter Notebook
└── README.md                        # Project documentation
```
