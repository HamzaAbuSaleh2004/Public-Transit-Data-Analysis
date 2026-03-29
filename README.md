# Public Transit Performance & Safety Analysis

This repository contains an in-depth analysis of the National Transit Database (NTD), focusing on evaluating agency performance, safety incidents (injuries/fatalities), and service reliability.

## 🚉 Project Overview
The study uses data from various transit agencies across the U.S. to identify patterns in transit incidents and build predictive models for future demand and safety assessment.

## 📂 Repository Structure
- data/: Contains the primary transit dataset (transit_data.csv) and a secondary study on drug abuse related to transit.
- docs/: Includes the project specification, presentation slides, and detailed metadata definitions.
- notebooks/:
    - transit_analysis.ipynb: The primary analysis notebook featuring safety evaluation and forecasting models.
    - exploratory_data_analytics.ipynb: Initial data exploration and visualization.
    - lab_2_descriptive_analytics.ipynb: Descriptive statistics and preliminary findings.
- requirements.txt: List of Python dependencies.

## 🛠️ Installation
To set up the project environment:

`ash
pip install -r requirements.txt
`

## 📊 Methodology & Models
The project implements several analytical and predictive approaches:
- Safety Metrics: Calculation of incident rates per mile/hour.
- Forecasting:
    - Exponential Smoothing: For traditional time-series prediction.
    - Deep Learning (RNN/LSTM): For capturing complex temporal dependencies in transit data.
- Regression: Comparison of Linear Regression, KNN, SVR, and Decision Tree models to predict safety outcomes.
- Feature Selection: Sequential Feature Selection and RFE to identify top performance indicators.

## ⚖️ License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.