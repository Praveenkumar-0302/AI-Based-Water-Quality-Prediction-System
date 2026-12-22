💧 AI-Based Water Quality Prediction System
📌 Project Overview

The AI-Based Water Quality Prediction System is a Machine Learning project that predicts whether water is suitable for drinking based on its physicochemical properties.

The system uses a Machine Learning classification algorithm to analyze various water quality parameters and classify water samples as Potable (Safe to Drink) or Not Potable (Unsafe to Drink).

The main objective of this project is to demonstrate how Artificial Intelligence and Machine Learning can be used to support water quality analysis and help identify potentially unsafe drinking water.

🎯 Objectives
To analyze water quality using Machine Learning techniques.
To preprocess and clean the water quality dataset.
To handle missing values using statistical techniques.
To train a Random Forest Classification model.
To predict water potability based on different water quality parameters.
To evaluate the performance of the trained model.
🛠️ Technologies Used
Programming Language: Python
Machine Learning: Scikit-learn
Data Analysis: Pandas, NumPy
Data Visualization: Matplotlib, Seaborn
Development Environment: Jupyter Notebook / Kaggle Notebook
Dataset: Kaggle – Water Potability Dataset
📊 Dataset Description

This project uses the Water Potability Dataset available on Kaggle.

The dataset contains water quality measurements and a target variable indicating whether the water sample is potable.

Input Features
Parameter	Description
pH	Measures the acidity or alkalinity of water
Hardness	Measures the concentration of calcium and magnesium
Solids	Total dissolved solids in water
Chloramines	Chloramine concentration in water
Sulfate	Sulfate concentration in water
Conductivity	Electrical conductivity of water
Organic Carbon	Organic carbon concentration
Trihalomethanes	Trihalomethane concentration
Turbidity	Measures water clarity
Target Variable
0 – Not Potable: Water is classified as unsuitable for drinking.
1 – Potable: Water is classified as suitable for drinking.

Dataset: Water Potability Dataset – Kaggle

⚙️ Project Workflow

The project follows these steps:

Data Collection: Load the water potability dataset from Kaggle.
Data Exploration: Analyze the dataset using Pandas and statistical methods.
Data Preprocessing: Identify and handle missing values using median imputation.
Feature Selection: Separate input features and the target variable.
Data Splitting: Split the dataset into training and testing sets using an 80:20 ratio.
Model Training: Train a Random Forest Classifier with 150 estimators.
Prediction: Predict water potability using the trained model.
Model Evaluation: Evaluate predictions using accuracy score, classification report, and confusion matrix.
🤖 Machine Learning Algorithm
Random Forest Classifier

This project uses the Random Forest Classification Algorithm, an ensemble learning technique that combines multiple decision trees to make predictions.

The model is configured with:

Number of estimators: 150
Random state: 42
Class weight: Balanced

The trained model predicts whether a given water sample belongs to the potable or non-potable category.

📂 Project Structure
text
AI-Based-Water-Quality-Prediction-System/
│
├── ai-based-water-quality-prediction-system.ipynb
│
└── README.md

🚀 Getting Started
1. Clone the Repository
bash
git clone https://github.com/Praveenkumar-0302/AI-Based-Water-Quality-Prediction-System.git

2. Navigate to the Project Directory
bash
cd AI-Based-Water-Quality-Prediction-System

3. Install Required Libraries
bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter kagglehub

4. Download the Dataset

Download the Water Potability dataset from Kaggle:

https://www.kaggle.com/datasets/adityakadiwal/water-potability

Place the CSV file in your working directory or update the dataset path in the notebook.

5. Run the Jupyter Notebook
bash
jupyter notebook


Open the following notebook:

ai-based-water-quality-prediction-system.ipynb

Run all cells to perform data preprocessing, model training, prediction, and evaluation.

Alternative: You can directly open the notebook in Kaggle and run it using the Kaggle environment.

📈 Model Evaluation

The trained model is evaluated using the following performance metrics:

Accuracy Score
Classification Report
Confusion Matrix

These evaluation metrics help measure the model's ability to classify potable and non-potable water samples.

🌟 Key Features
Machine Learning-based water potability prediction.
Automatic handling of missing dataset values.
Random Forest classification.
Training and testing dataset separation.
Performance evaluation using Scikit-learn.
Data analysis and visualization.
🔮 Future Enhancements
Develop a user-friendly web application using Flask or Streamlit.
Implement additional Machine Learning algorithms for comparison.
Improve model performance through hyperparameter tuning.
Integrate real-time water quality sensor data.
Provide an interactive interface for entering water quality parameters.
Deploy the prediction system as a web-based application.
⚠️ Disclaimer

This project is developed for educational and research purposes. Machine Learning predictions alone cannot certify that water is safe for human consumption. Actual drinking water safety must be confirmed through appropriate laboratory testing and applicable water quality standards.

👨‍💻 Author

Praveenkumar

GitHub: @Praveenkumar-0302

📜 License

This project is intended for educational and learning purposes. Please check the dataset's licensing terms before redistribution or commercial use.

⭐ If you find this project useful, consider giving this repository a star!
