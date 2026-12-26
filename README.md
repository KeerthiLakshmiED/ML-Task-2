**📊 Customer Churn Prediction using Logistic Regression**

**🚀 Project Overview**

This project uses machine learning to predict whether a telecommunications customer is likely to leave (churn) the service. It uses the Telco Customer Churn dataset and a Logistic Regression classification model.

**🎯 Objective**

To build a binary classification model that predicts customer churn (Yes or No) using selected customer account and service-related features.

**📁 Dataset**

The notebook reads a CSV file containing Telco customer information.

**Expected dataset filename in the notebook:**

WA_Fn-UseC_-Telco-Customer-Churn - WA_Fn-UseC_-Telco-Customer-Churn.csv

The dataset should be placed in the same working environment or the file path in the notebook should be updated. The notebook currently uses a Google Colab-style /content/ path.

**🧩 Features Used**

The model uses the following input features:
- tenure
- MonthlyCharges
- TotalCharges
- Contract
- InternetService
- PaymentMethod
Target variable: Churn
- Yes is encoded as 1
- No is encoded as 0
🛠️ Technologies and Libraries
- 🐍 Python
- 🐼 Pandas
- 🤖 Scikit-learn
- 📓 Jupyter Notebook / Google Colab

**🔄 Project Workflow**
  
1. Import the required Python libraries.
2. Load the Telco Customer Churn CSV dataset.
3. Select the input features and target variable.
4. Convert TotalCharges to a numeric data type.
5. Fill missing numeric values with the median.
6. Convert categorical features into numerical columns using one-hot encoding (pd.get_dummies).
7. Split the data into training and testing sets using an 80:20 ratio.
8. Standardize the features using StandardScaler.
9. Train a Logistic Regression model.
10. Predict churn for the test dataset.
11. Evaluate the model using accuracy and a confusion matrix.

**📈 Model Performance**

The notebook reports the following results:
- Accuracy: 80.98%
- Confusion matrix:
[[937  99]
 [169 204]]
For scikit-learn's confusion matrix, rows represent actual classes and columns represent predicted classes. With class order [0, 1]:
- ✅ 937 customers were correctly predicted as non-churn.
- ⚠️ 99 non-churn customers were incorrectly predicted as churn.
- ⚠️ 169 churn customers were incorrectly predicted as non-churn.
- ✅ 204 customers were correctly predicted as churn.

**▶️ How to Run**

1. Download or clone this project.
2. Make sure Python and Jupyter Notebook are installed, or open the notebook in Google Colab.
3. Install the required libraries if they are not already available:
   pip install pandas scikit-learn jupyter
4. Place the dataset CSV in the working directory, or update the CSV path in the notebook.
5. Open ML_Task_2 (1).ipynb.
6. Run the notebook cells in order.

**💡 Possible Future Improvements**

- Evaluate the model using precision, recall, F1-score, and ROC-AUC.
- Handle class imbalance, if appropriate.
- Compare Logistic Regression with other classification algorithms.
- Use cross-validation and hyperparameter tuning.
- Add visualizations to explore churn patterns.
  
**📝 Note**

This README describes the workflow and results present in the supplied notebook. The reported accuracy is the notebook's result on its test split and does not guarantee the same performance on new customer data.
