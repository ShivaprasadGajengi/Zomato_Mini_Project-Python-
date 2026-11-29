# 🍽️ Zomato Restaurant Data Analysis Using Python

## 📌 Project Overview

This project focuses on analyzing Zomato restaurant data using Python to identify patterns in restaurant categories, customer ratings, voting behavior, online ordering availability, and approximate restaurant costs.

The project uses **Exploratory Data Analysis (EDA)** techniques to clean, explore, analyze, and visualize restaurant data to extract meaningful business insights.

## 🎯 Project Objectives

- Analyze the distribution of restaurants across different categories.
- Identify the most popular restaurants based on customer votes.
- Compare customer engagement between restaurants with and without online ordering.
- Analyze average restaurant ratings.
- Understand restaurant pricing and customer spending patterns.
- Explore online ordering availability across restaurant categories.
- Present analytical findings through data visualizations.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| Jupyter Notebook | Development environment |

## 📂 Project Structure

```text
Zomato-Restaurant-Analysis/
│
└── visualizations/
|    └── Distribution of Restaurent Rating/
|    └── Online Order Availability by Restuarent Type/
|    └── Online Order vs Restaurent Ratings
|    └── Restaurent Count by Type
├── Project Requirement.docx
├── Project Documentation
├── README.md
├── Zomato_dataset.csv
├── Zomato_Mini_Project.ipynb
│

```

## 📊 Dataset Description

The dataset contains restaurant-related information, including:

| Column Name | Description |
|---|---|
| name | Restaurant name |
| online_order | Online ordering availability |
| book_table | Table booking availability |
| rate | Customer rating |
| votes | Number of customer votes |
| approx_cost(for two people) | Approximate cost for two people |
| listed_in(type) | Restaurant category |

## 🔍 Project Workflow

### 1. Importing Required Libraries

Imported Pandas, NumPy, Matplotlib, and Seaborn for data manipulation, numerical operations, and visualization.

### 2. Loading the Dataset

Loaded the Zomato CSV dataset into a Pandas DataFrame using `read_csv()`.

### 3. Data Cleaning and Preparation

Performed initial data quality checks:

- Converted the `rate` column from string format (e.g., 4.1/5) into float format (4.1).
- Checked dataset information using `df.info()`.
- Checked missing values using `isnull().sum()`.
- Checked duplicate records using `duplicated().sum()`.

**Findings:**
- No missing values found.
- No duplicate records found.
- Rating column successfully converted to float.

### 4. Restaurant Category Analysis

Analyzed the number of restaurants in each category using `value_counts()`.

Also calculated total customer votes by restaurant category using `groupby()` and `sum()`.

**Key Finding:** Dining restaurants received the highest total votes (20,363).

### 5. Most Voted Restaurant

Identified the restaurant with the highest number of votes using `idxmax()` and `loc[]`.

**Key Finding:**
- Restaurant: Empire Restaurant
- Votes: 4,884
- Rating: 4.4

### 6. Online Ordering Analysis

Compared total and average customer votes between restaurants that accept online orders and those that do not.

**Key Findings:**

| Online Order | Total Votes | Average Votes |
|---|---:|---:|
| Yes | 32,422 | 559.00 |
| No | 6,770 | 75.22 |

Restaurants accepting online orders received higher total and average votes in this dataset.

### 7. Restaurant Rating Analysis

Compared average ratings based on online ordering availability.

**Key Findings:**

| Online Order | Average Rating |
|---|---:|
| Yes | 3.86 |
| No | 3.49 |

Restaurants accepting online orders had a higher average rating than restaurants without online ordering.

### 8. Restaurant Cost Analysis

Analyzed the approximate cost for two people using `value_counts()` and `mean()`.

**Key Findings:**
- Most frequent cost: ₹300
- Number of restaurants at this cost: 23
- Average approximate cost for two people: ₹418.24

### 9. Online Ordering by Restaurant Category

Used `pd.crosstab()` to compare online ordering availability across restaurant categories.

**Key Findings:**

| Restaurant Type | Online: No | Online: Yes |
|---|---:|---:|
| Buffet | 3 | 4 |
| Cafes | 8 | 15 |
| Dining | 77 | 33 |
| Other | 2 | 6 |

Dining restaurants had the highest representation, while Cafes and Other categories had more restaurants accepting online orders than those without online ordering.

### 10. Data Visualization

Used Matplotlib to create a stacked bar chart showing online ordering availability across restaurant categories.

Additional Seaborn visualizations are part of the planned visualization work.

## 💡 Key Business Insights

1. Dining restaurants received the highest total customer votes among all restaurant categories.
2. Empire Restaurant was the most voted restaurant, with 4,884 votes.
3. Restaurants accepting online orders received significantly higher average votes.
4. Online-order restaurants had a higher average rating of 3.86.
5. ₹300 was the most frequently occurring approximate cost for two people.
6. The average approximate restaurant cost for two people was ₹418.24.
7. Dining restaurants predominantly did not offer online ordering in this dataset.
8. Cafes showed greater online ordering availability than restaurants without online ordering.

*Note: These findings describe associations and patterns in the dataset; they do not establish cause-and-effect relationships.*

## 📚 Python Concepts Practiced

- DataFrame creation and manipulation
- Data type conversion
- Missing value identification
- Duplicate record identification
- `value_counts()`
- `groupby()`
- `sum()` and `mean()`
- `sort_values()`
- `idxmax()` and `loc[]`
- `pd.crosstab()`
- Data visualization using Matplotlib and Seaborn

## 🚀 How to Run This Project

**Step 1:** Clone the repository.

```bash
git clone <your-github-repository-url>
```

**Step 2:** Navigate to the project directory.

```bash
cd Zomato-Restaurant-Analysis
```

**Step 3:** Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**Step 4:** Launch Jupyter Notebook.

```bash
jupyter notebook
```

**Step 5:** Open `Zomato_Analysis.ipynb` and execute the notebook cells.

Make sure `Zomato-data.csv` is available in the project directory.

## 🎓 Learning Outcomes

Through this project, I practiced:

- Performing exploratory data analysis using Python.
- Cleaning and preparing real-world datasets.
- Applying Pandas functions for data analysis.
- Identifying patterns in customer behavior and restaurant performance.
- Comparing categorical data using aggregation techniques.
- Presenting analytical findings through visualizations.
- Converting raw data into meaningful business insights.

## 🏁 Conclusion

This project demonstrates the application of Python-based data analysis techniques to explore restaurant data and identify meaningful business patterns.

By performing data cleaning, exploratory analysis, statistical comparisons, and visualization, the project provides insights into restaurant categories, customer engagement, ratings, online ordering behavior, and pricing patterns.

The project helped strengthen practical skills in Python, Pandas, and exploratory data analysis.

---

**Project:** Zomato Restaurant Data Analysis Using Python  
**Domain:** Data Analytics  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook
