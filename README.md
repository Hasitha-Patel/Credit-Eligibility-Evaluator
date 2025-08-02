Loan Eligibility Prediction

Overview  
This project predicts whether a loan application will be approved or rejected based on applicant details using Machine Learning. The model is trained on historical loan application data and optimized using hyperparameter tuning for better accuracy.

Features  
- Data Preprocessing: Handling missing values, encoding categorical variables  
- Feature Engineering: Adding Income-to-Loan Ratio for better predictions  
- Model Training: Using Random Forest Classifier for classification  
- Hyperparameter Tuning: Optimized using GridSearchCV  
- Predictions: Making predictions on new loan applications  

Project Structure  
Loan Eligibility Prediction  
│── loan-train.csv           # Training dataset  
│── loan-test.csv            # Testing dataset  
│── loan_predictions.csv     # Final predictions  
│── loan_prediction.py       # Main script for training & prediction  
│── requirements.txt         # Dependencies  
│── README.md                # Project documentation  
│── .gitignore               # Files to ignore in Git  
