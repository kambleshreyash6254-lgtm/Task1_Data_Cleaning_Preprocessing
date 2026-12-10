# Task 1: Data Cleaning & Preprocessing
Elevate Labs – AI & ML Internship

## Dataset
Titanic Dataset (891 rows, 12 columns)

## Steps Performed
1. Explored data types and missing values
2. Filled missing Age with median, Embarked with mode; dropped Cabin (77% missing)
3. Label encoded Sex, one-hot encoded Embarked
4. Standardized Age, Fare, SibSp, Parch using StandardScaler
5. Visualized outliers with boxplots and removed them from Age and Fare using IQR

## Result
Cleaned dataset: 718 rows, 9 columns (cleaned_titanic.csv)

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## Author
Shreyash Kamble
