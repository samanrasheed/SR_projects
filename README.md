#  Data Science Projects Portfolio

Welcome to my Data Science and Machine Learning Projects repository.

This repository contains three practical projects developed during my Data Science learning and internship journey. The projects cover different areas of data science, including Machine Learning, Deep Learning, Computer Vision, IT Service Management, and Time Series Forecasting.

## About Me

I am an aspiring Data Scientist with a Bachelor's degree in Software Engineering, professional Data Science training, and hands-on internship experience.

I enjoy working with data to discover patterns, build predictive models, and develop data-driven solutions for real-world problems.

### Technical Skills

* Python
* SQL
* Pandas
* NumPy
* Scikit-learn
* XGBoost
* TensorFlow
* Keras
* Machine Learning
* Deep Learning
* Computer Vision
* Exploratory Data Analysis (EDA)
* Feature Engineering
* Time Series Forecasting
* Prophet
* Data Visualization
* Matplotlib
* Seaborn

---

# Projects

## 1. Home Loan Default Prediction

###  Overview

A machine learning project focused on predicting whether a loan applicant is likely to **default on a loan** using customer application and financial history data.

The project combines multiple datasets to create a comprehensive dataset for credit-risk prediction.

###  Objectives

* Analyze customer and financial information.
* Perform data cleaning and exploratory data analysis.
* Engineer meaningful features.
* Handle class imbalance.
* Build and evaluate machine learning classification models.
* Predict potential loan default cases.

###  Datasets

The project uses several datasets, including:

* `application_train.csv`
* `bureau.csv`
* `bureau_balance.csv`
* `POS_CASH_balance.csv`

These datasets contain information about loan applications, previous credit history, credit balances, and previous cash/point-of-sale loans.

###  Methodology

```text
Data Collection
      ↓
Data Cleaning
      ↓
Exploratory Data Analysis
      ↓
Data Integration
      ↓
Feature Engineering
      ↓
Handling Class Imbalance
      ↓
Model Development
      ↓
Model Evaluation
      ↓
Loan Default Prediction
```

### Models

* Logistic Regression
* Random Forest
* XGBoost

### Results

The final XGBoost model achieved approximately:

AUC: 0.76

### Technologies

`Python` `Pandas` `NumPy` `Scikit-learn` `XGBoost` `Matplotlib` `Seaborn`

---

# 2. ABC Tech ITSM – Machine Learning & Forecasting

### Overview

An IT Service Management (ITSM) client project completed during my Data Science internship.

The project focuses on applying machine learning and time series forecasting to support IT incident management and operational decision-making.

The solution includes incident priority prediction and incident volume forecasting.

### Objectives

* Analyze historical IT service incidents.
* Understand incident and priority patterns.
* Predict incident priority using machine learning.
* Compare different classification models.
* Forecast future incident volumes.
* Generate insights to support IT service management.

### Dataset

The project involved approximately 22,000–25,000 IT incidents/tickets.

The data was analyzed to understand incident characteristics, priority distribution, and historical incident trends.

### Machine Learning Models

The following models were implemented and compared:

| Model               | Accuracy | F1-Score |
| ------------------- | -------: | -------: |
| Logistic Regression |    0.469 |    0.496 |
| Decision Tree       |    0.545 |    0.552 |
| Random Forest       |    0.577 |    0.582 |
| XGBoost             |    0.578 |    0.587 |

### Time Series Forecasting

Prophet was used to forecast future IT incident volumes based on historical time-series data.

The forecasting process included:

* Preparing historical incident data
* Analyzing trends and patterns
* Training the Prophet model
* Generating future forecasts
* Visualizing historical and forecasted incident volumes

### Potential Use Cases

* Incident priority prediction
* High-priority incident identification
* Incident volume forecasting
* Resource planning
* Operational decision-making

### Technologies

`Python` `Pandas` `NumPy` `Scikit-learn` `XGBoost` `Prophet` `Matplotlib` `Seaborn`

---

# 3. Rice Leaf Disease Detection using Deep Learning

### Overview

A deep learning and computer vision project developed to automatically identify diseases in rice leaves.

The model classifies rice leaf images into three categories:

* Leaf Smut
* Brown Spot
* Bacterial Leaf Blight

### Objectives

* Build an image classification model.
* Preprocess rice leaf images.
* Apply data augmentation.
* Develop a CNN-based classification approach.
* Experiment with MobileNetV2 and transfer learning.
* Evaluate model performance using validation metrics and a confusion matrix.

### Dataset

The dataset contains 120 images**:

| Disease               |  Images |
| --------------------- | ------: |
| Leaf Smut             |      40 |
| Brown Spot            |      40 |
| Bacterial Leaf Blight |      40 |
| Total                 |     120 |

### Deep Learning Approach

The project explored:

Convolutional Neural Network (CNN)

and

MobileNetV2 with Transfer Learning

Data augmentation was applied to increase image variation and improve model generalization.

### Evaluation

Model performance was evaluated using:

* Validation accuracy
* Confusion matrix
* Class-wise predictions

The MobileNetV2-based approach showed improved validation performance during experimentation compared with the initial CNN approach.

### Technologies

`Python` `TensorFlow` `Keras` `CNN` `MobileNetV2` `Deep Learning` `Computer Vision` `NumPy` `Matplotlib` `Seaborn` `Google Colab`

---

# Key Learning Outcomes

Through these projects, I gained practical experience in:

* Data cleaning and preprocessing
* Exploratory Data Analysis
* Feature engineering
* Handling imbalanced datasets
* Machine learning classification
* Model comparison and evaluation
* Deep learning and image classification
* Transfer learning
* Time series forecasting
* Data visualization
* Applying data science techniques to real-world problems

---

# Future Improvements

Future improvements across these projects could include:

* Hyperparameter tuning
* Advanced feature engineering
* Model explainability using SHAP
* Additional deep learning architectures
* Larger and more diverse datasets
* Improved model validation
* Model deployment using Flask or Streamlit
* Interactive dashboards for business users

---

I am currently seeking opportunities in Data Science, Machine Learning, and Data Analytics where I can apply my technical skills and continue developing as a data professional.

⭐ Feel free to explore the projects and connect with me on LinkedIn.

