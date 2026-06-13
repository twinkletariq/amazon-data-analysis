\# Amazon Reviews Analysis  
\# PySpark vs Pandas/Sklearn Performance Benchmarking

\#\# Project Overview  
Comprehensive data analytics project demonstrating PySpark's  
capabilities using SQL and ML operations while comparing  
performance with traditional Python frameworks.

\#\# Learning Objectives  
\- Understand PySpark's distributed computing advantages  
\- Apply PySpark SQL and MLlib for data analytics  
\- Master data preprocessing techniques in PySpark  
\- Compare performance metrics between frameworks

\#\# Setup Instructions

1\. Create virtual environment:  
    python \-m venv pyspark\_env  
    source pyspark\_env/bin/activate  \# Linux/Mac  
    pyspark\_env\\Scripts\\activate     \# Windows

2\. Install dependencies:  
    pip install \-r requirements.txt

3\. Download dataset:  
    Place Reviews.csv in the project root directory

4\. Run analysis:  
    jupyter notebook amazon\_reviews\_analysis.ipynb

\#\# Key Results  
\- PySpark MLlib Logistic Regression: 87.74% accuracy, 0.9073 AUC  
\- Sklearn Naive Bayes: 82.93% accuracy, 0.8909 AUC  
\- Dataset: 568,454 Amazon food reviews  
\- PySpark excels at scale; Pandas excels at latency

\#\# Author  
Tarannum Binte Tariq  
Roll: 25542607018  
Date: December 15, 2025

