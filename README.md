# Uber Fare Prediction and Spatial-Temporal Pricing Analysis

This project explores how spatial and temporal dynamics influence ride pricing behavior in New York City.

Using both a Kaggle Uber fare dataset and a separate NYC Yellow Taxi dataset, the analysis combines predictive modeling with interpretable spatial-temporal reasoning to evaluate how trip distance, geographic structure, and temporal demand patterns shape fare variation.

Rather than focusing only on predictive accuracy, the project emphasizes interpretability, feature reasoning, and cross-dataset validation to build a more transparent understanding of urban transportation pricing behavior.

---

# Executive Summary

This project investigates which factors explain and predict ride fares within a spatial-temporal context.

The analysis combines machine learning modeling, exploratory spatial-temporal analysis, and external validation across independent transportation datasets to evaluate how ride pricing behaves in New York City.

The project focuses not only on predictive performance, but also on understanding which operational signals consistently explain fare variation across different ride-service environments.

### Main Findings

- Trip distance is overwhelmingly the strongest pricing signal across both datasets.
- Geographic coordinates contribute additional predictive information beyond pure distance alone.
- Temporal pricing dynamics exist, although hourly and calendar effects remain comparatively weaker than spatial distance effects.
- XGBoost achieved the strongest predictive performance among all evaluated models.
- Cross-dataset validation confirms that the notebook’s core pricing conclusions generalize beyond the original Kaggle training source.

---

![Cross Dataset Validation](images/nyc_distance_validation.png)

---

# Project Structure

```text
Executive Summary

1. Business Understanding
   - Core Business Questions

2. Environment Setup

3. Data Preparation
   - Data Loading
   - Data Overview
   - Data Cleaning

4. Exploratory Data Analysis (EDA)
   - Fare Distribution
   - Distance and Fare Relationship
   - Temporal Fare Dynamics

5. Feature Engineering

6. Modeling

7. Model Evaluation

8. Model Interpretation

9. Cross-Dataset Validation
   - Distance Validation
   - Temporal Validation
   - Weekday vs Weekend Validation
   - Cross-Dataset Pattern Comparison

10. Strategic Insights and Project Conclusions
```

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

---

# Key Visualizations

## Fare Distribution

The cleaned fare distribution remains strongly right-skewed, with most rides concentrated in lower fare ranges.

![Fare Distribution](images/fare_distrivution.png)

---

## Distance vs Fare Relationship

Trip distance is the dominant pricing signal across the entire analysis.

![Distance Relationship](images/fare_distance_relationship.png)

---

## Temporal Fare Dynamics

Hourly pricing dynamics exist, although temporal effects remain secondary relative to spatial distance effects.

![Temporal Dynamics](images/hourly_fare_patterns.png)

---

## Weekday vs Weekend Dynamics

Calendar effects exist, although they remain comparatively weaker than spatial pricing signals.

![Weekday Weekend Dynamics](images/weekday_weekend_dynamics.png)

---

## Model Performance Comparison

XGBoost achieved the lowest prediction error among all evaluated models.

![Model Comparison](images/model_comparison.png)

---

## Feature Importance

Tree-based models confirm that trip distance overwhelmingly dominates fare prediction behavior.

![Feature Importance](images/feature_importance.png)

---

## NYC Temporal Validation

The independent NYC Taxi dataset reproduces similar temporal pricing dynamics observed in the Uber dataset.

![NYC Temporal Validation](images/nyc_temporal_validation.png)

---

## Cross-Dataset Distance Validation

The NYC Taxi dataset reproduces the same strong distance-driven pricing structure identified in the Kaggle Uber dataset.

![Cross Dataset Validation](images/nyc_distance_validation.png)

---

## NYC Weekday vs Weekend Validation

The NYC Taxi dataset confirms that calendar effects exist, although they remain weaker than the underlying spatial pricing structure.

![NYC Weekday Weekend Validation](images/nyc_weekday_weekend_validation.png)

---

# Modeling Overview

The modeling stage compares three complementary approaches:

| Model | Purpose |
|---|---|
| Linear Regression | Transparent baseline |
| Random Forest | Nonlinear spatial-temporal interactions |
| XGBoost | Gradient-boosted benchmark |

### Evaluation Metrics

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)

### Final Results

| Model | MAE | RMSE |
|---|---|---|
| XGBoost | 1.964 | 3.352 |
| Random Forest | 1.989 | 3.390 |
| Linear Regression | 2.188 | 3.691 |

---

# Cross-Dataset Validation

One of the main goals of this project is to evaluate whether the pricing relationships identified in the Kaggle Uber dataset remain consistent within a separate real-world NYC Taxi dataset.

The validation stage confirms that:

- Distance remains the dominant pricing signal across both datasets.
- Temporal pricing variation exists in both systems.
- Spatial-temporal pricing behavior generalizes beyond the original training source.

This external validation layer strengthens the robustness and interpretability of the analysis.

---

# Strategic Insights

- Urban ride pricing appears fundamentally distance-driven rather than primarily demand-driven.
- Geographic context influences pricing behavior beyond pure trip length alone.
- Temporal effects provide useful contextual information but act mostly as secondary pricing modifiers.
- The consistency between Uber and NYC Taxi datasets suggests that the observed pricing dynamics reflect broader urban transportation behavior rather than platform-specific artifacts.

---

# Limitations

- The Kaggle dataset is a proxy for platform pricing rather than Uber’s production pricing engine.
- No surge pricing, weather, traffic, or supply-demand balancing variables are available.
- The NYC Taxi dataset uses taxi-zone identifiers rather than raw geographic coordinates.
- The analysis focuses on explanatory modeling and interpretability rather than production-grade forecasting deployment.

---

# Future Improvements

- Add weather and traffic data.
- Explore geospatial clustering approaches.
- Incorporate SHAP-based explainability.
- Analyze residual behavior and prediction errors geographically.
- Test additional spatial-temporal interaction features.

---

# Repository Structure

```text
project/
│
├── DATA/
├── images/
├── uber_fare_spatiotemporal_modeling.ipynb
├── requirements.txt
└── README.md
```

---

# Author

Leonardo Bernardo

Data Science & Data Analytics Portfolio Project
