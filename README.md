# 🧹 Data Cleaning & Reporting Automation

A Python-based data preprocessing project that automates data cleaning and reporting tasks using the Titanic dataset. This project demonstrates how to clean raw data, handle missing values, remove duplicates, generate summary reports, and create visualizations for better data analysis.

---

## 📌 Project Overview

Data quality is an important part of every data analytics and machine learning project. This project automates the data cleaning process by identifying missing values, handling inconsistent data, checking duplicate records, and generating visual reports.

The cleaned dataset is then exported for future analysis or machine learning applications.

---

## 🚀 Features

- Load and inspect the dataset
- Check missing values
- Fill missing values using Median and Mode
- Replace missing text values with "Unknown"
- Detect duplicate records
- Remove duplicate records
- Generate an automated summary report
- Create visualizations
- Export the cleaned dataset

---

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## 📂 Dataset

**Dataset:** Titanic Dataset (`tested.csv`)

### Dataset Features

- PassengerId
- Survived
- Pclass
- Name
- Sex
- Age
- SibSp
- Parch
- Ticket
- Fare
- Cabin
- Embarked

---

## 🧹 Data Cleaning Process

The following preprocessing steps were performed:

- Identified missing values
- Filled missing values in **Age** using the median
- Filled missing values in **Cabin** with `"Unknown"`
- Filled missing values in **Embarked** using the mode
- Checked duplicate rows
- Removed duplicate records
- Verified that the dataset contains no missing values

---

## 📊 Automated Reporting

The project automatically generates:

- Total number of rows
- Total number of columns
- Missing values count
- Duplicate rows count
- Dataset summary

---

## 📈 Visualizations

The following charts were created:

- Survival Count
- Age Distribution
- Gender Distribution
- Passenger Class Distribution
- Correlation Heatmap

---

## 📁 Project Structure

```
Data-Cleaning-and-Reporting-Automation/
│
├── tested.csv
├── cleaned_titanic.csv
├── Data_Cleaning_and_Reporting.ipynb
├── README.md
└── images/
```

---

## 🎯 Project Outcome

- Improved dataset quality
- Automated preprocessing workflow
- Generated summary reports
- Created visual insights
- Exported a clean dataset ready for analysis and machine learning

---

## 🔮 Future Improvements

- Build an automated data quality dashboard
- Generate PDF/Excel reports
- Automate the workflow using scheduled scripts
- Integrate Power BI dashboards
- Deploy the project using Streamlit

---

## 🎉 Conclusion

This project demonstrates a complete data cleaning and reporting workflow using Python. Missing values were handled, duplicate records were removed, automated reports were generated, and visualizations were created to improve data understanding. The cleaned dataset is ready for further analysis and machine learning tasks.

---

## 👨‍💻 Author

**Jayachandiran K**

B.Tech Artificial Intelligence and Data Science

Python • Data Analytics • Data Preprocessing • Machine Learning
