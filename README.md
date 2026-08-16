# Customer Segmentation using K-Means

## Overview

This project applies the K-Means clustering algorithm to segment retail customers based on their Annual Income and Spending Score. The optimal number of clusters is determined using the Elbow Method, and the resulting customer groups are visualized.

## Features

- Data preprocessing
- Feature scaling using StandardScaler
- Elbow Method to determine optimal clusters
- K-Means clustering
- Cluster visualization
- Cluster summary statistics

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Dataset

**Mall Customers Dataset**

Columns:
- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

## Installation

```bash
pip install -r requirements.txt
```

## Run

```bash
python customer_segmentation.py
```

## Output

- Elbow Method plot
- Customer segmentation scatter plot
- Cluster-wise summary statistics

## Project Structure

Customer-Segmentation-KMeans/
├── customer_segmentation.py
├── customer_segmentation.ipynb
├── Mall_Customers.csv
├── README.md
└── requirements.txt
