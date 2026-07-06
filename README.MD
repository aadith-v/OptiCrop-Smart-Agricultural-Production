# 🌱 OptiCrop – Smart Agricultural Production Optimization Engine

A Machine Learning-based Crop Recommendation System developed using **Python, Flask, and Random Forest Classifier** to help farmers identify the most suitable crop based on soil nutrients and environmental conditions.

> Developed as part of the **SmartBridge AI/ML Internship Program**.

---

# 📖 Overview

OptiCrop is an intelligent web application that recommends the most suitable crop based on agricultural parameters provided by the user. The system leverages Machine Learning to analyze soil nutrients and environmental conditions, helping farmers make informed crop selection decisions.

The application combines **Exploratory Data Analysis (EDA), Machine Learning, and Flask** to provide an easy-to-use interface for generating crop recommendations.

---

# 🎯 Problem Statement

Agriculture plays a vital role in food production and economic development. Selecting the right crop based on soil characteristics and climatic conditions is essential for maximizing productivity.

Traditional crop selection often depends on experience and manual analysis, which may not always yield optimal results. OptiCrop addresses this challenge by using Machine Learning to recommend the most suitable crop based on agricultural data.

---

# 🎯 Project Objectives

- Develop an intelligent crop recommendation system using Machine Learning.
- Analyze agricultural datasets using Exploratory Data Analysis (EDA).
- Train and evaluate a Random Forest Classifier.
- Build an interactive Flask web application.
- Provide real-time crop recommendations.
- Demonstrate the practical application of Artificial Intelligence in agriculture.

---

# ✨ Features

- 🌾 Crop Recommendation using Machine Learning
- 📊 Exploratory Data Analysis (EDA)
- 🤖 Random Forest Classification Model
- 🌐 Flask Web Application
- 📱 Responsive User Interface
- ⚡ Instant Prediction
- ✔ Input Validation
- 📈 High Prediction Accuracy

---

# 🛠 Technology Stack

| Category | Technologies |
|----------|--------------|
| Programming Language | Python |
| Machine Learning | Scikit-learn, Random Forest |
| Backend | Flask |
| Frontend | HTML, CSS, JavaScript |
| Data Analysis | Pandas, NumPy, Matplotlib, Seaborn |
| Development Tools | Jupyter Notebook, Visual Studio Code, Git, GitHub |

---

# 📂 Repository Structure

```text
OptiCrop-Smart-Agricultural-Production/
│
├── 1. Brainstorming & Ideation/
├── 2. Requirement Analysis/
├── 3. Project Design Phase/
├── 4. Project Planning Phase/
├── 5. Project Development Phase/
│
│   ├── Coding & Solution.pdf
│   ├── Code-Layout, Readability and Reusability.pdf
│   ├── No. of Functional Features Included in the Solution.pdf
│   │
│   └── Source Code/
│       ├── app.py
│       ├── model.pkl
│       ├── requirements.txt
│       ├── README.md
│       ├── dataset/
│       ├── notebook/
│       ├── static/
│       └── templates/
│
├── 6. Project Testing/
├── 7. Project Documentation/
└── 8. Project Demonstration/
```

---

# 💻 Source Code Structure

```text
Source Code/
│
├── app.py
├── model.pkl
├── requirements.txt
├── README.md
│
├── dataset/
│   ├── Crop_recommendation.csv
│   ├── train.csv
│   └── test.csv
│
├── notebook/
│   ├── EDA.ipynb
│   └── train_model.ipynb
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
└── templates/
    ├── home.html
    ├── about.html
    ├── findyourcrop.html
    ├── result.html
    └── index.html
```

---

# 🖼 Application Screenshots

## 🏠 Home Page

![Home Page](8.%20Project%20Demonstration/screenshots/home-page.png)

---

## ℹ️ About Page

![About Page](8.%20Project%20Demonstration/screenshots/about-page.png)

---

## 🌾 Find Your Crop

![Find Your Crop](8.%20Project%20Demonstration/screenshots/find-crop-page.png)

---

## ✅ Crop Recommendation Result

![Crop Recommendation](8.%20Project%20Demonstration/screenshots/crop-recommendation-page.png)

---

# ⚙️ Installation & Setup

## 1. Clone the Repository

```bash
git clone https://github.com/aadith-v/OptiCrop-Smart-Agricultural-Production.git
```

## 2. Navigate to the Source Code

```bash
cd "5. Project Development Phase/Source Code"
```

## 3. Create a Virtual Environment (Recommended)

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

## 4. Install Dependencies

```bash
pip install -r requirements.txt
```

## 5. Run the Application

```bash
python app.py
```

## 6. Open in Browser

```
http://127.0.0.1:5000
```

---

# 🔄 Application Workflow

1. Launch the Flask application.
2. Navigate to **Find Your Crop**.
3. Enter:
   - Nitrogen (N)
   - Phosphorus (P)
   - Potassium (K)
   - Temperature
   - Humidity
   - pH
   - Rainfall
4. Click **Predict**.
5. The trained Random Forest model processes the input.
6. The recommended crop is displayed.

---

# 🤖 Machine Learning Model

**Algorithm Used**

- Random Forest Classifier

**Purpose**

- Crop Recommendation

The model was trained using the Crop Recommendation dataset and exported as **model.pkl**, which is integrated with the Flask backend for prediction.

---

# 📊 Dataset Information

| Attribute | Details |
|-----------|---------|
| Dataset | Crop Recommendation Dataset |
| Records | 2,200 |
| Crop Classes | 22 |
| Format | CSV |

### Input Features

- Nitrogen (N)
- Phosphorus (P)
- Potassium (K)
- Temperature
- Humidity
- pH
- Rainfall

### Output

- Recommended Crop

---

# 🧪 Testing

The application has been tested for:

- Functional Testing
- Prediction Accuracy
- User Input Validation
- End-to-End Workflow
- Local Deployment

All core functionalities were successfully verified.

---

# ⚠️ Current Limitations

- Runs on the Flask Development Server.
- Trained using a single public dataset.
- No cloud deployment.
- No user authentication.
- No weather API integration.

---

# 🚀 Future Enhancements

- Cloud Deployment
- Weather API Integration
- Fertilizer Recommendation
- Crop Disease Prediction
- Mobile Application
- Multilingual Support
- Database Integration
- User Authentication

---

# 🎥 Project Demonstration

**Demo Video**

https://drive.google.com/file/d/1q9rRaxhb_wnfTle_-BZmnWg234v0bC4c/view

---

# 👥 Team Members

- Aadith V
- Jyothi Bellamkonda
- Sabyasachi Panda
- Kasi Viswanath Manda
- Rineeka Vyshnavi Kaveti

---

# 📜 License

This project was developed for academic purposes as part of the **SmartBridge AI/ML Internship Program**.
