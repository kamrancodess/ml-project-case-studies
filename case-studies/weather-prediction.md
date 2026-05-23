# Weather Prediction ML App Case Study

## Project Overview

The **Weather Prediction ML App** is a beginner-friendly machine learning application that predicts whether the weather will be:

- Sunny
- Rainy
- Cloudy

The prediction is based on three input features:

- Temperature
- Humidity
- Wind speed

This was my first machine learning model after completing my Machine Learning course. I built it over around **2 weeks** to practice the complete ML workflow, from dataset creation to model training, prediction testing, Streamlit UI development, screenshots, documentation, and GitHub deployment.

Repository: [weather-prediction](https://github.com/kamrancodess/weather-prediction)

## Problem Statement

The goal was to create a simple but meaningful ML application that predicts a weather category from numerical weather conditions.

Instead of only training a model in a notebook, I wanted to build a complete application that a user could interact with through a web interface.

## Why This Project Matters

This project helped me understand how machine learning connects with real software applications.

It taught me that an ML project is not only about accuracy. It also needs:

- Clean data
- Good project structure
- Reproducible training
- Saved models
- Error handling
- A usable interface
- Clear documentation

## Dataset

The dataset was created with realistic weather patterns.

### Columns

| Column | Description |
|---|---|
| `temperature` | Temperature in degrees Celsius |
| `humidity` | Humidity percentage |
| `wind_speed` | Wind speed in km/h |
| `weather` | Target label: Sunny, Rainy, or Cloudy |

### Pattern Logic

The data was designed around simple weather relationships:

- High temperature and low humidity usually indicate **Sunny**
- High humidity and strong wind usually indicate **Rainy**
- Medium conditions usually indicate **Cloudy**

## Machine Learning Type

This is a **supervised classification** problem.

The model learns from labeled examples where each row already contains the correct weather category.

## Model Used

I used:

```text
RandomForestClassifier
```

## Why Random Forest?

Random Forest was a good choice because:

- It works well for classification
- It is beginner-friendly
- It handles tabular data effectively
- It is less likely to overfit than a single decision tree
- It can model non-linear relationships

## Project Workflow

```text
Create Dataset
    |
    v
Load Data with Pandas
    |
    v
Split Features and Target
    |
    v
Train-Test Split
    |
    v
Train Random Forest Model
    |
    v
Evaluate Accuracy
    |
    v
Save model.pkl
    |
    v
Build Predictor Script
    |
    v
Build Streamlit UI
    |
    v
Document and Push to GitHub
```

## Project Files

| File | Purpose |
|---|---|
| `dataset.csv` | Weather dataset |
| `train_model.py` | Trains and saves the model |
| `predictor.py` | Tests predictions from terminal |
| `app.py` | Streamlit web app |
| `model.pkl` | Saved trained model |
| `requirements.txt` | Project dependencies |
| `README.md` | Project documentation |
| `screenshots/` | App screenshots |

## Evaluation

The model achieved high accuracy on the test split because the dataset was intentionally clean and pattern-based for a beginner ML project.

Metrics used:

- Accuracy score
- Classification report
- Prediction confidence from class probabilities

## Sample Predictions

| Temperature | Humidity | Wind Speed | Prediction |
|---:|---:|---:|---|
| 36 | 32 | 8 | Sunny |
| 24 | 90 | 29 | Rainy |
| 22 | 66 | 12 | Cloudy |

## Streamlit Application

The Streamlit app includes:

- Weather-themed UI
- Sliders for user input
- Prediction button
- Prediction output card
- Confidence score
- Model accuracy display
- Sidebar project guide

## Challenges I Faced

### 1. Creating Realistic Data

The dataset needed to follow logical weather patterns. I had to make sure the labels were not random and that the model could learn meaningful relationships.

### 2. Saving and Loading the Model

I learned how to save the trained model with Joblib and load it again in both the predictor script and Streamlit app.

### 3. Connecting ML With UI

The biggest learning point was connecting real ML prediction logic with a web interface. The Streamlit app had to load the actual trained model and predict dynamically from user inputs.

### 4. Making It Portfolio Ready

I wanted the project to look professional, not just work technically. That required a clean folder structure, screenshots, README, comments, and a polished UI.

## What I Learned

This project helped me understand:

- How to structure an ML project
- How to train a classification model
- How to evaluate predictions
- How to save and reuse a model
- How to build a Streamlit app
- How to document a project professionally
- How to push a complete project to GitHub

## Limitations

This project is educational and beginner-focused.

Current limitations:

- Dataset is generated, not collected from a live weather API
- Only three features are used
- No real-time weather data
- No deployment yet
- Accuracy is high because the dataset is simple and pattern-based

## Future Improvements

- Use a real weather dataset
- Add more features such as pressure, cloud cover, and rainfall history
- Compare multiple ML algorithms
- Add confusion matrix visualization
- Deploy the Streamlit app online
- Add live API-based weather input
- Improve UI responsiveness further

## Final Reflection

This project represents the beginning of my practical ML journey.

It helped me move from learning concepts to building a complete machine learning application. More importantly, it gave me confidence that I can take an idea, break it into steps, solve problems, and turn it into something real.

This was my first ML model, but it will not be my last.
