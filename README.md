# Support Vector Machine (SVM) Classification & Optimization 

##  Overview
This repository contains a Jupyter Notebook focused on building, evaluating, and optimizing a Support Vector Machine (SVM) classifier. The project covers a complete machine learning pipeline, moving from initial exploratory data analysis and visualization to complex hyperparameter tuning and model comparison. 

##  Key Machine Learning Workflows

### 1. Exploratory Data Analysis (EDA) & Visualization
* **Distributions:** Utilized histograms, box plots, and density plots to understand the spread and central tendencies of the features.
* **Correlations & Relationships:** Employed scatter plots, pair plots, and correlation matrices to uncover underlying relationships and interactions between variables.
* **Class Balance:** Visualized target class distributions to identify and account for potential dataset imbalances.

### 2. Data Preprocessing
* Handled the encoding of categorical variables to ensure compatibility with the SVM algorithm.
* Split the dataset into rigorous training and testing subsets to prevent data leakage and ensure objective evaluation.

### 3. SVM Implementation & Evaluation
* Built a foundational SVM classifier using `scikit-learn`.
* Evaluated predictive performance on unseen testing data using comprehensive classification metrics: **Accuracy, Precision, Recall, and F1-score**.
* Visualized the final classification results and decision boundaries.

### 4. Parameter Tuning & Optimization
* Conducted robust hyperparameter tuning to optimize model performance.
* Experimented with the regularization parameter (C) and compared multiple kernel types, including:
  * Linear
  * Polynomial
  * Radial Basis Function (RBF)

### 5. Analysis & Real-World Implications
* Analyzed the strengths and weaknesses of the SVM algorithm specifically in the context of this dataset's distribution.
* Discussed the practical, real-world implications of using SVMs for complex classification tasks.

##  Technologies Used
* **Python 3**
* **Jupyter Notebook**
* **Machine Learning:** `scikit-learn`, `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`
