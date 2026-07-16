# ML-Classification-Project
Project 1:ML Classification
Overview
This project focuses on classifying handwritten digits using supervised machine learning. Two classification algorithms were trained and compared on the scikit-learn Digits dataset to determine the better-performing model.
Key Features
• Dataset: 1,797 labeled 8×8 grayscale images of handwritten digits (0–9)
• Preprocessing:
Normalized pixel values to the 0–1 range
Applied feature standardization for Logistic Regression
• Validation:
80/20 stratified train-test split
5-fold stratified cross-validation
• Models Used:
Logistic Regression
Random Forest
• Evaluation Metrics:
Accuracy
Precision
Recall
F1-score
ROC-AUC
Results
Best Model	Accuracy	F1-Score	ROC-AUC
Random Forest	96.94%	96.89%	0.9992
The Random Forest model achieved the best performance and was selected based on its cross-validation and overall evaluation metrics.
Tools and Libraries
• Python
• NumPy
• Pandas
• Matplotlib
• Scikit-learn
• Jupyter Notebook
Project Highlights
• Implemented a complete supervised machine learning workflow.
• Compared multiple classification algorithms using cross-validation.
• Evaluated model performance with multiple metrics instead of relying only on accuracy.
• Visualized results using confusion matrices, ROC curves, and prediction examples.
• Followed proper model evaluation practices by keeping the test dataset separate until final testing.
