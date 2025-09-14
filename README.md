# ❤️ Heart Disease Predictor: A Data-Driven Stethoscope ❤️

## 🩺 **Welcome, Data Scientists & Health Heroes\!** 🩺

Ever wished you could look into the future and predict health outcomes? Well, you've just found the next best thing\! This project takes you deep into the heart of the matter, using a comprehensive dataset to build a machine learning model that can predict the presence of heart disease.

This isn't your typical clinical trial report. We're going to check the vital signs of this dataset, diagnose the key risk factors, and build an AI that acts like a digital doctor. So, grab your lab coat, and let's get to the heart of it\!


## 🎯 **The Diagnosis (Our Project Goal)** 🎯

Our primary objective is to develop a robust classification model that can accurately predict whether a patient has heart disease. We'll start with a raw dataset, perform a thorough Exploratory Data Analysis (EDA), preprocess the data with surgical precision, and train multiple models to find the most accurate predictor.

-----

## 📂 **What's in the Medical Kit?** 📂

  * **`Heart Disease Prediction (Classification)(EDA Without Pipeline) .ipynb`**: The full diagnostic report\! This notebook walks through a detailed, manual EDA and preprocessing journey. Perfect for understanding every beat of the data.
  * **`Heart Disease Prediction (Classification).ipynb`**: The streamlined procedure\! This notebook uses `scikit-learn` Pipelines to efficiently preprocess the data and train the models.
  * **`README.md`**: You are here\! Your guide to this life-saving (and data-driven) operation.

-----

## 🗺️ **The Patient Journey: A Step-by-Step Analysis** 🗺️

Here's a look at the clinical pathway we followed to build our predictive model, as detailed in your notebooks:

### 1\. **Patient Admittance (Data Loading & Initial Checks)**

We start by importing our essential medical instruments: `pandas`, `numpy`, `seaborn`, and the full suite of `scikit-learn` tools. We use the Kaggle API to bring in the patient data from the `heart_disease_uci.csv` file.

### 2\. **Vital Signs (Exploratory Data Analysis - EDA)**

Before making any predictions, we need to understand our patient data. We perform a full check-up:

  * **Dataset Overview:** We check the shape, features, and sample size (920 patients, 14 features).
  * **Missing Values:** We identify a significant number of missing values (1759 in total\!) across columns like `ca`, `slope`, and `thal` which need to be addressed.
  * **Target Variable Analysis:** The original target `num` ranges from 0 (no disease) to 4. We transform this into a simple binary target: **0 for "No Disease"** and **1 for "Disease"**. This results in a fairly balanced dataset (44.7% No Disease vs. 55.3% Disease), which is great for training our models.
  * **Data Visualization:** We create distributions, box plots, and count plots to visualize how features like **age**, **max heart rate (thalch)**, and **chest pain type (cp)** correlate with the presence of heart disease.

### 3\. **The Treatment Plan (Data Preprocessing)**

With our diagnosis in hand, we prep the data for surgery (modeling\!):

  * **Imputation:** We fill missing numerical values with the **mean** and categorical values with the **mode**. This ensures our models have a complete dataset to learn from.
  * **Categorical Encoding:** We convert categorical features like `sex`, `cp`, and `thal` into numerical format using **One-Hot Encoding**.
  * **Feature Scaling:** We standardize all numerical features using `StandardScaler` to ensure they are on the same scale, which is crucial for models like Logistic Regression.
  * **Pipeline Creation:** In the second notebook, we build an efficient `Pipeline` to combine all these preprocessing steps into a single, clean workflow.

### 4\. **The Operation (Model Training & Evaluation)**

It's time for the main event\! We train and evaluate two powerful classification models:

  * **Logistic Regression:** A reliable, interpretable linear model.
  * **Random Forest Classifier:** A powerful ensemble model known for its high accuracy.

-----

## 💡 **The Prognosis (Our Key Findings\!)** 💡

After running our models and analyzing the results, here's what we found:

  * **Random Forest is the Star Surgeon:** The **Random Forest Classifier** was the top performer, achieving an impressive **Accuracy of 84.78%** on the test set\!
  * **Key Risk Factors:** Our EDA revealed critical insights:
      * **Age Matters:** Older patients are more likely to have heart disease.
      * **Max Heart Rate is a Key Indicator:** Patients with heart disease tend to have a lower maximum heart rate.
      * **Chest Pain is Telling:** "Asymptomatic" chest pain was strongly correlated with the presence of heart disease.
      * **Gender Differences:** Males showed a higher prevalence of heart disease in this dataset.

-----

## 🚀 **Ready to Run Your Own Clinic?** 🚀

Want to dive into the data yourself? Follow these simple steps:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/heart-disease-prediction-classification-.git
    ```
2.  **Navigate to the project directory:**
    ```bash
    cd heart-disease-prediction-classification-
    ```
3.  **Open either Jupyter Notebook** (`Heart Disease Prediction (Classification).ipynb` is recommended for the streamlined version) and run the cells\!

-----

**Stay healthy, and happy coding\!**
