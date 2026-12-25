# Chronic Kidney Disease Prediction

Chronic Kidney Disease Prediction Using Machine Learning

1. Project Overview

Chronic Kidney Disease (CKD) is a health condition that affects the functioning of the kidneys. Early prediction can help identify potential risks and support timely medical evaluation.

This project aims to predict whether a person is affected by Chronic Kidney Disease or not using Machine Learning techniques.

The application takes patient medical information as input and provides a prediction through a simple and user-friendly web interface developed using Streamlit.

2. Objectives

- To predict Chronic Kidney Disease using Machine Learning.
- To analyze patient medical information.
- To preprocess and prepare the dataset for model training.
- To train and evaluate Machine Learning models.
- To develop a simple web application using Streamlit.

3. Technologies Used

Technology| Purpose
Python| Programming language
Pandas| Data manipulation
NumPy| Numerical operations
Scikit-learn| Machine Learning
Streamlit| Web application development
Jupyter Notebook| Model development and experimentation

4. Dataset Description

The dataset used in this project was downloaded from Kaggle.

Dataset Details:

- Dataset Name: Chronic Kidney Disease Dataset
- Number of Records: 401
- Number of Attributes: 26
- Target Variable: Classification
- Output Classes: CKD and Not CKD

The dataset contains patient-related medical information, including:

- Age
- Blood Pressure
- Specific Gravity
- Albumin
- Sugar
- Red Blood Cells
- Pus Cells
- Blood Glucose Random
- Blood Urea
- Serum Creatinine
- Sodium
- Potassium
- Hemoglobin
- Hypertension
- Diabetes Mellitus
- Appetite
- Anemia

Dataset Source: Kaggle

5. Data Preprocessing

The following preprocessing activities were performed:

- Handling missing values.
- Removing unnecessary columns.
- Converting categorical values into numerical values using label encoding.
- Preparing the dataset for Machine Learning.
- Splitting the dataset into training and testing sets.

6. Machine Learning Model

Machine Learning algorithms were used to train and evaluate the dataset.

The models were evaluated using training and testing data to understand their prediction performance.

Model Used: [Decision Tree classifier,Gaussian Naive Bayes,Random Forest Classifier,Support Vector Classifier,K-Nearest Neighbors]

7. Key Features

- Simple and user-friendly interface.
- Patient medical information input.
- Machine Learning-based prediction.
- Displays the prediction result.
- Streamlit-based web application.

8. Project Structure

Chronic-Kidney-Disease-Prediction/
│
├── kidney_disease.csv
├── kidney_disease_model
├── model.ipynb
├── README.md
├── requirements.txt
└── streamlit_app.py

9. Expected Output

The application predicts one of the following results based on the entered patient information:

- CKD Detected
- No CKD Detected

The output is intended for educational demonstration and is not a substitute for professional medical diagnosis.

10. Conclusion

This project demonstrates the application of Machine Learning techniques in predicting Chronic Kidney Disease using patient medical information.

It also provides practical experience in data preprocessing, model development, model evaluation, and web application development using Python and Streamlit.

11. Future Enhancements

- Improve prediction performance.
- Add more visualizations.
- Enhance the user interface.
- Explore additional Machine Learning algorithms.
- Improve the application with additional features.

