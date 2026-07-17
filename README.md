# ❤️ Heart Attack Prediction using Machine Learning

## 📌 Project Overview

The **Heart Attack Prediction** project is a Machine Learning application that predicts the likelihood of a heart attack based on a patient's medical information. The model analyzes various health parameters and classifies the patient as **Low Risk** or **High Risk**. The application is deployed using **gradio**, providing an interactive and user-friendly interface.

---

## ✨ Features

- Predicts heart attack risk using Machine Learning.
- User-friendly Streamlit web application.
- Accepts patient health information through an interactive interface.
- Displays prediction result with confidence score.
- Provides personalized health recommendations.
- Uses a trained Random Forest Classifier.
- Data preprocessing using StandardScaler.

---

## 📊 Dataset

The dataset contains the following patient health parameters:

- Age
- Gender
- Chest Pain Type
- Resting Blood Pressure
- Cholesterol
- Fasting Blood Sugar
- Resting ECG
- Maximum Heart Rate Achieved
- Exercise-Induced Angina
- ST Depression (Oldpeak)
- Slope of ST Segment
- Number of Major Vessels (CA)
- Thalassemia
- Target (Heart Attack Risk)

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- gradio
- Joblib
- Pickle

---

## 🤖 Machine Learning Workflow

1. Data Collection
2. Data Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Scaling
5. Model Training
6. Model Evaluation
7. Model Saving
8. gradio Deployment

---

## 📂 Project Structure

```
Heart_Attack_Prediction/
│── heart_attack_model.pkl
│── scaler.pkl
│── README.md
│── Heart.csv
└── heart_attack_prediction.ipynb
```

---

## 🚀 Installation

### Clone the repository

```bash
git clone https://github.com/your-username/Heart_Attack_Prediction.git
```

### Navigate to the project folder

```bash
cd Heart_Attack_Prediction
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Run the application

```bash
streamlit run app.py
```

---

## 🌳 Model Used

- **Random Forest Classifier**

The model was trained after preprocessing and feature scaling to improve prediction accuracy.

---

## 📥 Input Features

| Feature | Description |
|---------|-------------|
| Age | Patient's age |
| Sex | Male/Female |
| Chest Pain Type | Type of chest pain |
| Resting Blood Pressure | Blood pressure at rest |
| Cholesterol | Serum cholesterol level |
| Fasting Blood Sugar | Blood sugar level |
| Resting ECG | Electrocardiographic results |
| Maximum Heart Rate | Maximum heart rate achieved |
| Exercise-Induced Angina | Presence of angina during exercise |
| Oldpeak | ST depression induced by exercise |
| Slope | Slope of peak exercise ST segment |
| CA | Number of major vessels |
| Thal | Thalassemia type |

---

## 📈 Prediction Output

The application predicts:

- ✅ Low Risk of Heart Attack
- ⚠️ High Risk of Heart Attack

It also provides:

- Prediction confidence score
- Personalized health recommendations
- Preventive lifestyle suggestions

---

## 🔮 Future Improvements

- Deep Learning-based prediction models
- Real-time health monitoring integration
- Doctor appointment recommendation system
- Medical report upload support
- Explainable AI (SHAP/LIME)
- Cloud deployment (Streamlit Community Cloud)

---

## 📦 Requirements

```
gradio
pandas
numpy
scikit-learn
joblib
```

---

## 👩‍💻 Author

**Baisani Taruni**  
B.Tech CSE (DS)  
NRI Institute of Technology

---

## ⭐ Support

If you found this project useful, please **⭐ Star** this repository and share your feedback!
