# Social Network Ads – Customer Purchase Prediction

## 1. Project Overview

The **Social Network Ads – Customer Purchase Prediction** project is a Machine Learning classification project that aims to predict whether a customer will purchase a product after viewing an advertisement on a social networking platform.

In today's digital marketing world, companies spend a significant amount of money on online advertisements. Understanding customer behavior helps businesses identify potential customers and improve their advertising strategies.

In this project, we use customer information such as Gender, Age, and Estimated Salary to predict purchasing decisions using Machine Learning algorithms.

The main objective is to implement and compare two classification algorithms:
- Logistic Regression
- K-Nearest Neighbors (KNN)

---

## 2. Project Objectives

The major objectives of this project are:

- To understand customer purchasing behavior.
- To perform Exploratory Data Analysis (EDA).
- To visualize relationships between different features.
- To preprocess categorical and numerical data.
- To apply One-Hot Encoding.
- To perform Feature Scaling.
- To train classification models.
- To evaluate and compare model performance.
- To identify which algorithm performs better on the given dataset.

---

## 3. Dataset Description

The Social Network Ads dataset contains customer information and their purchasing decisions.

**Dataset Features:**

| Feature | Description |
|---|---|
| User ID | Unique identification number of each customer |
| Gender | Gender of the customer |
| Age | Age of the customer |
| EstimatedSalary | Estimated annual salary of the customer |
| Purchased | Target variable indicating purchase status |

**Target Variable:**
- 0 = Customer did not purchase the product.
- 1 = Customer purchased the product.

---

## 4. Technologies and Libraries Used

The following tools and libraries are used in this project:

| Technology | Purpose |
|---|---|
| Python | Programming language |
| NumPy | Numerical operations |
| Pandas | Data manipulation and analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| Scikit-learn | Machine Learning implementation |
| Jupyter Notebook | Development environment |
| GitHub | Project version control and hosting |

---

## 5. Exploratory Data Analysis (EDA)

Exploratory Data Analysis is performed to understand the dataset, identify patterns, and discover relationships between different variables.

The following analysis and visualizations are performed:

### 5.1 Gender Distribution
A Count Plot is used to understand the distribution of male and female customers.

### 5.2 Age Analysis
Age distribution is analyzed to understand the age groups present in the dataset.

### 5.3 Gender vs Age
A Bar Plot is used to compare the average age of male and female customers.

### 5.4 Age vs Purchased
The relationship between customer age and purchasing decisions is explored.

### 5.5 Estimated Salary Analysis
Salary distribution is analyzed to understand the salary range of customers.

---

## 6. Data Preprocessing

Data preprocessing is an important step before applying Machine Learning algorithms.

The following preprocessing techniques are applied:

### 6.1 Train-Test Split

The dataset is divided into training and testing sets.

- Training data is used to train the model.
- Testing data is used to evaluate model performance on unseen data.

### 6.2 One-Hot Encoding

One-Hot Encoding is used to convert categorical data into numerical format.

The Gender feature is categorical, so OneHotEncoder is applied to make it suitable for Machine Learning algorithms.

### 6.3 Feature Scaling

Feature Scaling is used to bring numerical features into a similar scale.

StandardScaler is applied to standardize numerical features.

It transforms the data so that:
- Mean = 0
- Standard Deviation = 1

Feature scaling is particularly important for distance-based algorithms such as KNN and also benefits Logistic Regression.

---

## 7. Machine Learning Algorithms

Two supervised Machine Learning classification algorithms are implemented.

### 7.1 Logistic Regression

Logistic Regression is a supervised Machine Learning algorithm mainly used for classification problems.

It predicts the probability of a customer belonging to a particular class.

In this project, it is used to predict whether a customer will purchase a product or not.

### 7.2 K-Nearest Neighbors (KNN)

K-Nearest Neighbors is a supervised Machine Learning algorithm used for classification and regression.

It predicts the class of a new data point based on the majority class of its nearest neighboring data points.

In this project, KNN is used to classify customer purchasing behavior based on customer features.

---

## 8. Model Evaluation

After training both algorithms, predictions are generated using the test dataset.

The models are evaluated using:

- Accuracy Score
- Confusion Matrix
- Classification Report

These evaluation metrics help us understand how well the models classify customer purchasing behavior.

---

## 9. Model Comparison

Both Logistic Regression and K-Nearest Neighbors are trained and evaluated using the same dataset and test data.

The accuracy scores of both models are compared to understand their performance.

**Observation:**

K-Nearest Neighbors (KNN) achieved better accuracy than Logistic Regression in this particular project.

This indicates that KNN performed better on the given test dataset.

However, model performance depends on the dataset, preprocessing techniques, and evaluation metrics.

---

## 10. Key Learning Outcomes

Through this project, I learned:

- How to perform Exploratory Data Analysis.
- How to analyze categorical and numerical features.
- How to visualize data using Matplotlib and Seaborn.
- How to perform One-Hot Encoding.
- How to apply StandardScaler.
- How to split data into training and testing sets.
- How to implement Logistic Regression.
- How to implement K-Nearest Neighbors.
- How to evaluate classification models.
- How to compare different Machine Learning algorithms.

---

## 11. Conclusion

This project demonstrates how Machine Learning can be applied to understand customer purchasing behavior and predict purchase decisions based on customer information.

By implementing Logistic Regression and K-Nearest Neighbors, we compared two classification algorithms on the same dataset.

Based on the obtained accuracy scores, KNN performed better than Logistic Regression in this experiment.

This project helped me understand the complete Machine Learning workflow, from data preprocessing and feature scaling to model training and evaluation.

---

## 12. Future Improvements

The project can be extended by:

- Implementing Decision Tree and Random Forest classifiers.
- Applying Hyperparameter Tuning.
- Using Cross-Validation.
- Comparing additional evaluation metrics.
- Improving model performance through feature selection.

---

## 13. Author

**Neha Khodwal**

Data Science Trainer | Python Developer | Machine Learning Enthusiast



 
