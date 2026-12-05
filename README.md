# ❤️ Heart Disease Predictor | Machine Learning Project

A Machine Learning-based web application that predicts the possibility of heart disease using patient health parameters.

This project uses **Logistic Regression**, a supervised Machine Learning algorithm, to analyse user-provided medical information and generate a heart disease prediction through an interactive Streamlit interface.

## 🚀 Project Overview

Heart disease is one of the major health concerns worldwide. Early risk assessment can help individuals understand potential warning signs and seek appropriate medical evaluation.

This application allows users to enter health-related information such as age, sex, chest pain type, blood pressure, cholesterol, maximum heart rate and other clinical parameters.

The trained Machine Learning model processes the inputs and provides a prediction.

**Note:** This application is an educational Machine Learning project. It is not a medical diagnostic tool and must not replace professional medical advice.

## ✨ Features

- ❤️ Heart disease prediction using Machine Learning.
- 🤖 Logistic Regression classification model.
- 🌐 Interactive Streamlit web interface.
- 📊 User-friendly health parameter inputs.
- 🧮 Data preprocessing and feature scaling.
- 📁 Saved model and preprocessing objects.
- ⚡ Real-time prediction based on user inputs.
- 🎨 Clean and interactive frontend.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Scikit-learn | Machine Learning model and preprocessing |
| Logistic Regression | Classification algorithm |
| Streamlit | Web application frontend |
| Joblib / Pickle | Model and object serialization |

## 🧠 Machine Learning Algorithm

**Logistic Regression**

Logistic Regression is a supervised Machine Learning algorithm used primarily for classification problems.

In this project, Logistic Regression is used to classify the input health parameters and generate a heart disease prediction.

### Machine Learning Workflow

1. Load the dataset.
2. Perform data cleaning and preprocessing.
3. Handle missing values, if present.
4. Encode categorical variables.
5. Split the dataset into training and testing sets.
6. Apply feature scaling.
7. Train the Logistic Regression model.
8. Evaluate model performance.
9. Save the trained model and preprocessing objects.
10. Integrate the model into the Streamlit application.

## 📋 Input Parameters

The application accepts the following health-related parameters:

| Parameter | Description |
|---|---|
| Age | Patient's age |
| Sex | Male or Female |
| Chest Pain Type | Type of chest pain |
| Resting Blood Pressure | Blood pressure at rest |
| Cholesterol | Serum cholesterol level |
| Fasting Blood Sugar | Fasting blood sugar indicator |
| Resting ECG | Resting electrocardiogram results |
| Maximum Heart Rate | Maximum heart rate achieved |
| Exercise-Induced Angina | Angina during exercise |
| Oldpeak | ST depression induced by exercise |
| ST Slope | Slope of the peak exercise ST segment |

## 📂 Project Structure

```text
Heart-Disease-Predictor/
│
├── app.py
├── Logistic_Regression_Heart.pkl
├── scaler.pkl
├── columns.pkl
├── requirements.txt
└── README.md
```

*Note: Update filenames and folder structure if your repository uses different names.*

## ⚙️ Installation and Setup

Follow these steps to run the application locally.

### 1. Clone the Repository

```bash
git clone https://github.com/WinMoneyGaming/Heart-Disease-Predictor.git
```

### 2. Navigate to the Project Folder

```bash
cd Heart-Disease-Predictor
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

### 4. Install Required Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Streamlit Application

```bash
streamlit run app.py
```

The application will open in your browser, usually at:

```text
http://localhost:8501
```

## 📦 Requirements

Your `requirements.txt` should contain the libraries used by your application. For example:

```text
streamlit
pandas
numpy
scikit-learn
joblib
```

Use the exact compatible package versions from your development environment when preparing the final requirements file.

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Understanding supervised Machine Learning.
- Implementing Logistic Regression.
- Data preprocessing and feature engineering.
- Handling numerical and categorical features.
- Feature scaling using Scikit-learn.
- Saving and loading trained ML models.
- Integrating Machine Learning models with Streamlit.
- Building an interactive ML prediction application.

## 🔮 Future Improvements

- Add more Machine Learning algorithms for comparison.
- Display prediction probability.
- Improve model evaluation with accuracy, precision, recall and F1-score.
- Add visualizations for health parameters.
- Improve the user interface.
- Deploy the application online.
- Add model explainability using SHAP.

## 👨‍💻 Developer

**Ravinder Verma**

MCA – Artificial Intelligence and Machine Learning

- **GitHub:** https://github.com/WinMoneyGaming/
- **Project Repository:** https://github.com/WinMoneyGaming/Heart-Disease-Predictor
- **LinkedIn:** https://www.linkedin.com/in/ravinder-verma-01854742a/

## ⭐ Support

If you find this project useful, please consider giving it a ⭐ on GitHub.

---

**Built with ❤️ using Python, Machine Learning and Streamlit.**
