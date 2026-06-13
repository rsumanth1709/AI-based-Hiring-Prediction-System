# AI-Based Hiring Prediction System

## Overview

The AI-Based Hiring Prediction System is an end-to-end Machine Learning project that predicts whether a candidate will be **Hired** or **Rejected** based on resume-related information. The project simulates a real-world AI-powered resume screening system used in HR analytics and recruitment processes.

## Project Objective

The objective of this project is to develop a machine learning model capable of assisting recruiters by analyzing candidate profiles and predicting hiring decisions based on factors such as skills, experience, education, certifications, projects, salary expectations, and AI evaluation scores.

## Dataset Description

The dataset contains 1,000+ synthetic candidate resumes with the following features:

* Resume_ID – Unique candidate identifier
* Name – Candidate name
* Skills – Technical skills
* Experience (Years) – Total years of experience
* Education – Highest qualification
* Certifications – Relevant certifications
* Job Role – Applied job position
* Salary Expectation ($) – Expected salary
* Projects Count – Number of completed projects
* AI Score (0-100) – Resume screening score
* Recruiter Decision – Target variable (Hire / Reject)

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Joblib
* Google Colab

## Project Workflow

### 1. Data Preprocessing

* Loaded dataset
* Checked dataset structure
* Handled missing values
* Encoded categorical features
* Removed unnecessary columns

### 2. Exploratory Data Analysis (EDA)

* Dataset summary statistics
* Missing value analysis
* Target variable distribution
* Correlation analysis using heatmaps

### 3. Feature Engineering

* Converted target labels into binary values
* Separated features and target variables
* Prepared data for model training

### 4. Model Training

Implemented and compared multiple machine learning algorithms:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier

### 5. Model Evaluation

Models were evaluated using:

* Accuracy Score
* Precision
* Recall
* F1-Score
* Confusion Matrix
* Classification Report

### 6. Feature Importance Analysis

Random Forest feature importance was analyzed to identify the most influential hiring factors.

### 7. Model Saving

The final trained model was saved using Joblib:

```python
joblib.dump(rf_model, 'hiring_prediction_model.pkl')
```

## Results

* Successfully built an end-to-end hiring prediction pipeline.
* Compared multiple machine learning models.
* Random Forest provided the best overall performance.
* Identified key factors influencing hiring decisions through feature importance analysis.

## Repository Structure

```text
AI-Based-Hiring-Prediction-System/
│
├── AI_Based_Hiring_Prediction_System.ipynb
├── AI-Based Hiring Prediction System.csv
├── hiring_prediction_model.pkl
├── README.md
```

## Future Improvements

* Implement NLP-based resume parsing.
* Use TF-IDF or Word Embeddings for skill extraction.
* Integrate advanced models such as XGBoost or LightGBM.
* Deploy the model using Flask or Streamlit.
* Build a complete HR analytics dashborposes.
