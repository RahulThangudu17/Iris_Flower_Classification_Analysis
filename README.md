# Iris Flower Classification using Machine Learning

## Project Overview
This project explores the Iris flower dataset and trains a supervised machine-learning 
classifier to predict one of three species: Iris-setosa, Iris-versicolor, or Iris-virginica.

## Dataset
The dataset contains four measurements:
- Sepal length (cm)
- Sepal width (cm)
- Petal length (cm)
- Petal width (cm)

The `Species` column is the target label. The `Id` column is an identifier and is not used 
as a model feature.

## Technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## Model
Logistic Regression with feature standardization in a Scikit-learn pipeline.

## Workflow
1. Load and inspect the dataset.
2. Check missing values and duplicate rows.
3. Perform exploratory data analysis and visualizations.
4. Split the data into training and testing sets.
5. Train the classification model.
6. Evaluate with accuracy, precision, recall, F1-score, confusion matrix, and cross-validation.
7. Predict the species of a new flower.

## Run the project
Install dependencies:

```bash
pip install -r requirements.txt
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `Iris_Flower_Classification_Analysis.ipynb` and run the cells from top to bottom.
Keep `Iris.csv` in the same project folder.

## Author
Rahul Thangudu
