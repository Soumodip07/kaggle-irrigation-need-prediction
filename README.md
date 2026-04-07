# Kaggle Irrigation Need Prediction

Solution for Kaggle Playground Series S6E4 — Predicting Irrigation Need.

## Overview

This repository contains my solution for the Kaggle Playground Series competition.
The goal is to predict irrigation requirements using environmental and soil features.

## Models Tried

* LightGBM
* CatBoost
* CatBoost + Optuna
* CatBoost + XGBoost ensemble
* XGBoost + Optuna (Best)

## Best Model

XGBoost with Optuna hyperparameter tuning currently gives the best performance.

## Notebooks

* `01_EDA.ipynb` — Exploratory data analysis
* `02_XGBoost_Optuna.ipynb` — Training with XGBoost + Optuna

## Citation

If you use this repository or dataset, please cite:

Yao Yan, Walter Reade, Elizabeth Park.
**Predicting Irrigation Need.**
Kaggle, 2026.
https://kaggle.com/competitions/playground-series-s6e4

BibTeX:

```
@misc{playground-series-s6e4,
  author = {Yao Yan and Walter Reade and Elizabeth Park},
  title = {Predicting Irrigation Need},
  year = {2026},
  howpublished = {https://kaggle.com/competitions/playground-series-s6e4},
  note = {Kaggle}
}
```


## Acknowledgments

This competition is based on the original dataset:
https://www.kaggle.com/datasets/miadul/irrigation-water-requirement-prediction-dataset

## Status

Work in progress. Models and features will be updated during the competition.
