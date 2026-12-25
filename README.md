# Website Traffic Analysis
# Website Traffic Analysis | End-to-End Data Analytics Project

##  Project Overview

This project focuses on analyzing website traffic data to understand visitor engagement, traffic sources, website performance, and user behavior.

The project was completed as **Project 2 of the Syntecxhub Data Analytics Internship**.

The complete workflow covers data loading, data inspection, data cleaning, exploratory data analysis (EDA), business insights, and interactive dashboard development using Python and Microsoft Power BI.

The final dashboard provides an interactive way to explore website performance and compare different traffic sources.

---

##  Project Objectives

- Analyze website traffic patterns.
- Identify the most common traffic sources.
- Evaluate average page views and session duration.
- Analyze bounce rate and time spent on pages.
- Compare website engagement across traffic sources.
- Explore previous visits and conversion rate.
- Develop an interactive Power BI dashboard.
- Generate meaningful business insights and recommendations.

---

##  Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Python | Data analysis and preprocessing |
| Jupyter Notebook | Writing and executing Python code |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Microsoft Power BI | Interactive dashboard development |
| DAX | Creating calculated measures |
| VS Code | Development environment |
| CSV | Dataset storage |

---

#  Project Workflow

## Step 1: Importing Libraries

The first step was importing the required Python libraries for data analysis, manipulation, and visualization.

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

# Configure visualization style
sns.set_theme(style="whitegrid")

# Display settings
pd.set_option('display.max_columns', None)
```

## Step 2: Loading the Dataset

The website traffic dataset was loaded using Pandas.

```python
df = pd.read_csv("website_wata.csv")

# Display first five records
df.head()
```

## Step 3: Data Inspection

The dataset was inspected to understand its structure, dimensions, data types, and statistical properties.

```python
# Dataset information
df.info()

# Dataset dimensions
print(df.shape)

# Column names
print(df.columns)

# Statistical summary
df.describe()

# Check missing values
df.isnull().sum()

# Check duplicate records
df.duplicated().sum()
```

**Dataset Overview:**

- Total records: 2,000
- Total columns: 7
- Missing values: None
- Duplicate records: None after cleaning

## Step 4: Data Cleaning and Preprocessing

The dataset was checked and prepared for analysis.

Main preprocessing activities included:

- Checking missing values.
- Identifying duplicate records.
- Reviewing column data types.
- Checking unusual or invalid values.
- Reviewing numerical column distributions.
- Preparing a cleaned dataset for further analysis.

```python
# Check missing values
print(df.isnull().sum())

# Remove duplicate records
df = df.drop_duplicates()

# Review data types
print(df.dtypes)

# Save cleaned dataset
df.to_csv("website_traffic_cleaned.csv", index=False)
```

## Step 5: Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand patterns and relationships within the website traffic dataset.

### 5.1 Traffic Source Distribution

```python
plt.figure(figsize=(8, 5))

sns.countplot(
    data=df,
    x="traffic_source",
    order=df["traffic_source"].value_counts().index
)

plt.title("Website Traffic by Source")
plt.xlabel("Traffic Source")
plt.ylabel("Number of Records")
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```

### 5.2 Page Views Distribution

```python
plt.figure(figsize=(8, 5))

sns.histplot(df["page_views"], bins=20, kde=True)

plt.title("Distribution of Page Views")
plt.xlabel("Page Views")
plt.ylabel("Frequency")
plt.show()
```

### 5.3 Session Duration Analysis

```python
plt.figure(figsize=(8, 5))

sns.histplot(df["session_duration"], bins=20, kde=True)

plt.title("Session Duration Distribution")
plt.xlabel("Session Duration")
plt.ylabel("Frequency")
plt.show()
```

### 5.4 Bounce Rate Analysis

```python
plt.figure(figsize=(8, 5))

sns.boxplot(data=df, x="bounce_rate")

plt.title("Bounce Rate Distribution")
plt.xlabel("Bounce Rate")
plt.show()
```

### 5.5 Time on Page Analysis

```python
plt.figure(figsize=(8, 5))

sns.histplot(df["time_on_page"], bins=20, kde=True)

plt.title("Time on Page Distribution")
plt.xlabel("Time on Page")
plt.ylabel("Frequency")
plt.show()
```

### 5.6 Traffic Source Comparison

```python
traffic_analysis = df.groupby("traffic_source").agg({
    "page_views": "mean",
    "session_duration": "mean",
    "bounce_rate": "mean",
    "time_on_page": "mean",
    "previous_visits": "mean"
})

print(traffic_analysis)
```

### 5.7 Correlation Analysis

```python
numeric_df = df.select_dtypes(include=np.number)

correlation = numeric_df.corr()

plt.figure(figsize=(10, 7))

sns.heatmap(
    correlation,
    annot=True,
    cmap="coolwarm",
    fmt=".2f"
)

