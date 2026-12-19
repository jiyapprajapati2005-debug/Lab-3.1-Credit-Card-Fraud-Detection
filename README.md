# Lab-3.1-Credit-Card-Fraud-Detection
A Python-based Credit Card Fraud Detection project using Isolation Forest and Deep Learning Autoencoder techniques. The project analyses transaction data, identifies unusual transaction patterns, detects potentially fraudulent activities, and compares model performance using precision, recall, F1-score, and confusion matrices.

- This project demonstrates the application of Machine Learning and Deep Learning techniques for detecting fraudulent credit card transactions.

- The analysis uses a credit card transaction dataset containing 40,773 records and 31 columns.

- The dataset contains two transaction categories:
  - Class 0: Genuine Transactions
  - Class 1: Fraudulent Transactions

- The dataset is highly imbalanced, with approximately 99.74% genuine transactions and 0.26% fraudulent transactions.

- Data preprocessing was performed by handling missing values, separating features and target variables, and applying StandardScaler for feature scaling.

- The dataset was divided into 70% training data and 30% testing data.

- Two anomaly detection approaches were implemented:

  - **Isolation Forest:** An unsupervised Machine Learning algorithm that identifies unusual transactions by isolating abnormal data points.

  - **Deep Learning Autoencoder:** A neural network trained on genuine transactions to identify suspicious transactions through reconstruction errors.

- Isolation Forest achieved the following results:
  - Fraud cases correctly detected: 19 out of 32.
  - Fraud detection recall: Approximately 59%.
  - Precision: Approximately 33%.
  - False positives: 38 genuine transactions.

- Deep Learning Autoencoder achieved:
  - Fraud cases correctly detected: 20 out of 32.
  - Fraud detection recall: Approximately 62%.
  - Precision: Approximately 32%.
  - False positives: 42 genuine transactions.

- The Autoencoder detected one additional fraudulent transaction compared with Isolation Forest in the test dataset.

- The comparison indicates that the Autoencoder performed slightly better in identifying fraudulent transactions based on recall.

- The project demonstrates how anomaly detection techniques can identify suspicious financial activities even when fraudulent transactions represent a very small portion of the dataset.

- Practical knowledge was gained in Python, Pandas, NumPy, Scikit-learn, TensorFlow, Keras, data preprocessing, neural networks and model evaluation.

- However, the models have limitations, including false positives, missed fraudulent transactions and the highly imbalanced nature of the dataset.

- Future improvements can include:
  - Hyperparameter tuning.
  - Threshold optimisation.
  - Applying SMOTE or other imbalance-handling techniques.
  - Improving precision and recall.
  - Testing additional anomaly detection algorithms.

- Overall, this project highlights the importance of Machine Learning and Deep Learning in financial fraud detection and demonstrates their potential to support safer digital payment systems and banking operations.
