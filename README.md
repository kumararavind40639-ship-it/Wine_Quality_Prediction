# 🍷 Wine Quality Prediction Using Machine Learning

## 📌 Project Overview

Wine Quality Prediction is a Machine Learning project that predicts the quality of wine based on different physicochemical properties.

This project uses a trained Machine Learning model to analyze wine characteristics and predict its quality. The model is saved as a Pickle (`.pkl`) file and can be integrated with a Flask web application.

## 🎯 Objectives

- Predict wine quality using Machine Learning.
- Analyze different chemical properties of wine.
- Build a predictive model using Python.
- Develop a user-friendly web application using Flask.
- Save and load the trained model using Pickle.

## 🛠️ Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical calculations
- **Scikit-learn** – Machine Learning algorithms
- **Pickle** – Model serialization
- **Flask** – Web application development
- **HTML & CSS** – Frontend development

## 📂 Project Structure

```text
Wine-Quality-Prediction/
│
├── app.py
├── index.html
├── Wine_Quality_Prediction.pkl
├── winequality.csv
├── requirements.txt
└── README.md
```

## ⚙️ How It Works

1. Collect the wine quality dataset.
2. Load and preprocess the dataset using Pandas.
3. Separate input features and target variables.
4. Split the dataset into training and testing sets.
5. Train a Machine Learning classification model.
6. Evaluate the model performance.
7. Save the trained model using Pickle.
8. Load the model into the Flask application.
9. Enter wine characteristics through the frontend.
10. Display the predicted wine quality.

## 🚀 Installation and Execution

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the Project Folder

```bash
cd Wine-Quality-Prediction
```

### Step 3: Install Required Libraries

```bash
pip install numpy pandas scikit-learn flask
```

### Step 4: Run the Flask Application

```bash
python app.py
```

### Step 5: Open in Browser

```text
http://127.0.0.1:5000/
```

## 📊 Machine Learning Concepts Used

- Data preprocessing
- Feature selection
- Train-test splitting
- Classification
- Model training
- Model evaluation
- Pickle model loading

## 📁 Model File

The trained Machine Learning model is stored in:

`Wine_Quality_Prediction.pkl`

This file is used to load the trained model and generate predictions without training the model every time the application runs.

## 🔮 Future Enhancements

- Improve model accuracy.
- Add more Machine Learning algorithms.
- Create an interactive dashboard.
- Deploy the application online.
- Improve the frontend user interface.

## 👨‍💻 Author

**Aravind Kumar**

Machine Learning Project – Wine Quality Prediction

## ⭐ Acknowledgement

This project is developed for learning and understanding Machine Learning concepts, Python programming, and Flask web application development.

---

⭐ If you find this project useful, please give this repository a star!
