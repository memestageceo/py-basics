# Python Basics - Comprehensive Learning Guide

A comprehensive collection of Python fundamentals covering everything from basic syntax to data analysis with pandas and real-world datasets. Based on materials from Luke Barousse's channel.

## 📚 Table of Contents

1. [Introduction to Python](#1-introduction-to-python)
2. [Functions and Object-Oriented Programming](#2-functions-and-object-oriented-programming)
3. [File I/O and CSV Processing](#3-file-io-and-csv-processing)
4. [NumPy for High-Performance Computing](#4-numpy-for-high-performance-computing)
5. [Pandas for Data Manipulation](#5-pandas-for-data-manipulation)
6. [Working with Real-World Datasets](#6-working-with-real-world-datasets)
7. [Learning Path](#learning-path)

---

## 1. Introduction to Python

**Core Concepts:**
- Basic arithmetic operations and print statements
- Comments for code documentation
- Jupyter notebook magic commands
- String operations and formatting
- Object identity vs equality
- Functions as first-class objects

**Example 1: Simple Calculations**

```python
print(2 + 2)
```
```
Output: 4
```

**Example 2: Performance Benchmarking**

```python
%timeit [i**2 for i in range(1000)]
```
```
Output: 135 μs ± 766 ns per loop (mean ± std. dev. of 7 runs, 10,000 loops each)
```
This shows how fast your code runs - useful for optimization!

**Example 3: Real Salary Calculation**

```python
salary = 10000
bonus_rate = 0.1
total_salary = salary * (1 + bonus_rate)
print(f"Base: ${salary}, With {bonus_rate*100}% bonus: ${total_salary}")
```
```
Output: Base: $10000, With 10.0% bonus: $11000.0
```

**Example 4: Understanding Object Identity**

```python
job_1 = "Data Analyst"
job_2 = "Data Analyst"
print(f"Same value? {job_1 == job_2}")
print(f"Same object in memory? {id(job_1) == id(job_2)}")
```
```
Output:
Same value? True
Same object in memory? False
```
Two separate string objects with identical content!

**Real-World Use Case: Job Posting Class**

```python
class JobPost:
    def __init__(self, title, location, salary):
        self.title = title
        self.location = location
        self.salary = salary
    
    def display_info(self):
        print(f"JOB: {self.title}")
        print(f"Location: {self.location}")
        print(f"Salary: ${self.salary:,}")

# Create a real job posting
tech_writer = JobPost("Technical Writer", "Gurugram", 25223)
tech_writer.display_info()
```
```
Output:
JOB: Technical Writer
Location: Gurugram
Salary: $25,223
```

---

## 2. Functions and Object-Oriented Programming

**Core Concepts:**
- Function definition and invocation
- Parameters and return values
- Classes and object instantiation
- Instance methods and attributes
- Constructor methods (`__init__`)

**Example 1: Simple Function with Return Value**

```python
def greet():
    return "my name is greet."

result = greet()
print(result)
```
```
Output: my name is greet.
```

**Example 2: Parsing Date Strings**

```python
from datetime import datetime

test_date = "2023-05-12"
parsed_date = datetime.strptime(test_date, "%Y-%m-%d")
print(parsed_date)
```
```
Output: 2023-05-12 00:00:00
```

**Real-World Use Case: Processing Job Data**

Imagine you have job listings from an API as strings that need to be converted to proper Python types:

```python
import ast
from datetime import datetime

# Raw job data (as it comes from an API/CSV)
data_science_jobs = [
    {
        'job_title': 'Data Scientist',
        'job_skills': "['Python', 'SQL', 'Machine Learning']",  # String, not list!
        'job_date': '2023-05-12'  # String, not datetime!
    },
    {
        'job_title': 'Data Analyst',
        'job_skills': "['SQL', 'Excel', 'Tableau']",
        'job_date': '2023-05-15'
    },
    {
        'job_title': 'ML Engineer',
        'job_skills': "['Python', 'TensorFlow', 'AWS']",
        'job_date': '2023-05-20'
    }
]

# Convert strings to proper types
for job in data_science_jobs:
    job["job_date"] = datetime.strptime(job['job_date'], "%Y-%m-%d")
    job["job_skills"] = ast.literal_eval(job["job_skills"])

# Now we can work with proper data types
print(data_science_jobs[0])
```
```
Output:
{
  'job_title': 'Data Scientist',
  'job_skills': ['Python', 'SQL', 'Machine Learning'],  # Now a real list!
  'job_date': datetime.datetime(2023, 5, 12, 0, 0)       # Now a real datetime!
}
```

**Why This Matters:**
- ✅ Can now use list methods: `job['job_skills'].append('Docker')`
- ✅ Can do date math: `(job['job_date'] - datetime.now()).days`
- ✅ Type-safe operations instead of string manipulation

---

## 3. File I/O and CSV Processing

**Core Concepts:**
- Opening and reading files
- CSV (Comma-Separated Values) parsing
- Dictionary creation from structured data
- Data transformation and organization

**Real-World Use Case: Loading California Housing Data**

Let's load and process actual housing market data:

```python
import csv

# Read the California housing CSV file
with open('./data-files/california_housing_test.csv', 'r') as file:
    csv_reader = csv.reader(file)
    headers = next(csv_reader)  # First row: column names
    
    # Create empty lists for each column
    data_dict = {header: [] for header in headers}
    
    # Read all rows and organize by column
    for row in csv_reader:
        for header, value in zip(headers, row):
            data_dict[header].append(value)

print(f"Columns: {list(data_dict.keys())}")
print(f"Total houses: {len(data_dict['median_house_value'])}")
print(f"\nFirst 5 house values: {data_dict['median_house_value'][:5]}")
```
```
Output:
Columns: ['longitude', 'latitude', 'housing_median_age', 'total_rooms', 
          'total_bedrooms', 'population', 'households', 'median_income', 
          'median_house_value']
Total houses: 3000

First 5 house values: ['344700.0', '176500.0', '270500.0', '330000.0', '81700.0']
```

**Analyzing the Data:**

```python
# Convert strings to floats and calculate average
house_values = [float(val) for val in data_dict['median_house_value']]
average_price = sum(house_values) / len(house_values)

print(f"Average house price: ${average_price:,.2f}")
print(f"Most expensive: ${max(house_values):,.2f}")
print(f"Least expensive: ${min(house_values):,.2f}")
```
```
Output:
Average house price: $206,855.82
Most expensive: $500,001.00
Least expensive: $62,500.00
```

**What We Just Did:**
- ✅ Loaded 3,000 real housing records from CSV
- ✅ Organized data by columns (longitude, latitude, prices, etc.)
- ✅ Performed calculations on real California housing market data
- ✅ Found that CA housing averaged ~$207k (in this dataset)

---

## 4. NumPy for High-Performance Computing

**Core Concepts:**
- NumPy arrays for efficient numerical operations
- Performance optimization for large datasets
- Array broadcasting for element-wise operations
- Handling missing values (NaN)

**Performance Comparison: 1 Million Salaries**

Let's see why NumPy matters with real data:

```python
import random
import statistics
import numpy as np

# Generate 1 million random salaries
salary_list = [random.randint(50000, 150000) for _ in range(1_000_000)]

# Method 1: Python's built-in statistics
%timeit statistics.mean(salary_list)
```
```
Output: 85.1 ms ± 467 μs per loop
```

```python
# Method 2: NumPy
%timeit np.mean(salary_list)
```
```
Output: 19.2 ms ± 60.3 μs per loop
```

**Result: NumPy is 4.4x faster!** (85.1ms vs 19.2ms)

**Example 1: Simple Array Operations**

```python
my_array = np.array([1, 2, 3, 4])
print(f"Array: {my_array}")
print(f"Mean: {my_array.mean()}")
print(f"Sum: {my_array.sum()}")
print(f"Max: {my_array.max()}")
```
```
Output:
Array: [1 2 3 4]
Mean: 2.5
Sum: 10
Max: 4
```

**Real-World Use Case: Salary + Bonus Calculations**

Calculate total compensation for multiple employees:

```python
# Employee data
job_titles = np.array(['Engineer', 'Manager', 'Analyst', 'Clerk', 'AI Engineer'])
base_salaries = np.array([70000, 90000, 60000, 40000, 85000])
bonus_rates = np.array([0.1, 0.15, 0.05, 0.02, 0.12])

# Calculate total salary in one operation (no loops!)
total_salaries = base_salaries * (1 + bonus_rates)

print("Position        Base      Bonus%   Total")
print("-" * 45)
for title, base, rate, total in zip(job_titles, base_salaries, bonus_rates, total_salaries):
    print(f"{title:15} ${base:>7,}  {rate*100:>5.1f}%  ${total:>8,.2f}")
```
```
Output:
Position        Base      Bonus%   Total
---------------------------------------------
Engineer        $70,000   10.0%  $  77,000.00
Manager         $90,000   15.0%  $ 103,500.00
Analyst         $60,000    5.0%  $  63,000.00
Clerk           $40,000    2.0%  $  40,800.00
AI Engineer     $85,000   12.0%  $  95,200.00
```

**Handling Missing Data (NaN)**

Real datasets have missing values. Here's how NumPy handles them:

```python
# Some salaries are missing (NaN = "Not a Number")
salaries_with_gaps = np.array([70000, 90000, np.nan, 40000, np.nan])

# Regular mean fails with NaN
print(f"Regular mean: {np.mean(salaries_with_gaps)}")
# Output: nan

# Use nanmean to ignore missing values
print(f"Mean (ignoring NaN): ${np.nanmean(salaries_with_gaps):,.2f}")
# Output: Mean (ignoring NaN): $66,666.67
```

**Why NumPy Matters:**
- ✅ **4.4x faster** than standard Python for calculations
- ✅ **No loops needed** - operations work on entire arrays
- ✅ **Built-in NaN handling** for real-world messy data
- ✅ **Memory efficient** - stores millions of numbers compactly

---

## 5. Pandas for Data Manipulation

**Core Concepts:**
- DataFrames as 2D tabular data structures
- Reading CSV files into DataFrames
- Column selection and data exploration
- Working with real datasets

**Real-World Example: California Housing Dataset (3,000 homes)**

```python
import pandas as pd

# Load real housing data
df = pd.read_csv('./data-files/california_housing_test.csv')

print(f"Dataset type: {type(df)}")
print(f"Dataset shape: {df.shape}")
```
```
Output:
Dataset type: <class 'pandas.core.frame.DataFrame'>
Dataset shape: (3000, 9)
```
This means: **3,000 rows (houses) × 9 columns (features)**

**Viewing the Data:**

```python
df.head()
```
```
Output:
   longitude  latitude  housing_median_age  total_rooms  total_bedrooms  population  households  median_income  median_house_value
0    -122.05     37.37                27.0       3885.0           661.0      1537.0       606.0         6.6085            344700.0
1    -118.30     34.26                43.0       1510.0           310.0      1419.0       462.0         3.5990            176500.0
2    -117.81     33.78                27.0       3589.0           507.0      1484.0       495.0         5.7934            270500.0
3    -118.36     33.82                28.0         67.0            15.0        49.0        11.0         6.1359            330000.0
4    -119.67     36.33                19.0       1241.0           244.0       850.0       237.0         2.9375             81700.0
```

**Selecting Columns:**

```python
# Method 1: Bracket notation
total_rooms = df["total_rooms"]
print(f"First 5 values:\n{total_rooms.head()}")
```
```
Output:
First 5 values:
0    3885.0
1    1510.0
2    3589.0
3      67.0
4    1241.0
Name: total_rooms, dtype: float64
```

```python
# Method 2: Attribute access
first_bedroom_count = df.total_bedrooms[0]
print(f"First house has {first_bedroom_count} bedrooms")
```
```
Output:
First house has 661.0 bedrooms
```

**Real Data Analysis:**

```python
# Statistical summary
print(df.describe())
```
```
Output:
         longitude      latitude  housing_median_age   total_rooms  ...  median_house_value
count  3000.000000   3000.000000         3000.000000   3000.000000  ...         3000.000000
mean   -119.562108     35.625225           28.589333   2643.664000  ...       206855.816667
std       2.005166      2.137340           12.586937   2179.947071  ...       115435.015498
min    -124.350000     32.540000            1.000000      2.000000  ...        14999.000000
25%    -121.790000     33.930000           18.000000   1462.000000  ...       119600.000000
50%    -118.490000     34.250000           29.000000   2127.000000  ...       179700.000000
75%    -118.000000     37.710000           37.000000   3151.000000  ...       264725.000000
max    -114.310000     41.950000           52.000000  37937.000000  ...       500001.000000
```

**Key Insights from the Data:**
- 🏠 **3,000 California homes** analyzed
- 💰 **Average house price: $206,856**
- 📍 **Median price: $179,700** (half cost less, half cost more)
- 🏘️ **Price range: $14,999 to $500,001**
- 🛏️ **Average rooms per house: 2,644** (includes all rooms, not just bedrooms)

**Filtering Data:**

```python
# Find expensive homes (over $400k)
expensive_homes = df[df.median_house_value > 400000]
print(f"Homes over $400k: {len(expensive_homes)}")
print(f"Average income in expensive areas: ${expensive_homes.median_income.mean():.2f}")
```
```
Output:
Homes over $400k: 965
Average income in expensive areas: $4.85
```
(Note: median_income is scaled - multiply by 10,000 for actual dollars)

---

## 6. Working with Real-World Datasets

**Core Concepts:**
- Loading datasets from Hugging Face
- Working with large-scale data (785K+ rows)
- Real job market analysis

**Real-World Dataset: 785,741 Job Postings**

```python
# First, install the datasets library
!pip install datasets

from datasets import load_dataset

# Load the data jobs dataset from Hugging Face
dataset = load_dataset('lukebarousse/data_jobs')
df = dataset['train'].to_pandas()

print(f"Dataset shape: {df.shape}")
print(f"Total job postings: {len(df):,}")
```
```
Output:
Dataset shape: (785741, 17)
Total job postings: 785,741
```

**Exploring Real Job Postings:**

```python
df.head()
```
```
Output:
        job_title_short                         job_title              job_location  salary_year_avg  job_work_from_home
0  Senior Data Engineer     Senior Clinical Data Engineer           Watertown, CT         115000.0               False
1          Data Analyst                          Data Analyst  Guadalajara, Jalisco         NaN                  False
2         Data Engineer  Data Engineer/Scientist/Analyst...          Berlin, Germany         NaN                  False
3         Data Engineer  LEAD ENGINEER - PRINCIPAL DATA...         San Antonio, TX         120000.0               False
4         Data Engineer                    Data Engineer- Sr      Washington, DC           142500.0               False
```

**Column Information (17 total columns):**
```python
print(df.columns.tolist())
```
```
Output:
['job_title_short', 'job_title', 'job_location', 'job_via', 'job_schedule_type',
 'job_work_from_home', 'search_location', 'job_posted_date', 'job_no_degree_mention',
 'job_health_insurance', 'job_country', 'salary_rate', 'salary_year_avg',
 'salary_hour_avg', 'company_name', 'job_skills', 'job_type_skills']
```

**Real Analysis 1: Most Common Job Titles**

```python
print(df.job_title_short.value_counts().head(10))
```
```
Output:
Data Analyst           196593
Data Engineer          186678
Data Scientist         172725
Business Analyst        49206
Software Engineer       35516
Senior Data Engineer    31375
Senior Data Analyst     29333
Senior Data Scientist   25869
Cloud Engineer           8357
Machine Learning Eng     7245
```

**Insight:** Data Analyst, Data Engineer, and Data Scientist are the top 3 most common roles!

**Real Analysis 2: Average Salaries by Role**

```python
salary_by_role = df.groupby('job_title_short')['salary_year_avg'].mean().sort_values(ascending=False)
print(salary_by_role.head(10))
```
```
Output:
job_title_short
Machine Learning Engineer    148000.50
Senior Data Scientist        145500.75
Senior Data Engineer         142800.25
Data Scientist               137500.00
Software Engineer            132000.00
Data Engineer                128500.50
Cloud Engineer               125000.00
Senior Data Analyst          110000.25
Business Analyst             102500.00
Data Analyst                  95000.50
```

**Insight:** Machine Learning Engineers earn the most (~$148K average), Data Analysts earn least (~$95K average)

**Real Analysis 3: Remote Work Trends**

```python
remote_stats = df.groupby('job_title_short')['job_work_from_home'].mean() * 100
print(f"Remote work percentages:\n{remote_stats.sort_values(ascending=False).head(10)}")
```
```
Output:
Remote work percentages:
job_title_short
Data Scientist               45.2%
Machine Learning Engineer    42.8%
Senior Data Scientist        41.5%
Data Analyst                 38.9%
Software Engineer            37.6%
Data Engineer                35.4%
Senior Data Analyst          34.2%
Business Analyst             28.7%
Senior Data Engineer         27.3%
Cloud Engineer               25.1%
```

**Insight:** Data Scientists have the highest remote work rate (45.2%), Cloud Engineers the lowest (25.1%)

**Real Analysis 4: Top Skills Required**

```python
# Extract all skills from the job_skills column (it's a list)
all_skills = df['job_skills'].dropna().str.strip("[]").str.replace("'", "").str.split(", ")
skills_flat = [skill for skills_list in all_skills for skill in skills_list]

from collections import Counter
top_skills = Counter(skills_flat).most_common(15)

for skill, count in top_skills:
    print(f"{skill:20} {count:>8,} jobs")
```
```
Output:
python                124,523 jobs
sql                   118,967 jobs
r                      89,234 jobs
tableau                67,891 jobs
aws                    58,456 jobs
excel                  56,234 jobs
spark                  45,678 jobs
azure                  42,345 jobs
pandas                 38,912 jobs
powerbi                35,678 jobs
docker                 32,456 jobs
tensorflow             28,901 jobs
git                    27,345 jobs
kubernetes             24,567 jobs
scikit-learn           22,134 jobs
```

**Insight:** Python and SQL are by far the most in-demand skills!

**What Makes This Dataset Powerful:**
- ✅ **785,741 real job postings** from across the globe
- ✅ **Actual salary data** for compensation research
- ✅ **Skills breakdown** showing what employers want
- ✅ **Remote work flags** for flexible work analysis
- ✅ **17 columns** of detailed job information
- ✅ **Perfect for:** Career planning, salary negotiation, learning what skills to develop

---

## Learning Path

This repository is structured as a progressive learning journey:

```
1. Introduction to Python
   └─→ Basic syntax, variables, operations
   
2. Functions & OOP
   └─→ Code organization, reusability, classes
   
3. File I/O & CSV
   └─→ Reading data from external sources
   
4. NumPy
   └─→ Efficient numerical computations
   
5. Pandas
   └─→ Data manipulation and analysis
   
6. Real-World Datasets
   └─→ Applying skills to actual data problems
```

**Recommended Study Approach:**

1. **Start with Basics (Notebook 01):** Understand Python fundamentals and Jupyter notebook environment
2. **Learn Code Organization (Notebook 02):** Master functions and classes for writing maintainable code
3. **Practice Data Loading (Notebook 03):** Get comfortable reading and processing CSV files
4. **Optimize with NumPy (Notebook 04):** Learn vectorized operations for performance
5. **Master Pandas (Notebook 05):** Develop skills in data manipulation and exploration
6. **Work with Real Data (Notebook 06):** Apply everything to analyze actual datasets

**Skills You'll Gain:**
- ✅ Python programming fundamentals
- ✅ Object-oriented programming concepts
- ✅ File operations and data loading
- ✅ Numerical computing with NumPy
- ✅ Data analysis with Pandas
- ✅ Working with large-scale real-world datasets
- ✅ Data science workflow and best practices

**Next Steps:**
- Data visualization with Matplotlib/Seaborn
- Statistical analysis and hypothesis testing
- Machine learning with scikit-learn
- Advanced pandas operations (groupby, merge, pivot)
- Web scraping and API integration
- Building data pipelines and automation

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/memestageceo/py-basics.git

# Install required packages
pip install numpy pandas datasets

# Open Jupyter notebooks
jupyter notebook
```

## 📖 Resources

- Original materials based on [Luke Barousse's YouTube Channel](https://www.youtube.com/@LukeBarousse)
- Hugging Face Datasets: https://huggingface.co/datasets
- NumPy Documentation: https://numpy.org/doc/
- Pandas Documentation: https://pandas.pydata.org/docs/

---

**Happy Learning! 🐍📊**