plt.title("Correlation Heatmap")
plt.tight_layout()
plt.show()
```

## Step 6: Business Insights and Recommendations

The analysis identified the following traffic source distribution:

| Traffic Source | Records |
|---|---:|
| Organic | 786 |
| Paid | 428 |
| Referral | 301 |
| Social | 269 |
| Direct | 216 |
| **Total** | **2,000** |

### Key Insights

1. Organic traffic represents the largest share of website traffic.
2. Paid traffic is the second-largest traffic source.
3. Referral and social traffic also contribute to website visits.
4. Engagement metrics such as session duration, bounce rate, and time on page can be compared across traffic sources.
5. Conversion rate values require validation before using them for business decisions.

### Business Recommendations

- Continue evaluating organic traffic performance.
- Compare engagement quality across traffic sources.
- Investigate opportunities to improve low-engagement traffic sources.
- Monitor page views and time on page.
- Validate conversion tracking and measurement definitions.
- Use traffic source comparisons to guide marketing optimization.

---

# 📊 Step 7: Power BI Dashboard Development

After completing the Python analysis and preprocessing, the cleaned CSV dataset was imported into Microsoft Power BI Desktop.

**Dataset imported:** `website_traffic_cleaned.csv`

### 7.1 Creating DAX Measures

The following measures were created in Power BI.

**Total Records**

```dax
Total Records =
COUNTROWS('website_traffic_cleaned')
```

**Average Page Views**

```dax
Average Page Views =
AVERAGE('website_traffic_cleaned'[page_views])
```

**Average Session Duration**

```dax
Average Session Duration =
AVERAGE('website_traffic_cleaned'[session_duration])
```

**Average Bounce Rate**

```dax
Average Bounce Rate =
AVERAGE('website_traffic_cleaned'[bounce_rate])
```

**Average Time on Page**

```dax
Average Time on Page =
AVERAGE('website_traffic_cleaned'[time_on_page])
```

### 7.2 KPI Cards

The dashboard includes five KPI cards:

- Total Records
- Average Bounce Rate
- Average Page Views
- Average Session Duration
- Average Time on Page

### 7.3 Charts and Visualizations

Eight main visualizations were included:

| No. | Visualization | Chart Type |
|---|---|---|
| 1 | Traffic Source Distribution | Donut Chart |
| 2 | Average Page Views by Traffic Source | Column Chart |
| 3 | Session Duration by Traffic Source | Bar Chart |
| 4 | Bounce Rate by Traffic Source | Bar Chart |
| 5 | Average Time on Page by Traffic Source | Column Chart |
| 6 | Traffic Source Performance | Matrix |
| 7 | Average Conversion Rate by Traffic Source | Column Chart |
| 8 | Average Previous Visits by Traffic Source | Bar Chart |

### 7.4 Interactive Slicers

Three interactive slicers were added:

- Traffic Source
- Previous Visits
- Session Duration

These slicers allow users to filter and explore the dashboard dynamically.

### 7.5 Dashboard Design

The dashboard uses a modern blue-and-white theme with:

- Light background.
- White KPI and visualization cards.
- Blue and teal accent colors.
- Clear chart titles.
- Consistent formatting.
- Interactive filters.
- Organized visual layout.

---

##  Dashboard Preview

The final Power BI dashboard presents website traffic metrics, traffic source comparisons, engagement analysis, and interactive filtering in a single report.

Add your dashboard screenshot to the `Screenshots` folder and display it here:

```markdown
![Website Traffic Analysis Dashboard](Screenshots/dashboard_preview.png)
```

---

#  Repository Structure

```text
Website-Traffic-Analysis-PowerBI/
│
├── Dataset/
│   ├── website_wata.csv
│   └── website_traffic_cleaned.csv
│
├── Notebook/
│   └── Website_Traffic_Analysis.ipynb
│
├── Dashboard/
│   └── Website_Traffic_Analysis_Dashboard.pbix
│
├── Screenshots/
│   └── dashboard_preview.png
│
└── README.md
```

---

##  Data Limitations

- The dataset does not contain a date column, so date-based traffic trends cannot be analyzed.
- Unique visitors and individual sessions cannot be identified because there are no user or session identifiers.
- The conversion rate column contains the value 1.0 in 88.65% of records and requires validation.
- Fourteen records have zero page views.
- Metrics represent dataset records, not necessarily unique website visitors.

---

##  Learning Outcomes

Through this project, I gained practical experience in:

- Python programming for data analysis.
- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- Statistical analysis and visualization.
- Pandas and NumPy.
- Matplotlib and Seaborn.
- Power BI dashboard development.
- DAX measures and KPI creation.
- Interactive slicers and visualizations.
- Business insights and data storytelling.

---

##  Acknowledgment

This project was completed as **Project 2 of the Syntecxhub Data Analytics Internship**.

I am thankful to Syntecxhub for providing this opportunity to improve my practical data analytics and business intelligence skills.

---

## 👩‍💻 Author

**Adnan Qureshi**

### Project: Website Traffic Analysis

**Tools:** Python | Jupyter Notebook | Pandas | NumPy | Matplotlib | Seaborn | Microsoft Power BI

---
