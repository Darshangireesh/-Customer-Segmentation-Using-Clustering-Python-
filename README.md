Customer Segmentation Using K-Means Clustering

A machine learning project to segment customers based on demographic and behavioral data, enabling targeted marketing strategies and data-driven decision-making.

Project Overview

This project applies K-Means unsupervised clustering to group customers into meaningful segments.
The final output includes:

Cleaned and preprocessed dataset

Exploratory Data Analysis (EDA)

Data normalization and scaling

Optimal cluster selection using Elbow Method + Silhouette Score

PCA-based cluster visualization

Cluster profiling & marketing recommendations

Final report + presentation

Technologies Used

Python 3.x

Pandas, NumPy

Matplotlib, Seaborn

Scikit-Learn

(Optional) Jupyter Notebook

Repository Structure

project/
│
├── data/
│   └── customer_data.csv              # Input dataset (user-provided)
│
├── output/
│   ├── customers_with_clusters.csv    # Final dataset with cluster labels
│   ├── correlation_heatmap.png
│   ├── elbow_plot.png
│   ├── silhouette_plot.png
│   ├── pca_scatter_kX.png
│   └── cluster_summary.xlsx
│
├── customer_segmentation_pipeline.py  # Main clustering script
│
├── report/
│   └── customer_segmentation_report.pdf   # Final report (Week 4 deliverable)
│
├── presentation/
│   └── segmentation_presentation.pptx     # Final presentation slides
│
└── README.md


Project Workflow (Week-wise Plan)
Week 1 – Data Preparation & EDA

Collect & clean dataset

Handle missing values, outliers, duplicates

Encode categorical variables

Perform EDA (summary, histograms, correlation analysis)

Normalize/standardize numerical features

Week 2 – Clustering

Apply K-Means

Determine optimal cluster count using:

Elbow Method

Silhouette Score

Visualize clusters using:

2D PCA scatter plots

Pairplots (optional)

Week 3 – Cluster Profiling

Analyze characteristics of each cluster

Identify spending behavior, demographics, buying patterns

Recommend specific marketing strategies per segment

Draft initial report

Week 4 – Finalization

Finalize report with figures and tables

Prepare a presentation summarizing findings

Submit final deliverables

 How to Run the Project
1. Install Required Libraries
pip install -r requirements.txt


If requirements.txt is not created, install manually:

pip install pandas numpy matplotlib seaborn scikit-learn openpyxl

2. Place Your Dataset

Place your dataset inside the data/ folder and rename it to:

data/customer_data.csv


If no dataset is found, the script generates a synthetic dataset automatically.

3. Run the Clustering Pipeline
python customer_segmentation_pipeline.py


All generated plots, cluster assignments, and summary tables will be saved in the output/ folder.

 Outputs Generated
 Cleaned & processed dataset

Missing values handled

Encoded categorical variables

Scaled numerical features

 EDA Visualizations

Correlation heatmap

Distribution plots for major features

 Clustering Outputs

Elbow Method plot

Silhouette Score plot

PCA cluster visualization

customers_with_clusters.csv

 Cluster Profile Summary

cluster_summary.xlsx

Top distinguishing features

 Interpretation (Example)

Clusters may correspond to groups such as:

High-value frequent buyers

Price-sensitive shoppers

New customers with growth potential

Low-engagement users

These segments support targeted marketing and better strategic decisions.

 Final Deliverables

 Customer Segmentation Report (PDF)

 Cluster Visualizations

 Segment-wise Marketing Recommendations

 Presentation Slides

 Author & Contributions

This project was developed as part of a Machine Learning Mini Project focused on segmentation and clustering.

Feel free to contribute or open issues for improvements.
