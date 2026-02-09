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

**Key Examples:**

```python
# Basic arithmetic
print(2 + 2)  # Output: 4

# Comments for documentation
# This is a single-line comment

# Shell commands in Jupyter
!ls  # Lists files in current directory

# Timing code execution
%timeit [i**2 for i in range(1000)]

# Variable assignment
salary = 10000
job_1 = "Data Analyst"

# Functions as first-class objects
my_print_func = print
my_print_func("Hello!")  # Same as print("Hello!")
```

**Concepts Explained:**

- **Object Identity vs Equality:** Python distinguishes between two objects being the same object in memory (`id()` and `is`) versus having the same value (`==`).
  
- **Magic Commands:** Jupyter notebooks support special commands starting with `%` (line magic) or `%%` (cell magic) for enhanced functionality like timing code execution.

**Use Cases:**
- Interactive data exploration in Jupyter notebooks
- Quick calculations and prototyping
- Testing code snippets before integrating into larger programs
- Documenting analysis steps with markdown cells

---

## 2. Functions and Object-Oriented Programming

**Core Concepts:**
- Function definition and invocation
- Parameters and return values
- Classes and object instantiation
- Instance methods and attributes
- Constructor methods (`__init__`)
- Type checking and introspection

**Key Examples:**

```python
# Simple function
def greet():
    return "my name is greet."

result = greet()
print(result)  # Output: my name is greet.

# Class definition
class JobPost:
    def __init__(self, title, location, salary):
        self.title = title
        self.location = location
        self.salary = salary
    
    def display_info(self):
        print(f"JOB: {self.title}")
        print(f"LOCATION: {self.location}")
        print(f"SALARY: ${self.salary:,}")

# Creating an instance
job = JobPost("Data Analyst", "Remote", 75000)
job.display_info()

# Type checking
print(type(job))  # Output: <class '__main__.JobPost'>
```

**Concepts Explained:**

- **Functions:** Reusable blocks of code that can accept inputs (parameters) and return outputs. Functions help organize code and avoid repetition.

- **Classes:** Blueprints for creating objects that bundle data (attributes) and functionality (methods) together. The `__init__` method is a special constructor that initializes new objects.

- **Instance Methods:** Functions defined inside a class that operate on instance data. The first parameter `self` refers to the instance itself.

**Use Cases:**
- Organizing code into logical, reusable components
- Creating custom data structures for domain-specific problems (e.g., JobPost for job listings)
- Building scalable applications with modular architecture
- Implementing business logic and data validation

---

## 3. File I/O and CSV Processing

**Core Concepts:**
- Opening and reading files
- CSV (Comma-Separated Values) parsing
- String manipulation (strip, split)
- Dictionary creation from structured data
- Data transformation and organization
- Column-based data structures

**Key Examples:**

```python
import csv

# Reading CSV file
with open('data.csv', 'r') as file:
    csv_reader = csv.reader(file)
    headers = next(csv_reader)  # First row contains headers
    
    data_dict = {header: [] for header in headers}
    
    for row in csv_reader:
        for header, value in zip(headers, row):
            data_dict[header].append(value)

# Accessing data by column name
print(data_dict['salary'])  # All salary values
print(data_dict['location'])  # All location values
```

**Concepts Explained:**

- **CSV Format:** A simple, widely-used format for storing tabular data where each line represents a row and values are separated by commas.

- **File Context Manager:** The `with` statement ensures files are properly closed after use, even if errors occur.

- **Dictionary Comprehension:** A concise way to create dictionaries: `{key: value for item in iterable}`.

**Use Cases:**
- Loading datasets for analysis (housing prices, job data, etc.)
- Importing data from spreadsheets and databases
- Processing log files and reports
- Exchanging data between different applications
- Creating column-based data structures for efficient querying

**Example Dataset:**
The California housing dataset contains information about:
- Housing characteristics (age, rooms, bedrooms)
- Geographic data (longitude, latitude)
- Demographic information (population, households)
- Economic indicators (median income, house value)

---

## 4. NumPy for High-Performance Computing

**Core Concepts:**
- NumPy arrays for efficient numerical operations
- Performance optimization for numerical computations
- Array methods and operations
- Handling missing values (NaN)
- Broadcasting for element-wise operations
- Vectorized calculations

**Key Examples:**

```python
import numpy as np
import statistics

# Creating arrays
salaries = [50000, 60000, 70000, 80000, 90000]

# Performance comparison
# statistics.mean(): ~85.1 ms per loop
# np.mean(): ~19.2 ms per loop (4.4x faster!)

np_salaries = np.array(salaries)
average = np_salaries.mean()

# Array broadcasting for calculations
base_salaries = np.array([50000, 60000, 70000])
bonus_rates = np.array([0.1, 0.15, 0.2])

# Element-wise operation
total_salaries = base_salaries * (1 + bonus_rates)
# Result: [55000, 69000, 84000]

# Handling missing values
data_with_missing = np.array([100, 200, np.nan, 400])
clean_mean = np.nanmean(data_with_missing)  # Ignores NaN
```

**Concepts Explained:**

- **NumPy Arrays:** Homogeneous, multi-dimensional containers optimized for numerical operations. Unlike Python lists, NumPy arrays support vectorized operations.

- **Broadcasting:** NumPy automatically expands arrays of different shapes for element-wise operations, eliminating the need for explicit loops.

