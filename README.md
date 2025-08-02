# Stellar-Classification-using-SDSS17-dataset

# Stellar Classification Analysis

## Overview
Machine learning classification of celestial objects using SDSS17 data. Classifies objects into **Galaxies**, **Stars**, and **Quasars** using photometric and spectroscopic features.

## Dataset
- **Source**: Sloan Digital Sky Survey Data Release 17
- **Features**: ugriz photometric bands, coordinates, redshift
- **Classes**: Galaxy, Star, QSO

## Models Implemented
- **Logistic Regression** - Baseline linear classifier
- **Support Vector Machine** - Non-linear classification  
- **Random Forest** - Ensemble with feature importance
- **XGBoost** - Gradient boosting

## Key Features
- Comprehensive data visualization dashboard
- Feature engineering (color indices: u-g, g-r, r-i, i-z)
- Cross-validation with stratified sampling
- Confusion matrices and classification reports
- Model performance comparison

## Typical Results
| Model | Test Accuracy | Training Time |
|-------|---------------|---------------|
| XGBoost | 97.8% | 15.3s |
| Random Forest | 97.5% | 8.7s |
| SVM | 96.9% | 45.2s |
| Logistic Regression | 95.2% | 2.1s |


## Output
- Model performance comparison charts
- Feature correlation heatmaps
- Class distribution visualizations
- Confusion matrices
- Classification reports
