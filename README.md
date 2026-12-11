# Student Mental Health Score Predictor

A Machine Learning-based web application that predicts a student's mental health score based on their social media usage, academic habits, lifestyle, and stress levels.

The project combines a trained ML model, a FastAPI backend, and a simple interactive frontend to provide an easy way to explore how daily habits relate to student mental health.

## Features

- Predicts a student's mental health score using a trained Machine Learning model.
- Accepts personal, academic, digital usage, and lifestyle information.
- Groups less frequent countries into an `Other` category.
- Provides a REST API using FastAPI.
- Interactive frontend built with HTML, CSS, and JavaScript.
- Input validation to ensure valid user data.
- Displays the predicted score on a scale of 0–10.

## Tech Stack

| Component | Technologies |
|---|---|
| Programming Language | Python, JavaScript |
| Machine Learning | Scikit-learn |
| Backend | FastAPI |
| Data Processing | Pandas, NumPy |
| Model Serialization | Joblib |
| Frontend | HTML, CSS, JavaScript |
| Development | Jupyter Notebook |

## Project Structure

```text
Mental-health-score-predictor/
│
├── Student Social Media And Mental Health Impact.csv
├── mental.ipynb
├── mental_health_model.pkl
├── main.py
├── index.html
├── style.css
├── script.js
├── .gitignore
└── README.md
```

## Machine Learning Workflow

1. Load and explore the dataset.
2. Perform data preprocessing and handle missing values.
3. Perform feature engineering and categorical encoding.
4. Train and evaluate Machine Learning models.
5. Select the trained model.
6. Save the model using Joblib.
7. Load the saved model into the FastAPI backend.
8. Generate predictions using user-provided information.

## Input Features

The application collects the following information:

**Profile**
- Age
- Gender
- Country

**Academic and Digital Habits**
- Academic Level
- Most Used Social Media Platform
- Purpose of Social Media Usage
- Average Daily Usage Hours
- Daily Phone Unlocks

**Lifestyle and Stress**
- Study Hours
- Physical Activity Hours
- Sleep Hours Per Night
- Stress Level

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Shravanshetty456/Mental-health-score-predictor.git
```

### 2. Navigate to the project directory

```bash
cd Mental-health-score-predictor
```

### 3. Install dependencies

```bash
pip install fastapi uvicorn pandas numpy scikit-learn joblib
```

### 4. Start the FastAPI server

```bash
uvicorn main:app --reload
```

The backend will run at:

```text
http://127.0.0.1:8000
```

### 5. Open the frontend

Open `index.html` in your browser while the FastAPI server is running.

### 6. Explore the API

FastAPI provides interactive API documentation at:

```text
http://127.0.0.1:8000/docs
```

## API Documentation

### POST `/predict`

Accepts student information and returns a predicted mental health score.

**Example Request:**

```json
{
    "age": 20,
    "gender": "Male",
    "country": "India",
    "academic_level": "Undergraduate",
    "most_used_platform": "Instagram",
    "purpose_of_use": "Entertainment",
    "avg_daily_usage_hours": 5,
    "daily_unlocks": 80,
    "study_hours": 4,
    "physical_activity_hours": 1,
    "sleep_hours_per_night": 7,
    "stress_level": "Medium"
}
```

**Example Response:**

```json
{
    "predicted_mental_health_score": 6.25
}
```

*The response above is an illustrative example.*

## Disclaimer

This project is developed for educational and experimental purposes. The predicted score is based on patterns learned from the dataset and should not be considered a medical diagnosis or a substitute for professional mental health assessment.

## Author

**Shravan Shetty**

- GitHub: [@Shravanshetty456](https://github.com/Shravanshetty456)

---

If you find this project interesting, consider giving the repository a ⭐.
