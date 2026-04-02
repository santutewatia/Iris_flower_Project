# Iris Flower Classification using Machine Learning

#### KNN | Logistic Regression | Naive Bayes | Classification Project

#### 📌 Project Overview

This project focuses on building a Machine Learning classification system to automatically identify the species of Iris flowers based on their physical measurements.

A botanical research center aims to replace manual identification (which is time-consuming and error-prone) with an automated ML-based solution.

#### 🎯 Problem Statement

Botanists currently identify Iris species manually using sepal and petal measurements.

👉 Objective:
Build and compare multiple ML models to predict the species of an Iris flower based on its features and recommend the best-performing model.

#### 📊 Dataset Description

The dataset contains 150 samples across 3 balanced classes:
| Feature       | Description                            |
| ------------- | -------------------------------------- |
| SepalLengthCm | Length of sepal (cm)                   |
| SepalWidthCm  | Width of sepal (cm)                    |
| PetalLengthCm | Length of petal (cm)                   |
| PetalWidthCm  | Width of petal (cm)                    |
| Species 🎯    | Target (Setosa, Versicolor, Virginica) |

#### ⚠️ Note
The dataset is small, clean, and balanced, so models perform very well
Real-world datasets are usually noisy, imbalanced, and complex
To simulate real-world difficulty:
👉 Model trained on 50% data and tested on full dataset

#### 🧹 Data Preprocessing

✔ Checked for missing values (none found)
✔ Verified dataset balance
✔ Feature scaling applied (for KNN)
✔ Train-test split (50% training)

#### ⚙️ Models Implemented
🔹 1. K-Nearest Neighbours (KNN)
Distance-based classification
Sensitive to scaling
🔹 2. Logistic Regression
Linear classifier
Works well for multiclass classification
🔹 3. Naive Bayes
Probabilistic classifier
Fast and efficient

#### 📈 Model Evaluation

Models were evaluated using:

Accuracy Score
Confusion Matrix
Classification Report (Precision, Recall, F1-score)

#### 🔍 Key Insights

🌸 Petal length & width are the most important features
📊 Setosa is easily separable from other species
⚖️ Balanced dataset leads to high model accuracy
📉 Simple models perform very well on clean datasets

#### 🛠 Tech Stack
Python
Pandas
NumPy
Scikit-learn
Matplotlib
Seaborn

##### 🏁 Conclusion

This project demonstrates how Machine Learning can automate plant classification, making the process faster, more accurate, and scalable.
