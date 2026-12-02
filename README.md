# Smart Support Ticket Classifier
**IEEE AI/ML Cohort One — Mid-Cohort Collaborative Project**

## Project Overview
This project is a machine learning system designed to automatically classify customer support messages into four categories: Account Access, Billing Issue, Technical Issue, and General Inquiry. 

## Workflow & Technologies
* **Data Preparation & EDA:** Handled using Pandas and Matplotlib to clean data and check category distribution.
* **Feature Extraction:** Used TF-IDF (Term Frequency-Inverse Document Frequency) to convert text into numerical features.
* **Machine Learning Model:** Logistic Regression classifier trained via Scikit-Learn.

## Model Evaluation
The Logistic Regression model achieved **1.0 (100%) Accuracy** on the testing dataset. The classification report and confusion matrix demonstrated perfect precision and recall, meaning the TF-IDF keywords successfully separated the classes without any overlap.

## Team Contributions
* **Member 1 (Muhammad Abdullah Khan):** Dataset collection, data cleaning, text preprocessing, Exploratory Data Analysis (EDA), and visualizations.
* **Member 2 (Muhammad Hammad Atif):** TF-IDF feature extraction, Logistic Regression model training, model evaluation (accuracy, classification report, confusion matrix), and building the final unseen message prediction system.
