# Student Placement Prediction 

##  Overview

This project uses Machine Learning to predict whether a student will get placed based on two key features: **CGPA and IQ**.

A Logistic Regression classification model is trained on student data to identify patterns and classify students into two categories: Placed or Not Placed.

The project is implemented using Python and Scikit-learn in Google Colab.

## Objective

To develop a binary classification model that predicts student placement outcomes using:

- **CGPA:** Cumulative Grade Point Average of a student.
- **IQ:** Intelligence Quotient of a student.

The target variable is `placement`:
- `1` – Placed
- `0` – Not Placed

## Dataset

The dataset contains 100 student records with the following attributes:

| Feature | Description |
|---|---|
| CGPA | Student's academic performance |
| IQ | Student's IQ score |
| Placement | Placement status (0 or 1) |

An unnecessary index column present in the original dataset was removed before model development.

## Project Workflow

The following steps were performed:

1. **Data Collection:** Loaded the student placement dataset using Pandas.
2. **Data Cleaning:** Inspected the dataset and removed an unnecessary column.
3. **Data Visualization:** Used scatter plots to explore the relationship between CGPA, IQ and placement outcomes.
4. **Feature Selection:** Selected CGPA and IQ as independent variables (X).
5. **Target Selection:** Selected placement as the dependent variable (y).
6. **Train-Test Split:** Divided the dataset into training and testing sets using `test_size=0.1`.
7. **Feature Scaling:** Applied StandardScaler to standardize the input features.
8. **Model Training:** Trained a Logistic Regression classification model.
9. **Model Evaluation:** Evaluated the model using accuracy score.
10. **Decision Boundary Visualization:** Visualized how the model separates placed and unplaced students in a 2D feature space.

##  Machine Learning Algorithm

**Logistic Regression**

Logistic Regression is a supervised Machine Learning algorithm used for classification problems.

In this project, it learns the relationship between CGPA, IQ and placement status to predict whether a student is likely to be placed.

##  Model Performance

| Metric | Result |
|---|---|
| Algorithm | Logistic Regression |
| Train-Test Split | 90:10 |
| Accuracy | 90% |

The model achieved an accuracy of **90%** on the test dataset.

*Note: The dataset contains only 100 records, and the test set contains approximately 10 records. Therefore, the accuracy should be interpreted with this limited test size in mind.*

##  Decision Boundary Visualization

A 2D decision boundary was plotted using `mlxtend.plotting.plot_decision_regions`.

The visualization represents:

- **Purple region:** Model predicts Not Placed (0).
- **Orange region:** Model predicts Placed (1).
- **Data points:** Actual student observations.
- **Decision boundary:** Separates the two predicted classes.

This visualization helps understand how Logistic Regression classifies students based on CGPA and IQ.

## Technologies & Libraries Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Mlxtend
- Git & GitHub

##  Repository Structure

```text
placement-prediction-ml/
│
├── placement.csv
├── placement_prediction_ml.ipynb
├── README.md
└── .gitignore
```

##  How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/anshikapathak19/placement-prediction-ml.git
   ```

2. Navigate to the project directory:

   ```bash
   cd placement-prediction-ml
   ```

3. Install the required libraries:

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn mlxtend
   ```

4. Open the notebook using Google Colab or Jupyter Notebook.

5. Run the cells sequentially to reproduce the implementation.


##  Future Improvements

- Experiment with other classification algorithms.
- Evaluate the model using a confusion matrix, precision, recall and F1-score.
- Perform cross-validation for more reliable evaluation.
- Develop a simple user interface for placement predictions.

## Disclaimer

This project is developed for educational purposes to understand the fundamentals of Machine Learning classification. Predictions based on CGPA and IQ alone should not be considered reliable measures of a student's actual employability.
