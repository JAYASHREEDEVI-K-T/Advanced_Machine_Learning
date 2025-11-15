# 📘 Advanced Machine Learning (AML) --- Programs Repository

This repository contains a collection of Applied Machine Learning (AML)
models and recommender system algorithms implemented in Python.\
All programs are organized by algorithm type and include both
classification and regression techniques, along with collaborative and
content-based filtering models.

------------------------------------------------------------------------

## 📁 **Project Structure**

    AML/
    │
    ├── env/                        # Virtual environment folder(to be created)
    │
    ├── Adaboost_Classifier.ipynb
    ├── Adaboost_Regressor.ipynb
    │
    ├── Arima.ipynb                 # Time series forecasting
    │
    ├── Content_Based_Reco.ipynb    # Item similarity using cosine similarity
    │
    ├── Gradient_Boosting_Classifier.ipynb
    ├── Gradient_Boosting_Regressor.ipynb
    │
    ├── Item_Based_Collaborative.ipynb
    ├── User_Based_Recommender.ipynb
    ├── Model_Based_Collab.ipynb    # SVD-based collaborative filtering
    │
    ├── Random_Forest_Classifier.ipynb
    ├── Random_Forest_Regressor.ipynb
    │
    ├── XGBoost_Classifier.ipynb
    ├── XGBoost_Regressor.ipynb
    │
    ├── requirements.txt            # Dependencies for running all models

------------------------------------------------------------------------

## 📌 **Overview of Modules**

### 🔹 **1. Classification Models**

-   **Adaboost_Classifier.ipynb**
-   **Gradient_Boosting_Classifier.ipynb**
-   **Random_Forest_Classifier.ipynb**
-   **XGBoost_Classifier.ipynb**

Each notebook includes: ✔ Data preprocessing\
✔ Model training\
✔ Evaluation metrics (Accuracy, Precision, Recall, F1-score, ROC-AUC)\
✔ Visualizations (Confusion matrix, ROC curve, Feature importance)

------------------------------------------------------------------------

### 🔹 **2. Regression Models**

-   **Adaboost_Regressor.ipynb**
-   **Gradient_Boosting_Regressor.ipynb**
-   **Random_Forest_Regressor.ipynb**
-   **XGBoost_Regressor.ipynb**

Includes: ✔ Model training\
✔ MSE, RMSE, MAE, R² evaluation\
✔ Scatter plots for Actual vs Predicted\
✔ Feature importance plots

------------------------------------------------------------------------

### 🔹 **3. Recommender Systems**

-   **Content_Based_Reco.ipynb**\
    Uses cosine similarity to recommend items based on item features.

-   **Item_Based_Collaborative.ipynb**\
    Item--Item collaborative filtering (similarity between items).

-   **User_Based_Recommender.ipynb**\
    User--User collaborative filtering.

-   **Model_Based_Collab.ipynb**\
    SVD-based matrix factorization to predict missing ratings.

------------------------------------------------------------------------

### 🔹 **4. Time Series Analysis**

-   **Arima.ipynb**
    -   ARIMA forecasting\
    -   ACF/PACF plots\
    -   Train-test evaluation

------------------------------------------------------------------------

## 🛠 **Installation**

### 1️⃣ Create & activate virtual environment

    python -m venv env
    source env/bin/activate      # Mac/Linux
    env\Scripts\activate       # Windows

### 2️⃣ Install dependencies

    pip install -r requirements.txt

------------------------------------------------------------------------

## ▶️ **How to Run**

Open any `.ipynb` notebook in VS Code or Jupyter Notebook and run all
cells.

------------------------------------------------------------------------

## 📦 **Dependencies**

All major packages are already listed in **requirements.txt**.\
Typical packages include:

-   pandas\
-   numpy\
-   matplotlib\
-   seaborn\
-   scikit-learn\
-   xgboost\
-   statsmodels

------------------------------------------------------------------------

## 🎯 **Purpose of This Repository**

This collection is built to understand and compare: - Ensemble models\
- Recommender systems\
- Time series forecasting\
- Feature importance\
- Model evaluation techniques

Perfect for learning, assignment submission, or ML project references.
