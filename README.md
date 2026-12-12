# Telco Churn Prediction

A Machine Learning project focused on analyzing and predicting customer churn in the telecommunications industry using Python and Scikit-learn.

The goal is to explore customer data, identify churn patterns and compare different classification algorithms to predict whether customers are likely to leave a telecommunications company.

## Project Overview

Customer churn is a major challenge in the telecommunications industry. Understanding why customers leave can help companies improve retention strategies and make better business decisions.

This project explores the Telco Customer Churn dataset and implements two classification algorithms:

- Logistic Regression
- K-Nearest Neighbors (K-NN)

The models are evaluated and compared using different classification metrics.

## Technologies Used

- **Python** – Programming language.
- **Pandas** – Data manipulation and analysis.
- **Seaborn** – Statistical data visualization.
- **Matplotlib** – Data visualization.
- **Scikit-learn** – Data preprocessing, machine learning and model evaluation.
- **Jupyter Notebook** – Interactive development and analysis.

## Project Structure

```text
telco-churn-prediction/
│
├── data/
│   └── Telco-Customer-Churn.csv
│
├── notebooks/
│   └── telco_churn_analysis.ipynb
│
├── .gitignore
├── README.md
└── requirements.txt
```

## Project Workflow

### 1. Data Loading and Inspection

- Load the Telco Customer Churn dataset.
- Inspect data types and dataset structure.
- Generate descriptive statistics.

### 2. Exploratory Data Analysis (EDA)

- Analyze customer churn distribution.
- Visualize the target variable.
- Explore patterns and potential class imbalance.

### 3. Data Preprocessing

- Encode categorical variables.
- Separate features and target variables.
- Split the dataset into training (80%) and testing (20%) sets.
- Standardize numerical features using StandardScaler.
- Use stratified sampling to preserve class proportions.

### 4. Model Training

Train and compare two classification algorithms:

**Logistic Regression**

- Maximum iterations: 1000.

**K-Nearest Neighbors (K-NN)**

- Number of neighbors: 5.

### 5. Model Evaluation

Evaluate model performance using:

- Accuracy
- Precision
- Recall
- F1-score
- Classification Report
- Confusion Matrix

Both models are evaluated using the same test dataset.

## Installation

Clone the repository:

```bash
git clone https://github.com/marcmera/telco-churn-prediction.git
cd telco-churn-prediction
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Dataset

The project uses the Telco Customer Churn dataset.

Place the CSV file inside the `data/` directory:

```text
data/Telco-Customer-Churn.csv
```

The dataset must be available before running the notebook.

## Running the Project

Open the notebook:

```text
notebooks/telco_churn_analysis.ipynb
```

You can run it using Jupyter Notebook or Visual Studio Code with the appropriate Python environment and Jupyter kernel selected.

## Future Improvements

- Improve categorical feature encoding.
- Address class imbalance.
- Optimize model hyperparameters.
- Experiment with additional classification algorithms.
- Apply cross-validation.
- Perform feature importance analysis.
- Improve churn detection performance.

## Author

**Marc Mera**

A Machine Learning project focused on exploring data analysis, preprocessing and classification algorithms using Python and Scikit-learn.
