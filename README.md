# 🚢 Titanic Dataset – Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Titanic passenger dataset using Python and Jupyter Notebook.

The main objective is to explore passenger information, understand survival patterns, identify missing values, perform data cleaning, and visualize relationships between different variables.

The analysis helps understand how passenger characteristics such as age, gender, passenger class, and fare relate to survival outcomes.

## 🎯 Project Objectives

- Understand the structure and characteristics of the Titanic dataset.
- Identify and handle missing values.
- Detect duplicate records.
- Analyze passenger survival and non-survival counts.
- Explore numerical variables such as Age, Fare, and Passenger Class.
- Identify relationships between numerical variables.
- Visualize data patterns using Python libraries.

## 🛠️ Tools & Technologies

- **Python** – Programming language
- **Jupyter Notebook** – Interactive development environment
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization

## 📂 Dataset Information

The dataset contains passenger information from the Titanic.

**Dataset Details:**
- Total Records: 891 passengers
- Total Columns: 12
- Target Variable: `Survived`

### Important Columns

| Column | Description |
|---|---|
| PassengerId | Unique passenger identification |
| Survived | Survival status (0 = No, 1 = Yes) |
| Pclass | Passenger class |
| Name | Passenger name |
| Sex | Passenger gender |
| Age | Passenger age |
| SibSp | Number of siblings/spouses aboard |
| Parch | Number of parents/children aboard |
| Ticket | Ticket number |
| Fare | Ticket fare |
| Cabin | Cabin number |
| Embarked | Port of embarkation |

## 🔍 Analysis Performed

### 1. Data Loading and Inspection
- Imported the required Python libraries.
- Loaded the Titanic CSV dataset using Pandas.
- Inspected the first few records.
- Checked dataset structure and data types.

### 2. Missing Value Analysis
- Identified missing values using `isnull().sum()`.
- Filled missing Age values using the mean.
- Filled missing Cabin values using the mode before dropping the Cabin column.
- Filled missing Embarked values using the mode.
- Verified missing values after treatment.

### 3. Duplicate Detection
- Checked duplicate records using `duplicated().sum()`.
- Identified the number of duplicate rows.

### 4. Survival Analysis
- Analyzed the number of passengers who survived and did not survive.
- Used `value_counts()` to calculate survival counts.

### 5. Data Visualization

The following visualizations were created:

- **Bar Chart:** Passenger survival status distribution.
- **Pair Plot:** Relationships between Age, Fare, and Passenger Class, differentiated by survival status.
- **Pair Plot:** Pairwise relationships between dataset variables, differentiated by survival status.
- **Correlation Heatmap:** Correlation analysis between numerical variables.
- **Focused Heatmap:** Correlation between Age, Passenger Class, and Survival.

## 📊 Key Observations

- The dataset contains 891 passenger records and 12 columns.
- The Age column contains 177 missing values.
- The Cabin column contains 687 missing values.
- The Embarked column contains 2 missing values.
- No duplicate records were identified.
- 342 passengers survived.
- 549 passengers did not survive.
- The overall survival rate was approximately 38.38%.

## 📁 Repository Structure

```text
Titanic-EDA/
│
├── Titanic Analysis.ipynb
│
├── Titanic-Dataset.csv
│
└── README.md
```

## ▶️ How to Run This Project

**Step 1:** Clone the repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2:** Navigate to the project folder.

```bash
cd Titanic-EDA
```

**Step 3:** Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**Step 4:** Launch Jupyter Notebook.

```bash
jupyter notebook
```

**Step 5:** Open `Titanic Analysis.ipynb` and execute the cells sequentially.

## 📚 Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data Cleaning
- Missing Value Treatment
- Duplicate Detection
- Statistical Analysis
- Data Visualization
- Correlation Analysis
- Python Data Analysis

## 👩‍💻 Author

**Data Analyst | Python | SQL | Excel | Power BI**

GitHub: https://github.com/Jisnaraj

---

⭐ If you find this project useful, feel free to explore the repository!
