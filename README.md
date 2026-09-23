# 🚢 Titanic Survival Prediction

A Machine Learning project that predicts whether a passenger survived the Titanic disaster using the **Gaussian Naive Bayes** algorithm.

## 📌 Project Overview

The goal of this project is to build a classification model that predicts passenger survival based on the available Titanic dataset features.

The project includes:

* Training a Gaussian Naive Bayes classifier
* Evaluating the model on test data
* Hyperparameter tuning using `GridSearchCV`
* Comparing the default model with the tuned model

## 📊 Dataset

The project uses the **Titanic dataset**, which contains information about passengers and whether they survived the disaster.

The target variable represents passenger survival:

* `0` → Did not survive
* `1` → Survived

## 🤖 Model

### Gaussian Naive Bayes

The main classification algorithm used in this project is **Gaussian Naive Bayes (`GaussianNB`)**.

Two versions of the model were evaluated:

1. Default Gaussian Naive Bayes
2. Gaussian Naive Bayes with hyperparameter tuning

## ⚙️ Hyperparameter Tuning

`GridSearchCV` was used to find the best value for the `var_smoothing` parameter.

Configuration:

* Cross-validation: **5-Fold**
* Parameter: `var_smoothing`
* Best value: **1e-05**

## 📈 Results

| Model                               | Test Accuracy |
| ----------------------------------- | ------------: |
| Gaussian Naive Bayes (Default)      |    **78.48%** |
| Gaussian Naive Bayes + GridSearchCV |    **79.37%** |

The tuned model achieved a higher test accuracy than the default Gaussian Naive Bayes model.

## 🛠️ Technologies

* Python
* NumPy
* Pandas
* Scikit-learn
* Jupyter Notebook
* Google Colab

## 📁 Project Structure

```text
Naive-Bayes-Titanic/
│
├── NaiveBayes.ipynb
├── Titanic_Analysis.ipynb
└── README.md
```

## 🚀 How to Run

Clone the repository:

```bash
git clone https://github.com/mitil31/Naive-Bayes-Titanic.git
```

Open the project:

```bash
cd Naive-Bayes-Titanic
```

Then open the notebooks using **Jupyter Notebook** or **Google Colab**.

## 🎯 Key Takeaway

This project demonstrates how **Gaussian Naive Bayes** can be used for a binary classification problem and how **hyperparameter tuning with GridSearchCV** can improve model performance.

The tuned model achieved a test accuracy of **79.37%**.

## 🤝 AI Disclosure

This README was written with assistance from **OpenAI's ChatGPT**. The project code, experiments, and results are my own work.
