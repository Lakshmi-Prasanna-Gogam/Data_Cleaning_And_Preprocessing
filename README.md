Objective
Learn how to clean and prepare raw data for machine learning by handling missing values, encoding categorical features, scaling, and removing outliers.

Tools & Libraries

Python
Pandas – Data manipulation
NumPy – Numerical operations
Matplotlib / Seaborn – Data visualization
scikit-learn – Preprocessing utilities (e.g., SimpleImputer, LabelEncoder, MinMaxScaler, StandardScaler)

Titanic-Dataset.csv
Contains data for 891 passengers, including:
PassengerId
Survived (0 = No, 1 = Yes)
Pclass (1st, 2nd, 3rd class)
Name, Sex, Age, SibSp, Parch, Ticket, Fare, Cabin, Embarked

Steps Performed

1. Importing Libraries
2. Loading and Exploring Data
3. Handling Missing Values
4. Encoding Categorical Features
5. Imputing Missing Values
6. Feature Scaling
Two types of scaling were applied:
Normalization using MinMaxScaler
Standardization using StandardScaler
7. Outlier Detection & Removal
