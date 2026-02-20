FIFA 22 Player Segmentation using K-Means Clustering (From Scratch)
📌 Project Overview

This project performs player segmentation on FIFA 22 data using K-Means clustering implemented from scratch (without using sklearn).
The goal is to group players with similar attributes into clusters, which can help identify player types, strengths, and potential strategies for team building.

🗂 Dataset

The dataset used is players_22.csv (sourced from FIFA 22 data). It contains various attributes of players including:

Personal info: Name, Age, Nationality, Club

Physical & skill attributes: Overall rating, Potential, Position, Skills

Other metrics: Value, Wage, Special stats

Files in the repo:

players_22.csv – original dataset

players_clustered.csv – dataset with cluster labels added

cluster_summary.csv – summary statistics of each cluster

clusters_visualization.png – visual representation of clusters

🛠 Methodology

Data preprocessing:

Handle missing values and select numeric features for clustering.

K-Means algorithm (from scratch):

Initialize cluster centroids randomly.

Assign each player to the nearest centroid (Euclidean distance).

Recompute centroids based on assigned points.

Repeat until convergence or max iterations.

Analysis & Visualization:

Visualize clusters using scatter plots or 2D PCA projection.

Analyze cluster characteristics using summary statistics.

📊 Results

Players were grouped into 4 clusters (adjustable in your notebook).

Each cluster shows distinct player characteristics. For example:

Cluster 0 – Young, high-potential attackers

Cluster 1 – Experienced defenders with high stamina

Cluster 2 – Midfielders with balanced stats

Cluster 3 – Versatile players with mixed attributes

🚀 How to Run

Clone the repository:

git clone https://github.com/ZenZed06/FIFA-KMeans-Project.git

Open the notebook in Jupyter:

jupyter notebook "FIFA 22 Player Segmentation using K-Means Clustering (From Scratch).ipynb"

Run all cells to perform clustering and generate visualizations.

Dependencies:

Python 3.x

pandas

numpy

matplotlib / seaborn

📌 Notes

This project implements K-Means from scratch, so no sklearn functions for clustering are used.

You can change the number of clusters (K) and explore how it affects player segmentation.
