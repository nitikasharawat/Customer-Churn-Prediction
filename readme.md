# Customer Churn Prediction System

## 1. Project Overview
The Customer Churn Prediction System is a machine learning project designed to predict whether a telecom customer is likely to leave the company or continue using its services.

The project uses classification algorithms and a Streamlit web application to provide customer churn predictions.

## 2. Objectives
- Analyze customer data to identify churn patterns.
- Perform data cleaning and preprocessing.
- Train and compare machine learning classification models.
- Evaluate model performance using classification metrics.
- Develop an interactive web application for churn prediction.

## 3. Dataset
The project uses the IBM Telco Customer Churn dataset.

The dataset contains customer information such as:
- Gender and senior citizen status
- Tenure
- Internet and phone services
- Contract details
- Monthly and total charges
- Customer churn status

## 4. Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Streamlit
- Joblib
- JupyterLab

## 5. Machine Learning Models
The following classification algorithms were implemented:
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

Logistic Regression was selected as the best-performing model based on F1 Score.

## 6. Model Performance

| Metric | Score |
|---|---:|
| Accuracy | 80.38% |
| Precision | 64.85% |
| Recall | 57.22% |
| F1 Score | 60.80% |
| ROC-AUC | 0.836 |

## 7. Project Structure

- `project.ipynb` – Data analysis, preprocessing, model training and evaluation.
- `app.py` – Streamlit application.
- `customer_churn_model.pkl` – Saved trained machine learning pipeline.
- `requirements.txt` – Required Python libraries.
- `README.md` – Project documentation.
- `WA_Fn-UseC_-Telco-Customer-Churn.csv` – Dataset.

## 8. How to Run the Project

### Install dependencies

```bash
pip install -r requirements.txt
```

### Run the Streamlit application

```bash
streamlit run app.py
```

The application will open in your browser at `http://localhost:8501`.

Make sure `customer_churn_model.pkl` is present in the project folder before running the application.

## 9. Future Scope
- Experiment with advanced machine learning algorithms.
- Improve churn detection and model performance.
- Integrate customer segmentation.
- Develop a more comprehensive customer analytics system.

## 10. Conclusion
The project demonstrates how machine learning can be used to predict customer churn. The Streamlit application provides an interactive interface for entering customer details and obtaining churn predictions.