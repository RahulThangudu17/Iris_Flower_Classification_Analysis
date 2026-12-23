# Iris Flower Species Classification

## Project Overview

This project uses supervised machine learning to classify Iris flowers into three species based on their sepal and petal measurements.

The project includes data inspection, exploratory data analysis (EDA), visualizations, model training, and model evaluation using Scikit-learn.

## Dataset

The dataset is provided in `Iris.csv`.

It contains measurements for three Iris species:

- Iris-setosa
- Iris-versicolor
- Iris-virginica

### Input Features

| Feature | Description |
|---|---|
| SepalLengthCm | Sepal length in centimetres |
| SepalWidthCm | Sepal width in centimetres |
| PetalLengthCm | Petal length in centimetres |
| PetalWidthCm | Petal width in centimetres |

**Target column:** `Species`

The `Id` column is an identifier and is excluded from model training.

## Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Machine Learning Algorithm

**Logistic Regression** is used for the three-class classification task. Feature standardization is performed using `StandardScaler` within a Scikit-learn pipeline.

## Project Workflow

1. Import the required Python libraries.
2. Load the Iris dataset.
3. Inspect dataset dimensions, columns, data types, and summary statistics.
4. Check for missing values and duplicate records.
5. Explore species distribution and measurement patterns.
6. Visualize feature distributions and relationships.
7. Separate input features (`X`) and target labels (`y`).
8. Split the data into training and testing sets.
9. Train the Logistic Regression model.
10. Evaluate the model using accuracy, precision, recall, F1-score, and a confusion matrix.
11. Perform cross-validation.
12. Predict the species for a new flower sample.

## Repository Structure

```text
Iris-Flower-Classification/
├── Iris.csv
├── Iris_Flower_Classification_Analysis.ipynb
├── README.md
└── requirements.txt
```

## Installation

Install the required libraries:

```bash
pip install -r requirements.txt
```

Or install them individually:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## Run the Notebook

1. Clone or download this repository.
2. Make sure `Iris.csv` is in the same directory as the notebook.
3. Open a terminal in the project directory.
4. Start Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Iris_Flower_Classification_Analysis.ipynb`.
6. Run the notebook cells from top to bottom.

## Model Evaluation

The notebook reports:

- **Accuracy:** Overall proportion of correct predictions.
- **Precision:** Proportion of predicted class samples that are correct.
- **Recall:** Proportion of actual class samples correctly identified.
- **F1-score:** Harmonic mean of precision and recall.
- **Confusion matrix:** Counts correct and incorrect predictions by species.
- **Cross-validation:** Estimates performance across multiple data folds.

The actual scores are calculated when the notebook is executed; they are not hard-coded in this README.

## Learning Outcomes

This project demonstrates the fundamentals of:

- Exploratory Data Analysis (EDA)
- Supervised machine learning
- Multi-class classification
- Feature selection and standardization
- Training and testing data separation
- Model evaluation

## Author

Rahul Thangudu

