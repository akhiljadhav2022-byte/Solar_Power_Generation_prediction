
# ☀️ Solar Power Generation Prediction Using Machine Learning

## 📌 Project Overview

This project focuses on predicting solar power generation (AC Power) using Machine Learning regression algorithms. It analyzes solar plant generation data along with environmental and weather conditions to understand the factors affecting solar energy production.

The project uses historical data from two solar power plants and applies regression techniques to predict AC power generation based on solar irradiation, temperature, time-based features, and plant information.

## 🎯 Project Objectives

- Analyze solar power generation patterns across two solar plants.
- Understand the relationship between environmental factors and AC power generation.
- Perform data preprocessing and exploratory data analysis (EDA).
- Develop machine learning regression models to predict AC power.
- Compare model performance using evaluation metrics.
- Optimize model performance using hyperparameter tuning.

## 🛠️ Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 📂 Dataset Description

The project uses four CSV datasets containing solar power generation and weather sensor information from two solar plants.

| Dataset | Description |
|---|---|
| Plant 1 Generation Data | Power generation records for Plant 1 |
| Plant 1 Weather Sensor Data | Weather measurements for Plant 1 |
| Plant 2 Generation Data | Power generation records for Plant 2 |
| Plant 2 Weather Sensor Data | Weather measurements for Plant 2 |

**Important Features:**
- DATE_TIME
- PLANT_ID
- AC_POWER
- DC_POWER
- IRRADIATION
- AMBIENT_TEMPERATURE
- MODULE_TEMPERATURE

**Target Variable:** AC_POWER

## 🔍 Project Workflow

### 1. Data Loading and Integration
- Loaded four CSV datasets using Pandas.
- Combined generation data from both plants.
- Combined weather sensor data.
- Merged generation and weather datasets using DATE_TIME and PLANT_ID.

### 2. Data Preprocessing
- Converted date and time columns into datetime format.
- Checked missing values.
- Identified duplicate records.
- Examined dataset information and statistical summaries.
- Encoded plant identification.

### 3. Exploratory Data Analysis (EDA)

Performed visual analysis using:

- Distribution of AC Power Generation.
- Daily Average Power Generation Trend.
- Hourly Solar Power Generation.
- Ambient Temperature vs Module Temperature.
- Daily Solar Irradiation Trend.
- Plant-wise Average Power Generation.
- Correlation Heatmap.
- Solar Irradiation vs AC Power.
- AC Power Distribution by Solar Plant.
- Module Temperature vs AC Power.
- Monthly Power Generation Analysis.

### 4. Feature Engineering

- Extracted hour from DATE_TIME.
- Applied cyclical hour encoding using Sine and Cosine transformations.
- Encoded PLANT_ID into numerical values.

### 5. Model Development

Implemented and compared the following regression algorithms:

1. Linear Regression
2. Ridge Regression
3. Lasso Regression
4. Elastic Net Regression

### 6. Feature Scaling and Data Splitting

- Applied StandardScaler to scale input features for regularized regression models.
- Used an 80:20 chronological train-test split to maintain the time-based order of observations.

### 7. Model Evaluation

Evaluated model performance using:

- R² Score
- Adjusted R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

Also performed:
- Actual vs Predicted value comparison.
- Residual analysis.
- Model performance comparison using visualizations.

### 8. Hyperparameter Optimization

Applied hyperparameter tuning techniques:

- GridSearchCV
- RandomizedSearchCV
- TimeSeriesSplit Cross-Validation

Optimized Ridge, Lasso, and Elastic Net regression models to improve prediction performance.

## 📊 Model Performance

**Best Model: Tuned Ridge Regression**

| Evaluation Metric | Result |
|---|---:|
| R² Score | 83.21% |
| MAE | 74.86 |
| MSE | 17,884.05 |
| RMSE | 133.73 |

The tuned Ridge Regression model achieved an R² score of 83.21%, explaining approximately 83.21% of the variation in AC power generation on the test dataset.

## 📈 Key Findings

- Solar irradiation has a strong positive relationship with AC power generation.
- Module temperature also shows a strong positive correlation with AC power.
- Solar power generation generally increases during morning hours and reaches its peak around midday.
- Plant 1 shows higher average AC power generation than Plant 2 in the analyzed dataset.
- Solar power generation varies with environmental and weather conditions.
- Tuned Ridge Regression provided the best reported performance among the tuned regularized models.

## 📁 Repository Structure

```text
Solar-Power-Generation-Prediction/
│
├── Solar_Power_Generation_Prediction.ipynb
│
├── dataset/
│   ├── Plant_1_Generation_Data.csv
│   ├── Plant_1_Weather_Sensor_Data.csv
│   ├── Plant_2_Generation_Data.csv
│   └── Plant_2_Weather_Sensor_Data.csv
│
└── README.md
```

## ⚙️ Installation and Setup

### Step 1: Clone the repository

```bash
git clone https://github.com/your-username/Solar-Power-Generation-Prediction.git
```

### Step 2: Navigate to the project directory

```bash
cd Solar-Power-Generation-Prediction
```

### Step 3: Install required libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### Step 4: Open Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and run the cells.

Make sure the four dataset CSV files are downloaded and their file paths are correctly configured in the notebook.

## 🚀 Future Improvements

- Experiment with additional regression algorithms.
- Explore ensemble learning techniques.
- Perform more advanced feature engineering.
- Develop an interactive solar power prediction dashboard.
- Deploy the trained model as a web application.

## 👨‍💻 Author

**Akhil Jadhav**

B.Sc. Computer Science Graduate | Aspiring Data Analyst & Machine Learning Enthusiast

**Skills:** Python | Machine Learning | Pandas | NumPy | Data Visualization | Scikit-learn

---

⭐ If you find this project useful, consider giving the repository a star!
