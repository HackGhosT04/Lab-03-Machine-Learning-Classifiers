# Full Lab 03: Machine Learning Classifiers

This repository contains the implementation of **Full Lab 03** from *Python Machine Learning, Chapter 3*.  
It explores and compares different machine learning classifiers using the **Iris dataset** and the **Moons dataset**, with visualization of decision boundaries.


---

## ✨ Features
The lab covers the following classifiers and techniques:

1. **Data Preparation**
   - Loads the Iris dataset
   - Splits into training and testing sets
   - Standardizes features

2. **Perceptron**
   - Trains a simple linear classifier
   - Visualizes decision regions

3. **Logistic Regression**
   - One-vs-Rest multiclass classification
   - Accuracy evaluation and decision plots

4. **Support Vector Machines (SVM)**
   - Linear SVM on standardized Iris data
   - RBF kernel SVM on the Moons dataset

5. **Decision Trees**
   - Gini criterion with max depth control
   - Visualization of decision boundaries

6. **Random Forests**
   - Ensemble of decision trees
   - Feature importance scores

7. **K-Nearest Neighbors (KNN)**
   - Euclidean distance (p=2)
   - K=5 neighbors
   - Non-linear decision boundaries

8. **Kernel SVM (RBF)**
   - Applied on the Moons dataset
   - Demonstrates non-linear separation

9. **Hyperparameter Tuning**
   - Grid Search with cross-validation for SVM
   - Compares model performance across multiple classifiers

---

## 📊 Example Output
The script prints:
- Class distribution of training data  
- Accuracy scores for each classifier  
- Best hyperparameters found via GridSearchCV  
- Feature importances for Random Forests  
- A final comparison table of classifier accuracies  

Plots include decision regions for each classifier.

---

## 🛠️ Requirements
Install dependencies before running:

```bash
pip install numpy matplotlib scikit-learn
