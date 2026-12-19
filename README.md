# Iris Flower Classification: Machine Learning Project

## 1. Project Overview

This project explores the fundamentals of machine learning through the Iris flower classification dataset.

The main objective is to build and evaluate classification models that can identify the species of an Iris flower based on its physical measurements.

Two machine learning algorithms are implemented and compared:
- Logistic Regression
- Decision Tree Classifier

This project is designed as a practical introduction to supervised learning, data preprocessing, model training, and model evaluation.

## 2. Dataset

The project uses the built-in Iris dataset provided by Scikit-learn.

The dataset contains:
- **150 samples**
- **4 numerical features**
- **3 target classes**

The four features are:
1. Sepal length
2. Sepal width
3. Petal length
4. Petal width

The three Iris species are:
- Setosa
- Versicolor
- Virginica

## 3. Objectives

The main objectives of this project are:

- Understand the basic concepts of supervised machine learning.
- Explore and visualize the Iris dataset.
- Perform exploratory data analysis (EDA).
- Split the dataset into training, validation, and testing sets.
- Apply feature scaling where appropriate.
- Train and compare Logistic Regression and Decision Tree models.
- Evaluate model performance using multiple classification metrics.
- Understand overfitting, underfitting, and generalization.

## 4. Technologies and Libraries

The project uses the following tools and Python libraries:

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## 5. Project Workflow

The project follows these main steps:

1. **Data Loading:** Load the Iris dataset using Scikit-learn.
2. **Exploratory Data Analysis:** Examine the dataset structure, descriptive statistics, and feature distributions.
3. **Data Visualization:** Create visualizations to explore relationships between different features.
4. **Data Splitting:** Divide the dataset into training, validation, and testing sets.
5. **Preprocessing:** Apply StandardScaler to the Logistic Regression pipeline.
6. **Model Training:** Train Logistic Regression and Decision Tree classifiers.
7. **Model Comparison:** Compare model performance using validation data.
8. **Model Evaluation:** Evaluate the selected model using the independent test set.

## 6. Model Evaluation

The following evaluation metrics are used:

- **Accuracy:** Measures the proportion of correctly classified samples.
- **Precision:** Measures how many positive predictions are correct.
- **Recall:** Measures how many actual positive samples are identified.
- **F1-score:** Provides a balance between precision and recall.
- **Confusion Matrix:** Shows the classification results for each Iris species.

The project also examines the relationship between training and validation performance to identify potential overfitting or underfitting.

## 7. Project Structure

```text
iris-classification/
│
├── Iris_Classification.ipynb
├── README.md
└── requirements.txt
```

## 8. How to Run

### Step 1: Clone the repository

```bash
git clone <your-repository-url>
```

### Step 2: Navigate to the project folder

```bash
cd iris-classification
```

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Start Jupyter Notebook

```bash
jupyter notebook
```

Open `Iris_Classification.ipynb` and run the notebook cells in order.

## 9. Key Learning Outcomes

Through this project, I gained practical experience in:

- Working with datasets using Pandas.
- Visualizing data with Matplotlib and Seaborn.
- Understanding the machine learning workflow.
- Building classification models using Scikit-learn.
- Applying feature scaling through a Pipeline.
- Evaluating models using multiple performance metrics.
- Understanding data leakage and model generalization.

## 10. Conclusion

This project provided a practical introduction to supervised machine learning and classification.

By implementing and comparing Logistic Regression and Decision Tree models, I explored how different algorithms approach classification problems and how their performance can be evaluated.

It also helped me develop a better understanding of the complete machine learning workflow, from data exploration to model evaluation.

---

**Author:** Jocelyn Zhu
**Project:** Iris Flower Classification  
**Language:** Python
