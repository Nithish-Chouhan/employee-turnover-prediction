Employee Turnover Prediction

This project predicts whether an employee will stay (0) or leave (1) a company using Logistic Regression.

What I Did

• Loaded the employee dataset (1,350 rows) and split it into training (80%) and testing (20%) sets.
• Built and compared three Logistic Regression models: Baseline, L1 (Lasso), and L2 (Ridge) to handle overlapping features and prevent overfitting.
• Evaluated the predictions using Accuracy, a Confusion Matrix, and a Classification Report.

Results

• Accuracy: 86% on 270 test employees.
• Correct Predictions: 130 stayed and 102 left.
• Mistakes: 15 false alarms and 23 missed leavers.
• F1-Score: 0.87 (Stayed) and 0.84 (Left).