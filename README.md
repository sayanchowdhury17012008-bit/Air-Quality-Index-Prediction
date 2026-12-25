# Air-Quality-Index-Prediction
Air Quality Index Prediction using Machine Learning Regression Algorithms.
# Air Quality Index (AQI) Prediction

A Machine Learning regression project that predicts the Air Quality Index (AQI) using air-pollutant measurements and weather-related features.

This project was developed as part of the **Data Science, AI & ML Using Python** course at **Ardent Computech PVT LTD**.

## Project Overview

- **Project Type:** Supervised Machine Learning – Regression
- **Target Variable:** AQI
- **Dataset Size:** 3,000 records
- **Total Columns:** 14
- **Best Performing Model:** Random Forest Regressor
- **Development Environment:** Google Colab

The main objective is to analyze air quality data, identify important patterns, train multiple regression models, and predict AQI values based on environmental parameters.

## Dataset

The dataset contains air pollution measurements and weather-related information.

### Input Features

- PM2.5
- PM10
- NO2
- SO2
- CO
- O3
- NH3
- Temperature
- Humidity
- Wind_Speed
- Rainfall

### Target Variable

- AQI

The `Date` and `AQI_Category` columns were excluded from the model inputs.

**Dataset Source:** [Add Your Dataset Link Here]

## Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Machine Learning Models

Five regression algorithms were implemented and evaluated:

1. Random Forest Regressor
2. Decision Tree Regressor
3. K-Nearest Neighbors Regressor
4. Linear Regression
5. Support Vector Regressor (SVR)

## Model Evaluation Results

The dataset was divided into training and testing sets using an 80:20 split with `random_state=42`.

The models were evaluated using R² Score, Mean Absolute Error (MAE), Mean Squared Error (MSE), and Root Mean Squared Error (RMSE).

| Model | R² Score | MAE | MSE | RMSE |
|---|---:|---:|---:|---:|
| Random Forest | 0.9731 | 5.0348 | 78.7233 | 8.8726 |
| Decision Tree | 0.9595 | 6.8412 | 118.3685 | 10.8797 |
| KNN | 0.8702 | 13.0916 | 379.8366 | 19.4894 |
| Linear Regression | 0.7573 | 20.0320 | 710.1467 | 26.6486 |
| SVR | 0.6441 | 17.4950 | 1041.2660 | 32.2687 |

### Best Model

**Random Forest Regressor** achieved the best performance:

- R² Score: 0.9731
- MAE: 5.0348
- MSE: 78.7233
- RMSE: 8.8726

The model achieved an R² score of approximately 97.31% on the test dataset.

For detailed evaluation, refer to `model_evaluation_results.md`.

## How to Run the Project

This project uses **Google Colab** as its development environment.

1. Open [Google Colab](https://colab.research.google.com/).
2. Download the `Air_Quality_index_model.ipynb` notebook from this repository.
3. Upload the notebook to Google Colab.
4. Upload the dataset CSV file or use its original dataset source link.
5. Execute the notebook cells sequentially.

No local Jupyter Notebook installation is required.

## Project Structure

`Air-Quality-Index-Prediction/
│
├── notebook/
│   └── Air_Quality_index_model.ipynb
│
├── dataset/
│   └── air_quality_index_dataset.csv
│
├── certificate/
│   └── Ardent_Internship_Certificate.pdf
│
├── README.md
├── requirements.txt
└── model_evaluation_results.md

## Internship Certificate

This project was completed as part of the
Industrial Internship Program at Ardent Computech Pvt. Ltd.

- Program: Data Science, Artificial Intelligence and Machine Learning Using Python
- Duration: April 9, 2026 – July 30, 2026
- Project: AI Based Air Quality Index Prediction

The internship certificate is available in the `certificate/` folder.
