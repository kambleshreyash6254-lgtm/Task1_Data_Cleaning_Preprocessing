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

## Interview Questions

**1. What are the different types of missing data?**
There are three main types. MCAR (Missing Completely At Random) is when values are missing for no particular reason, with no pattern behind it. MAR (Missing At Random) is when the missing values depend on some other column, for example Age being missing more often for 3rd class passengers in the Titanic data. MNAR (Missing Not At Random) is when the missingness depends on the value itself, like people with very high income choosing not to share it.

**2. How do you handle categorical variables?**
Machine learning models work with numbers, so categorical columns have to be converted. If a column has only two values or the categories have a natural order, I use label encoding. If the categories have no order, like the port of embarkation, I use one-hot encoding. In this task I label encoded Sex and one-hot encoded Embarked.

**3. What is the difference between normalization and standardization?**
Normalization (Min-Max scaling) squeezes all values into a range of 0 to 1. Standardization changes the values so that the mean becomes 0 and the standard deviation becomes 1. Standardization is usually the safer choice when the data has outliers, which is why I used StandardScaler here.

**4. How do you detect outliers?**
The easiest way is to plot a boxplot, where outliers show up as separate dots. Another common method is IQR: any value below Q1 − 1.5×IQR or above Q3 + 1.5×IQR is treated as an outlier. Z-score is also used, where values with |z| greater than 3 are considered outliers. In this task I used boxplots to see them and IQR to remove them.

**5. Why is preprocessing important in ML?**
Real-world data is messy. It has missing values, text columns and features on very different scales. If we feed this directly into a model, it either won't run or will learn wrong patterns. Preprocessing makes sure the model gets clean and consistent data, because the output can only be as good as the input.

**6. What is one-hot encoding vs label encoding?**
Label encoding gives each category a number, like male = 0 and female = 1. One-hot encoding creates a new column for each category with 0 or 1 values. The problem with label encoding on unordered categories is that the model may think 2 is "greater" than 1, which makes no sense for something like city names. One-hot encoding avoids that.

**7. How do you handle data imbalance?**
Data imbalance means one class has far more samples than the other. To handle it, we can oversample the minority class (for example with SMOTE), undersample the majority class, or give higher class weights to the minority class. It's also important to judge the model with precision, recall and F1-score instead of only accuracy, since accuracy can look high even when the model ignores the smaller class.

**8. Can preprocessing affect model accuracy?**
Yes, a lot. Wrongly filled missing values, bad encoding, unscaled features or keeping extreme outliers can all reduce accuracy. Data leakage is another common mistake, for example fitting the scaler on the full dataset before splitting it. Good preprocessing often improves results more than changing the model itself.
