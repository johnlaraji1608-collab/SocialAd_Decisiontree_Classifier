# SocialAd_Decisiontree_Classifier
A machine learning project that predicts whether a user will purchase a product based on social network advertisement data using a Decision Tree Classifier.

📌 Project Overview

This project demonstrates the implementation of a Decision Tree Classification model on the Social Network Ads dataset. The model analyzes user information such as Age and Estimated Salary to predict whether a customer is likely to purchase a product after viewing a social media advertisement.

The project covers:

Data preprocessing
Feature scaling
Train-test split
Decision Tree model training
Prediction and evaluation
Visualization of decision boundaries
📂 Dataset

The dataset contains the following features:

Feature	Description
User ID	Unique user identifier
Gender	User gender
Age	User age
Estimated Salary	Annual salary of the user
Purchased	Target variable (0 = Not Purchased, 1 = Purchased)
🛠️ Technologies Used
Python
NumPy
Pandas
Matplotlib
Scikit-learn
📋 Project Structure
SocialAd_DecisionTree_Classifier/
│
├── Social_Network_Ads.csv
├── decision_tree_classifier.py
├── requirements.txt
├── README.md
└── output/
    ├── confusion_matrix.png
    └── decision_boundary.png
🚀 Installation
Clone the repository:
git clone https://github.com/your-username/SocialAd_DecisionTree_Classifier.git
Navigate to the project directory:
cd SocialAd_DecisionTree_Classifier
Install required dependencies:
pip install -r requirements.txt
▶️ Usage

Run the Python script:

python decision_tree_classifier.py

The program will:

Load the dataset
Preprocess the data
Train the Decision Tree model
Evaluate performance
Display prediction results and visualizations
📊 Model Workflow
Import Libraries
Load Dataset
Split Features and Labels
Train-Test Split
Feature Scaling
Train Decision Tree Classifier
Make Predictions
Evaluate using Confusion Matrix
Visualize Results
📈 Sample Output
Confusion Matrix:
[[65  3]
 [ 4 28]]

Accuracy Score: 93.00%

(Results may vary depending on dataset split and model parameters.)

🔍 Decision Tree Classifier

A Decision Tree is a supervised machine learning algorithm used for both classification and regression tasks. It creates a tree-like structure where:

Internal nodes represent features
Branches represent decision rules
Leaf nodes represent outcomes
Advantages

✅ Easy to understand and interpret

✅ Requires minimal data preparation

✅ Handles both numerical and categorical data

✅ Supports non-linear relationships

📚 Learning Outcomes

Through this project, you will learn:

Data preprocessing techniques
Feature scaling using StandardScaler
Training a Decision Tree model
Model evaluation techniques
Data visualization in Machine Learning
🤝 Contributing

Contributions, issues, and feature requests are welcome.

Feel free to fork this repository and submit a pull request.

📄 License

This project is licensed under the MIT License.

👨‍💻 Author

John Lara J I

Machine Learning Enthusiast | AI Developer | Data Science Learner
