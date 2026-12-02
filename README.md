# Smart Support Ticket Classifier
**IEEE AI/ML Cohort One — Mid-Cohort Collaborative Project**

## 1. Project Title
Smart Support Ticket Classifier

## 2. Project Overview
This project is a machine learning application designed to automatically classify customer support messages into four distinct categories: Account Access, Billing Issue, Technical Issue, and General Inquiry. 

## 3. Problem Statement
Companies receive hundreds of customer support messages daily. Manually reading, routing, and categorizing these tickets is slow, tedious, and resource-intensive. An automated system is required to instantly identify the category of a customer message to improve response times and team efficiency.

## 4. Objectives
* Clean and preprocess raw support ticket text data.
* Perform Exploratory Data Analysis (EDA) to understand category distributions.
* Convert raw text into numerical features using TF-IDF.
* Train a machine learning model to accurately classify the tickets.
* Develop a working prediction function to categorize brand-new, unseen messages.

## 5. Dataset Source
We constructed a custom, curated dataset (`support_tickets.csv`) specifically for this project. It was designed to simulate real-world SaaS and e-commerce helpdesk inquiries across the four target categories, including intentional formatting inconsistencies to test our data cleaning pipeline.

## 6. Technologies Used
* **Python:** Main programming language
* **Pandas & NumPy:** Data handling and numerical operations
* **Matplotlib & Seaborn:** Data visualization
* **Scikit-learn:** Machine learning and model evaluation
* **TF-IDF:** Text feature extraction

## 7. Project Workflow
1. Dataset Collection & Preparation
2. Data Cleaning & Preprocessing (Handling missing values, lowercasing, removing noise)
3. Exploratory Data Analysis (EDA) & Visualizations
4. Text Feature Extraction (TF-IDF Vectorization)
5. Model Training (80/20 Train-Test Split)
6. Model Evaluation
7. Prediction System for Unseen Messages

## 8. Machine Learning Model Used
**Logistic Regression.** We selected this model because it is highly efficient and performs exceptionally well on multi-class text classification tasks where features are represented by word frequencies and weights.

## 9. Model Evaluation Results
The model performed flawlessly, achieving **1.0 (100%) Accuracy** on the testing dataset. Both the classification report (perfect 1.0 precision and recall) and the confusion matrix confirmed that the model perfectly separated the classes with zero misclassifications.

## 10. How to Run the Notebook
1. Open the `support_ticket_classifier.ipynb` notebook in Google Colab.
2. Ensure the `support_tickets.csv` dataset is available in your Colab session.
3. Click **Runtime > Run all** in the top menu to execute the entire pipeline, from data cleaning to the final predictions on unseen messages.

## 11. Team Member Names and Roles
* **Member 1:** Muhammad Abdullah Khan (Data Preparation and Analysis)
* **Member 2:** Muhammad Hammad Atif (Machine Learning and Evaluation)

## 12. Individual Contributions
* **Muhammad Abdullah Khan:** Handled dataset collection, data cleaning (dropping missing values, removing duplicates, standardizing labels, text preprocessing), Exploratory Data Analysis (EDA), and generated category distribution visualizations.
* **Muhammad Hammad Atif:** Implemented TF-IDF feature extraction, trained the Logistic Regression classification model, generated all model evaluation metrics (accuracy score, classification report, confusion matrix heatmap), and built the working prediction function to test unseen messages.
* 
