# NovaGen – Health Risk Prediction

## Project Overview

NovaGen – Health Risk Prediction is a supervised machine learning project that aims to classify individuals based on their health data. The project uses different classification algorithms to identify health outcomes and support health-risk analysis.

## Problem Statement

NovaGen Research Labs collects health records from individuals to better understand how health conditions, lifestyle factors, and medical history influence disease risk and long-term health outcomes.

The goal of this project is to build a predictive machine learning model that classifies individuals as **healthy** or **unhealthy** based on the available health indicators. This can support participant selection for clinical studies and risk-based population analysis.

## Dataset Description

The dataset contains **9,549 records** and **23 columns**: 22 input features and 1 target variable.

### Feature Names and Descriptions

| Feature Name | Description |
|---|---|
| `Age` | Age of the individual (in years) |
| `BMI` | Body Mass Index, measuring body fat based on height and weight |
| `Blood_Pressure` | Systolic blood pressure (mmHg) |
| `Cholesterol` | Cholesterol level (mg/dL) |
| `Glucose_Level` | Blood glucose level (mg/dL) |
| `Heart_Rate` | Resting heart rate (beats per minute) |
| `Sleep_Hours` | Average number of sleep hours per day |
| `Exercise_Hours` | Average hours of exercise per day |
| `Water_Intake` | Daily water intake (litres) |
| `Stress_Level` | Stress level on a predefined scale (e.g., 1–10) |
| `Smoking` | Smoking habit (1 = Smoker, 0 = Non-smoker) |
| `Alcohol` | Alcohol consumption (1 = Yes, 0 = No) |
| `Diet` | General diet category encoded numerically |
| `MentalHealth` | Mental health score or condition indicator |
| `PhysicalActivity` | Overall physical activity level |
| `MedicalHistory` | Presence of prior medical conditions |
| `Allergies` | Presence of known allergies |
| `Diet_Type__Vegan` | One-hot encoded: 1 if diet is Vegan |
| `Diet_Type__Vegetarian` | One-hot encoded: 1 if diet is Vegetarian |
| `Blood_Group_AB` | One-hot encoded: Blood group AB |
| `Blood_Group_B` | One-hot encoded: Blood group B |
| `Blood_Group_O` | One-hot encoded: Blood group O |
| `Target` | Target variable representing health outcome or risk |

The dataset includes numerical and categorical health indicators, including physiological measurements, lifestyle factors, and medical history attributes.

## Machine Learning Models

The following supervised classification algorithms were implemented and evaluated:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Random Forest Classifier
4. Gradient Boosting Classifier
5. Voting Classifier (Soft Voting)

## Data Preprocessing

- Separated the input features (`X`) and target variable (`y`).
- Split the dataset into training and testing sets using an 80:20 ratio.
- Used `stratify=y` to preserve the target-class distribution.
- Applied `StandardScaler` to scale features for models that use distance or scale-sensitive optimization.

## Model Evaluation

The models were evaluated using:

- Accuracy
- Recall
- Precision
- F1-score
- Classification Report

**Recall** is an important evaluation metric for this project because failing to identify an individual who may be at higher health risk can be particularly costly.

## Results

The following recall scores are reported in the project notebook:

| Model | Recall |
|---|---:|
| Logistic Regression | 82.8% |
| KNN | 82.8% |
| Random Forest | **95.8%** |
| Gradient Boosting | 94.9% |
| Voting Classifier | 92.9% |

**Best model:** Random Forest Classifier, with a reported recall of **95.8%** and accuracy of **93.8%**.

> **Note:** The current notebook's KNN evaluation line uses `log_reg.predict()` instead of `knn.predict()`. Therefore, the reported KNN score should be rechecked after correcting that line.

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Jupyter Notebook

## How to Run

1. Clone this repository:

   ```bash
   git clone <repository-url>
   ```

2. Move into the project directory:

   ```bash
   cd <project-folder>
   ```

3. Install the required libraries:

   ```bash
   pip install numpy pandas scikit-learn jupyter
   ```

4. Open the Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `Novagen.ipynb` and run the cells.

Make sure `novagen_dataset.csv` is in the same directory as the notebook.

## Project Files

```text
NovaGen/
├── Novagen.ipynb
├── novagen_dataset.csv
└── README.md
```
