# Breast Cancer Classification using K-Nearest Neighbors (KNN)

**Name:** Satyam  
**Registration Number:** 23BAI10557  
**Application Number:** IN26011304  

## Objective
The objective of this project is to develop a machine learning model to predict whether a breast tumor is Malignant (M) or Benign (B) based on diagnostic measurements. The model uses the K-Nearest Neighbors (KNN) classification algorithm to classify the tumors accurately based on the given features.

## Dataset Link
The dataset used in this assignment is the **Breast Cancer Wisconsin Diagnostic Dataset**.
You can download the dataset from Kaggle:
[Breast Cancer Wisconsin Diagnostic Dataset on Kaggle](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data)

*Note: The dataset itself is not included in this repository. Please download `data.csv` from the link above and place it in the same directory as the notebook.*

## Libraries Used
- **Pandas:** For data loading, manipulation, and analysis.
- **NumPy:** For numerical operations.
- **Scikit-Learn (sklearn):** For data splitting, scaling (StandardScaler), developing the KNN model, and model evaluation metrics.
- **Matplotlib & Seaborn:** For generating data visualizations (e.g., the confusion matrix).

## Methodology
1. **Data Understanding:** The dataset is loaded using Pandas. We explored the first five records and identified numerical features and the target variable (`diagnosis`).
2. **Data Preprocessing:** 
   - Unnecessary columns like `id` and `Unnamed: 32` were removed.
   - The target variable (`diagnosis`) was encoded mapping 'M' to 1 and 'B' to 0.
   - The dataset was split into 80% training data and 20% testing data.
   - Feature values were standardized using `StandardScaler` to ensure all features contribute equally to the distance calculation.
3. **Model Development:** A K-Nearest Neighbors (KNN) classifier was trained using an initial value of K=5.
4. **Model Evaluation:** The trained model was evaluated on the test set using accuracy, precision, recall, and F1-score. A confusion matrix was also generated to visualize the model's predictive performance.

## Results
The KNN classifier demonstrated excellent performance on the test dataset:
- **Accuracy Score:** High overall accuracy indicating reliable predictions.
- **Precision:** Strong precision showing that the model has a low rate of false positives.
- **Recall:** High recall, which is crucial in medical diagnosis, meaning the model effectively identifies most malignant tumors.
- **F1-Score:** A balanced F1-score confirms the robustness of the model.

*(Specific values are generated when running the Jupyter Notebook).*

## Conclusion
In this project, a K-Nearest Neighbors (KNN) classification model was successfully developed to predict breast cancer diagnosis. 

**Importance of Feature Scaling:** Feature scaling (standardization) was vital for this project. Because KNN is a distance-based algorithm (computing Euclidean distance), features with larger numerical ranges would disproportionately dominate the results. Scaling ensures that all features are treated equally.

**Limitation of the KNN Algorithm:** One major limitation of KNN is its high computational cost during the prediction phase. As a "lazy learner," it doesn't build a mathematical model during training; rather, it calculates the distance between the new instance and every single training point, making it slow and memory-intensive for very large datasets.
