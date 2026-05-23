# Weather Prediction ML App Case Study

## Project Overview

The Weather Prediction ML App predicts whether weather will be Sunny, Rainy, or Cloudy based on temperature, humidity, and wind speed.

This was my first machine learning model after completing my Machine Learning course. I built it over around 2 weeks to practice the full ML workflow from dataset creation to user interface.

Repository: [weather-prediction](https://github.com/kamrancodess/weather-prediction)

## Problem Statement

The goal was to create a simple but realistic machine learning app where a user enters weather conditions and receives a predicted weather category with confidence.

## Dataset

The dataset contains these columns:

- `temperature`
- `humidity`
- `wind_speed`
- `weather`

The labels are:

- Sunny
- Rainy
- Cloudy

## Model Used

I used `RandomForestClassifier` from Scikit-learn because it is strong for classification problems and beginner-friendly.

## Workflow

1. Created a realistic dataset
2. Split data into features and target
3. Used `train_test_split`
4. Trained a Random Forest model
5. Evaluated model accuracy
6. Saved the model with Joblib
7. Built a Streamlit app
8. Added screenshots and documentation

## Challenges

- Creating realistic data patterns
- Loading and saving the model correctly
- Showing prediction confidence
- Making the Streamlit app look professional
- Writing a README that explains the project clearly

## Result

The final app works as a complete beginner-friendly ML project and can be run locally using Streamlit.

## Future Improvements

- Add a larger real-world dataset
- Add more weather features such as pressure and cloud cover
- Deploy the app online
- Improve model comparison with multiple algorithms
