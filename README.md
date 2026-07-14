# Titanic Dataset - Data Cleaning & Preprocessing

## Internship Project
**Organization:** Synent Technologies - Data Science Internship Program

## Project Objective

The objective of this project is to clean and preprocess the Titanic dataset so that it can be used for further analysis and machine learning tasks.

The project focuses on identifying and handling missing values, removing duplicate records, checking data types, renaming columns, and creating a clean dataset ready for analysis.

---

## Dataset Description

The Titanic dataset contains information about passengers who traveled on the Titanic ship.

It includes details such as:

- Passenger ID
- Survival status
- Passenger class
- Name
- Gender
- Age
- Number of siblings/spouses
- Number of parents/children
- Ticket information
- Fare
- Embarkation location

---

## Data Cleaning Steps Performed

### 1. Data Loading

- Loaded the Titanic dataset using Python Pandas library.
- Inspected the dataset structure using `head()` and `info()` functions.

---

### 2. Handling Missing Values

Missing values were identified using:

```
df.isnull().sum()
```

Actions performed:

- Filled missing **Age** values using the mean age.
- Filled missing **Embarked** values using the most frequent value (mode).
- Removed the **Cabin** column because it contained a large number of missing values.

---

### 3. Removing Duplicate Records

Duplicate records were checked using:

```
df.duplicated().sum()
```

Result:

- No duplicate records were found.

---

### 4. Data Type Checking

Data types were checked using:

```
df.info()
```

The dataset contained appropriate data types:

- Integer values for numerical columns
- Float values for decimal columns
- Object type for categorical/text columns

---

### 5. Column Renaming

Columns were renamed for better readability:

| Original Column | New Column |
|---|---|
| PassengerId | Passenger_ID |
| Pclass | Passenger_Class |
| SibSp | Siblings_Spouses |
| Parch | Parents_Children |

---

## Final Dataset Information

After cleaning:

- Total Rows: 891
- Total Columns: 11
- Missing Values: 0
- Duplicate Records: 0

---

## Tools and Technologies Used

- Python
- Pandas
- NumPy
- Google Colab
- Jupyter Notebook

---

## Project Files

```
Titanic_Data_Cleaning_Project
│
├── Titanic_Data_Cleaning.ipynb
│
├── Clean_Titanic_Dataset.csv
│
└── README.md
```

---

## Conclusion

The Titanic dataset was successfully cleaned and prepared for further Exploratory Data Analysis (EDA) and visualization. The cleaned dataset can now be used for analysis and machine learning tasks.