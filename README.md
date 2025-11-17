K-Means Customer Segmentation

This project applies K-Means clustering to the Mall_Customers dataset in order to identify customer segments based on:

Annual Income (k$)

Spending Score (1–100)

🚀 Features

Loads and processes the dataset

Uses the Elbow Method (WCSS) to determine the optimal number of clusters

Trains a K-Means model with n_clusters=5

Evaluates model quality using Silhouette Score

Visualizes customer segments with cluster centroids

Saves the trained model using joblib

🧪 Model Evaluation

The script computes:

Silhouette Score


Higher values indicate better cluster separation and cohesion.

📈 Visualization

A scatter plot shows the 5 clusters along with their centroids, helping to understand customer groups based on income and spending behavior.

💾 Saving the Model

The trained K-Means model is saved as:

models/kmeans.pkl