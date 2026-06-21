# Iris Flower Classification using K-Nearest Neighbors (KNN)

## 📌 Project Overview

This project uses the famous Iris dataset to classify iris flowers into three species:

* Setosa
* Versicolor
* Virginica

The model is built using the **K-Nearest Neighbors (KNN)** algorithm from Scikit-Learn and includes data preprocessing, training, evaluation, and prediction on new flower samples.

---

## 📂 Dataset

The dataset is loaded directly from Scikit-Learn:

```python
from sklearn.datasets import load_iris
```

### Features

* Sepal Length
* Sepal Width
* Petal Length
* Petal Width

### Target Classes

* Setosa
* Versicolor
* Virginica

---

## 🛠 Technologies Used

* Python
* NumPy
* Pandas
* Scikit-Learn

---

## 🚀 Workflow

### 1. Load Dataset

```python
iris = load_iris()
X = iris.data
y = iris.target
```

### 2. Split Dataset

```python
train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42
)
```

* 80% Training Data
* 20% Testing Data

### 3. Feature Scaling

Since KNN is distance-based, feature scaling is important.

```python
StandardScaler()
```

### 4. Train KNN Model

```python
KNeighborsClassifier(
    n_neighbors=5
)
```

### 5. Make Predictions

```python
y_pred = model.predict(X_test)
```

### 6. Evaluate Model

* Accuracy Score
* Confusion Matrix
* Classification Report

```python
accuracy_score()
confusion_matrix()
classification_report()
```

### 7. Predict New Flower Species

```python
new_flower = [[5.1, 3.5, 1.4, 0.2]]
```

---

## 📊 Model Evaluation

### Accuracy

```python
acc = accuracy_score(y_test, y_pred)
```

Provides overall prediction accuracy.

### Confusion Matrix

```python
confusion_matrix(y_test, y_pred)
```

Shows correct and incorrect classifications.

### Classification Report

```python
classification_report(y_test, y_pred)
```

Includes:

* Precision
* Recall
* F1-Score
* Support

---

## 🌸 Example Prediction

Input:

```python
[5.1, 3.5, 1.4, 0.2]
```

Predicted Species:

```python
Setosa
```

---

## 📁 Project Structure

```text
Iris.ipynb
README.md
```

---

## ▶️ How to Run

### Install Dependencies

```bash
pip install numpy pandas scikit-learn
```

### Run Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
Iris.ipynb
```

and execute all cells.

---

## 📚 Concepts Demonstrated

* Supervised Machine Learning
* Classification Problems
* K-Nearest Neighbors (KNN)
* Data Scaling
* Train-Test Split
* Model Evaluation
* Real-world Prediction

---

## 🎯 Future Improvements

* Hyperparameter tuning for K value
* Cross-validation
* Visualization of decision boundaries
* Comparison with Logistic Regression, Decision Trees, and SVM
* Deploy as a web application using Streamlit

---

## 👨‍💻 Author

**Kartik Bissa**

B.Tech Student | Machine Learning Enthusiast | Learning AI and Data Science through practical projects.
