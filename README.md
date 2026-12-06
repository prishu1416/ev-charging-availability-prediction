# ev-charging-availability-prediction
# EV ChargeSmart – EV Charging Station Availability Prediction
A beginner-friendly Machine Learning project that predicts whether an EV charging station is likely to be busy based on historical charging data.

##  Project Overview

EV ChargeSmart is a machine learning-based application that estimates charging station availability using selected inputs such as:

- Station
- Hour
- Weekday
- Month

The project helps users understand historical charging patterns and estimate whether a station is likely to be busy.

**Note:** This project uses historical data and does not provide real-time charger availability.

##  Project Objective

To build a machine learning model that predicts whether an EV charging station is BUSY or NOT BUSY using historical charging station observations.

##  Dataset source
Kaggle

**Dataset Name:** EV Charging Station Availability Tracking

[Download Dataset from Kaggle](https://www.kaggle.com/datasets/likithagedipudi/ev-charging-station-availability-tracking)

The dataset contains historical EV charging station observations from the United States.

##  Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab
- Streamlit

##  Machine Learning Model

**Algorithm:** Random Forest Classifier

The project includes:
- Data loading and exploration
- Exploratory Data Analysis (EDA)
- Data preprocessing
- Feature selection
- Model training
- Model evaluation
- Model export

The notebook uses a chronological 80/20 train-test split when a valid timestamp column is available. Otherwise, it uses a stratified random split.

## Project Structure

```text
EV-ChargeSmart/
│
├── EV_ChargeSmart_Beginner.ipynb
├── app.py
├── requirements.txt
├── README.md
│
└── chargesmart_model/
    ├── model file
    └── metadata file
```

##  How to Run the Project

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```
### 4. Run the Notebook

- Open `EV_ChargeSmart_Beginner.ipynb` in Google Colab.
- Download the dataset from Kaggle.
- Upload the CSV file.
- Run all cells sequentially.
- Generate and export the trained model.

## Target Definition

The target variable is defined as:

- BUSY (1): Available chargers are 20% or less of total chargers.
- NOT BUSY (0): Available chargers are more than 20% of total chargers.

If charger counts are unavailable, the notebook uses available status labels to create the target.

##  Limitations

- Uses historical data, not live charging station information.
- Dataset focuses on US charging stations.
- Busy/Not Busy classification follows educational assumptions.
- Predictions are estimates and do not guarantee actual future availability.

##  Attribution

Dataset created by Likitha Gedipudi. Please follow the original Kaggle dataset license and attribution requirements before redistributing the dataset or derived data.