- **Performance:** NumPy operations are implemented in C and optimized with SIMD instructions, making them significantly faster than pure Python loops.

- **NaN Handling:** NumPy provides special functions like `nanmean()`, `nansum()`, etc., to handle missing data gracefully.

**Use Cases:**
- Financial calculations (salary projections, bonus calculations)
- Scientific computing and simulations
- Image processing (images as 2D/3D arrays)
- Machine learning feature engineering
- Statistical analysis on large datasets
- Signal processing and data transformation

**Performance Benefits:**
- 4.4x faster than standard library for mean calculations
- Memory-efficient storage of homogeneous data
- Vectorized operations eliminate Python loops
- Built-in mathematical and statistical functions

---

## 5. Pandas for Data Manipulation

**Core Concepts:**
- DataFrames as tabular data structures
- Reading CSV files into DataFrames
- Column selection and indexing
- Data exploration methods
- Accessing rows and individual elements
- DataFrame attributes (shape, columns, dtypes)

**Key Examples:**

```python
import pandas as pd

# Reading CSV data
df = pd.read_csv('housing.csv')

# Exploring the DataFrame
print(df.shape)  # (3000, 9) - 3000 rows, 9 columns
print(df.columns)  # Column names
print(df.head())  # First 5 rows

# Column selection (two methods)
total_rooms = df["total_rooms"]  # Method 1: bracket notation
bedrooms = df.total_bedrooms     # Method 2: attribute access

# Accessing individual elements
first_bedroom_count = df.total_bedrooms[0]

# Statistical summary
print(df.describe())  # Summary statistics for numerical columns
```

**Dataset Structure (California Housing):**
```
Columns (9):
- longitude: Geographic coordinate
- latitude: Geographic coordinate
- housing_median_age: Age of housing units
- total_rooms: Total number of rooms
- total_bedrooms: Total number of bedrooms
- population: Area population
- households: Number of households
- median_income: Median household income
- median_house_value: Median house value (target variable)

Shape: 3000 rows × 9 columns
```

**Concepts Explained:**

- **DataFrame:** A 2-dimensional labeled data structure with columns of potentially different types. Think of it as a spreadsheet or SQL table in Python.

- **Series:** A single column of a DataFrame. Each Series has an index and a dtype (data type).

- **Indexing:** DataFrames support both label-based indexing (column names) and position-based indexing (integer positions).

**Use Cases:**
- Exploratory Data Analysis (EDA)
- Data cleaning and preprocessing
- Statistical analysis and reporting
- Merging and joining datasets
- Time series analysis
- Preparing data for machine learning models
- Real estate market analysis (as shown with housing data)

**Common Operations:**
- `df.head()` / `df.tail()`: View first/last rows
- `df.info()`: Data types and memory usage
- `df.describe()`: Statistical summary
- `df.shape`: Dimensions of the dataset
- `df.columns`: Column names
- `df.isnull()`: Detect missing values

---

## 6. Working with Real-World Datasets

**Core Concepts:**
- Installing external packages with pip
- Loading datasets from Hugging Face
- Converting datasets to pandas DataFrames
- Working with large-scale real-world data
- Understanding dataset splits (train, test, validation)
- Data job market analysis

**Key Examples:**

```python
# Installing the datasets library
!pip install datasets

# Loading a dataset from Hugging Face
from datasets import load_dataset

dataset = load_dataset('lukebarousse/data_jobs')

# Converting to pandas DataFrame
df = dataset['train'].to_pandas()

print(df.shape)  # (785,741, 17) - Nearly 800K job postings!

# Exploring job market data
print(df.columns)
print(df.job_title_short.value_counts())  # Most common job titles
print(df.salary_year_avg.mean())  # Average annual salary
```

**Dataset Structure (Data Jobs):**
```
Columns (17):
- job_title_short: Standardized job title
- job_title: Full job title
- job_location: Job location
- job_schedule_type: Full-time, Part-time, etc.
- job_work_from_home: Remote work indicator
- salary_year_avg: Average annual salary
- salary_hour_avg: Average hourly salary
- job_skills: Required skills
- job_type_skills: Categorized skills
- company_name: Employer name
- job_posted_date: When job was posted
- ... and more

Shape: 785,741 rows × 17 columns
```

**Concepts Explained:**

- **Hugging Face Datasets:** A library providing access to thousands of public datasets commonly used in machine learning and data science.

- **Dataset Splits:** Datasets are often divided into splits (train, test, validation) for machine learning. The 'train' split typically contains the majority of the data.

- **pip Install:** Python's package installer allows you to add third-party libraries not included in the standard library.

**Use Cases:**
- Job market analysis and salary research
- Career planning and skill gap analysis
- Recruitment data analysis
- Geographic job distribution studies
- Salary benchmarking across locations and roles
- Skill demand trends over time
- Company hiring patterns

**Analysis Examples:**
```python
# Most in-demand skills
df.job_skills.str.split(',').explode().value_counts()

# Average salary by job title
df.groupby('job_title_short')['salary_year_avg'].mean().sort_values(ascending=False)

# Remote work trends
remote_percentage = df.job_work_from_home.mean() * 100

# Jobs by location
df.job_location.value_counts().head(10)
```

**Real-World Applications:**
- Building job recommendation systems
- Salary prediction models
- Skills gap analysis for education planning
- Market research for career counseling
- Competitive analysis for employers
- Economic research and labor market studies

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
