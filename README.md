# Accelerating GW Calculations with Machine Learning

Machine-learning surrogate models for the **polarizability χ⁰** in GW calculations, trained on
BerkeleyGW HDF5 data.

> **Status:** code release pending. This page describes the project; the code will be added
> to this repository when it is released.

## Motivation

GW calculations give accurate quasiparticle energies, but computing the polarizability χ⁰ is one
of their most expensive steps. This project trains ML surrogate models that predict χ⁰ directly
from BerkeleyGW data, to cut that cost.

## Data

- About **20 GB** of BerkeleyGW output in HDF5 format
- Curated and converted into training features through a feature-engineering pipeline

## Models compared

| Model | Type |
|---|---|
| Transformer encoder | Attention-based deep learning model |
| Feed-forward neural network | Standard multilayer perceptron |
| Gradient-boosted trees | scikit-learn `HistGradientBoostingRegressor` |
| Other baselines | Simple reference models for comparison |

## Pipeline

1. **Data curation:** read and clean the BerkeleyGW HDF5 files
2. **Feature engineering:** build model inputs from the raw data
3. **Training:** fit each surrogate model
4. **Benchmarking:** compare the models against each other and against the baseline

## Result

About **18× mean gain** over the baseline.

## Author

**Joy Saha**, PhD student in Computational Science, The University of Texas at El Paso

[GitHub](https://github.com/joysaha02) · [LinkedIn](https://linkedin.com/in/joysaha02)
