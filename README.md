# Steel Plate Defect Detection Using Machine Learning

## 📌 Project Overview

Steel Plate Defect Detection is a machine learning-based classification project that identifies different types of defects in steel plates using their physical and geometric measurements.

The project uses supervised machine learning algorithms to classify steel plate defects into seven categories and compares their performance to identify the most suitable classification model.

## 🎯 Project Objectives

- Identify seven different types of steel plate defects.
- Perform Exploratory Data Analysis (EDA) to understand dataset patterns.
- Analyze relationships between input features using correlation analysis.
- Implement and compare multiple machine learning algorithms.
- Identify important features influencing defect classification.
- Evaluate model performance using classification metrics.

## 📂 Dataset Description

The dataset contains **1,941 samples** and 28 columns, including 27 input features and one target variable.

| Dataset Information | Details |
|---|---|
| Total Samples | 1,941 |
| Input Features | 27 |
| Target Variable | Fault_Type |
| Number of Classes | 7 |
| Missing Values | 0 |

### Defect Categories

1. Pastry
2. Z_Scratch
3. K_Scatch
4. Stains
5. Dirtiness
6. Bumps
7. Other_Faults

### Important Features

The dataset contains measurements related to:

- Defect dimensions and position
- Pixel area and perimeter
- Steel plate thickness
- Conveyor length
- Luminosity measurements
- Geometric indices
- Steel type indicators

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Boosting Algorithm:** XGBoost
- **Environment:** Jupyter Notebook / Google Colab

## ⚙️ Project Workflow

### 1. Data Loading and Exploration
- Loaded the steel plate defect dataset.
- Examined dataset dimensions, data types and statistical summaries.
- Checked for missing values and duplicate records.

### 2. Exploratory Data Analysis (EDA)
- Visualized the distribution of seven defect categories.
- Analyzed numerical feature distributions.
- Generated a correlation heatmap to identify relationships between features.

### 3. Data Preprocessing
- Separated independent variables and the target variable.
- Applied Label Encoding to defect categories.
- Divided the dataset into 80% training and 20% testing data using stratified sampling.
- Applied StandardScaler for SVM.

### 4. Machine Learning Model Development

Implemented and compared three classification algorithms:

- Random Forest Classifier
- Support Vector Machine (SVM)
- XGBoost Classifier

### 5. Model Evaluation

Evaluated model performance using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

### 6. Feature Importance Analysis

Used XGBoost feature importance to identify influential predictive features.

The analysis highlighted:

- Log_X_Index
- TypeOfSteel_A300
- Pixels_Areas
- Orientation_Index
- Y_Perimeter
- Length_of_Conveyer

### 7. Hyperparameter Tuning

Used RandomizedSearchCV with stratified cross-validation to explore different XGBoost hyperparameter combinations and optimize model performance.

## 📊 Model Performance

Three machine learning algorithms were compared on the test dataset.

| Algorithm | Test Accuracy |
|---|---|
| Random Forest | ~80% |
| SVM | ~72% |
| XGBoost | ~81% |

**Best Performing Model:** XGBoost Classifier

*Accuracy values are approximate readings from the initial model comparison. Refer to the notebook for exact evaluation results and tuned model performance.*

## 📈 Key Findings

- XGBoost achieved the highest initial classification accuracy among the three evaluated models.
- Random Forest delivered comparable performance.
- SVM showed comparatively lower accuracy.
- Log_X_Index and TypeOfSteel_A300 emerged as important predictive features.
- Defect area (Pixels_Areas) also contributed significantly to classification.

## 📁 Repository Structure

```text
Steel-Plate-Defect-Detection/
│
├── dataset/
│   └── steel_plate_defect.csv
│
├── results/
│   ├── defect_distribution.png
│   ├── correlation_heatmap.png
│   ├── model_comparison.png
│   ├── feature_importance.png
│   └── confusion_matrix.png
│
├── notebooks/
│   └── steel_defect_detection.ipynb
│
└── README.md
```

## 🚀 How to Run the Project

1. Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```

3. Open the Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `steel_defect_detection.ipynb` and execute the cells sequentially.

## 👩‍💻 Author

**Manisha Dubey**

B.Tech – Electronics and Communication Engineering

Birla Institute of Technology, Mesra

---

*This project explores the application of machine learning techniques for automated steel plate defect classification.*
