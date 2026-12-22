# Top-K-Stock-Prediction-using-HGAT-LSTT
predicting the top K profitable stocks using previous years data LSTT and HGAT models
<img width="2760" height="1246" alt="image" src="https://github.com/user-attachments/assets/9768c0c6-7d4d-4fea-a526-a859052f4b1b" />
Table of Contents
Project Overview
Repository Structure
Installation
Data Preparation
Running the Project
Results
Contributors
License
Project Overview
This project predicts top-K profitable stocks from NIFTY 500 using:

LSTT (Long Short-Term Transformer): Processes 5-day price windows
HGAT (Hierarchical Graph Attention Network): Models sector relationships
Fused Embeddings: Combines temporal and graph features
Key Features:

Processes 3 years of historical data (2022-2025)
Implements 9-stage prediction pipeline
Evaluates using MRR@K and Precision@K metrics
