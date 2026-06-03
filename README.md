# Holiday Package Price Prediction using XGBoost

## Project Overview

This project uses the XGBoost Classifier algorithm to predict holiday package price categories based on various travel-related features. The model analyzes customer and package details to classify holiday packages into different price ranges, helping travel agencies and customers make informed decisions.

## Features

- Data preprocessing and cleaning
- Feature engineering
- XGBoost Classifier model training
- Model evaluation and performance analysis
- Holiday package price category prediction
- User-friendly prediction interface

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn

## Dataset Features

The model uses travel package attributes such as:

- Destination
- Package Duration
- Accommodation Type
- Transportation Mode
- Number of Travelers
- Seasonal Factors
- Package Inclusions
- Customer Preferences

## Project Workflow

1. Data Collection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis
4. Feature Selection
5. Model Training using XGBoost Classifier
6. Model Evaluation
7. Price Category Prediction

## Model Performance

The XGBoost Classifier was trained and evaluated using standard machine learning metrics including:

- Accuracy Score
- Precision
- Recall
- F1 Score
- Confusion Matrix

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/holiday-package-price-prediction-xgboost.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python app.py
```

Or for Streamlit:

```bash
streamlit run app.py
```

## Project Structure

```text
holiday-package-price-prediction-xgboost/
│
├── app.py
├── train.py
├── requirements.txt
├── README.md
├── dataset.csv
└── notebooks/
```

## Future Enhancements

- Deploy the model on cloud platforms
- Add real-time package recommendations
- Improve model performance through hyperparameter tuning
- Build an interactive dashboard for travel analytics

## Author

Divya Shree R
