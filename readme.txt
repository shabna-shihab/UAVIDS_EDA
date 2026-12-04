# UAV Network Intrusion Detection Using Machine Learning

## 📌 Project Overview

This project focuses on detecting and classifying cyberattacks in Unmanned Aerial Vehicle (UAV) networks using Machine Learning.

The objective is to identify normal UAV network traffic and distinguish between different types of cyberattacks using supervised machine learning classification algorithms.

The project compares multiple classification models and selects the best-performing model based on evaluation metrics.

## 🎯 Project Objectives

- Analyze UAV network traffic data.
- Perform data cleaning and preprocessing.
- Explore network traffic patterns using Exploratory Data Analysis (EDA).
- Build machine learning classification models.
- Compare model performance using evaluation metrics.
- Perform hyperparameter tuning.
- Test the selected model using completely unseen data.

## 📂 Dataset Information

**Dataset Name:** UAVIDS-2025.csv

**Dataset Dimensions:** 122,171 rows × 23 columns (before cleaning).

**Target Variable:** `label`

### Classification Categories

The dataset contains five traffic classes:

1. Normal Traffic
2. Blackhole Attack
3. Wormhole Attack
4. Sybil Attack
5. Flooding Attack

## 🛠️ Technologies & Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## ⚙️ Project Workflow

### 1. Data Understanding
- Dataset structure and dimensions.
- Statistical analysis.
- Missing value detection.
- Duplicate detection.
- Class distribution analysis.

### 2. Data Cleaning
- Remove duplicate records.
- Handle missing target values.
- Handle infinite values.

### 3. Exploratory Data Analysis (EDA)
- Class distribution visualization.
- Feature distribution analysis.
- Network behavior comparison.
- Correlation heatmap.

### 4. Feature Selection
- Identify relevant input features.
- Exclude identifier and address/port columns.
- Separate features and target variable.

### 5. Data Splitting
- Reserve 5% for completely unseen evaluation.
- Split the remaining data into training and testing sets.
- Use stratified sampling.

### 6. Data Preprocessing
- Median imputation for numerical features.
- Most-frequent imputation for categorical features.
- Standard Scaling.
- One-Hot Encoding.
- Scikit-learn Pipeline and ColumnTransformer.

### 7. Machine Learning Models

The notebook implements the following classification models:

- K-Nearest Neighbors (KNN)
- Decision Tree Classifier
- Random Forest Classifier
- Tuned Random Forest Classifier

### 8. Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- Weighted F1-score
- Macro F1-score
- Confusion Matrix
- Classification Report
- ROC Curve
- ROC-AUC Score

### 9. Hyperparameter Tuning

RandomizedSearchCV is used to optimize Random Forest hyperparameters.

### 10. Final Model Selection

The best-performing model is selected based on Macro F1-score.

The selected model is saved using Joblib and evaluated on a separate unseen dataset.

## 📊 Key Highlights

- Multi-class UAV network intrusion detection.
- Comparison of multiple ML classification approaches.
- Data preprocessing using Scikit-learn pipelines.
- Random Forest hyperparameter optimization.
- Independent unseen-data evaluation.
- Model serialization using Joblib.

## 📁 Project Structure

```text
UAV-Network-Intrusion-Detection/
│
├── UAVIDS-2025.csv
│
├── UAVIDS__Classification_KNN_DT_RF_SVM_Fixed_With_Unseen_Data.ipynb
│
├── UAVIDS_Cyberattack_Classification_Model.pkl
│
├── README.md
│
└── requirements.txt
```

## 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Folder

```bash
cd UAV-Network-Intrusion-Detection
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Notebook

Open the project notebook and execute the cells sequentially.

Make sure the dataset `UAVIDS-2025.csv` is available in the project directory.

## 💾 Saved Model

The final selected classification pipeline is saved as:

`UAVIDS_Cyberattack_Classification_Model.pkl`

The saved pipeline includes preprocessing and the trained classification model.

## ⚠️ Limitations

- Model performance depends on the quality and representativeness of the dataset.
- The unseen holdout is drawn from the same dataset and does not independently establish real-world generalization.
- Further validation using real-world UAV network traffic is necessary before deployment.

## 👩‍💻 Author

**Shabna KS**

Machine Learning | Data Analytics | Python

---
⭐ If you find this project interesting, consider giving the repository a star!