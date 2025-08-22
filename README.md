# Feature Engineering & Preprocessing Cookbook

A **hands-on** set of Jupyter notebooks covering practical feature engineering and preprocessing patterns for ML.
Each notebook includes **why**, **when to use**, **advantages/disadvantages**, and **worked examples**.

## Structure
```
feature_engineering_preprocessing_cookbook/
├─ README.md
├─ requirements.txt
└─ notebooks/
   ├─ 01_missing_values.ipynb
   ├─ 02_scaling_normalization.ipynb
   ├─ 03_encoding_categoricals.ipynb
   ├─ 04_feature_generation_interactions.ipynb
   ├─ 05_outliers_and_robust_stats.ipynb
   ├─ 06_dimensionality_reduction_pca_umap.ipynb
   ├─ 07_feature_selection_methods.ipynb
   ├─ 08_time_series_features.ipynb
   ├─ 09_text_features_tfidf_hashing.ipynb
   └─ 10_imbalanced_sampling_pipelines.ipynb
   └─ 11_column_transformer_end_to_end.ipynb
```

## Setup
```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```