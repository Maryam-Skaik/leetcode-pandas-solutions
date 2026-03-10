# 📊 LeetCode Pandas Solutions

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![LeetCode](https://img.shields.io/badge/LeetCode-Pandas%20Problems-orange?logo=leetcode)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter)
![Status](https://img.shields.io/badge/Status-Completed-success)
![License](https://img.shields.io/badge/License-MIT-green)

This repository contains my solutions to the **Introduction to Pandas problems on LeetCode**, implemented using **Python and the Pandas library**.

The goal of this repository is to practice **data manipulation and analysis using Pandas**, one of the most widely used libraries in **data science, machine learning pipelines, and real-world data processing**.

Each problem is documented with:

- 📝 A clear **problem description**
- 💡 The **key Pandas concept used**
- 💻 The **Python implementation**
- 🔎 A **step-by-step explanation of the solution**
- 📊 Example **DataFrame inputs and outputs**

These exercises simulate common **data analysis tasks** such as filtering data, modifying columns, aggregating information, and combining datasets.

Source of the problems:

- https://leetcode.com/problemset/pandas/

---

## 🎯 Learning Objectives

By solving these problems, the following **core Pandas skills** are practiced:

- 📊 Working with **DataFrames**
- 🔎 **Filtering and selecting rows**
- 🧮 Performing **aggregations** (`count`, `sum`, `size`)
- 🧹 **Cleaning and transforming data**
- 🔗 **Merging datasets** using `merge()`
- 🧠 Understanding **tabular data reasoning**
- 🛠 Applying **vectorized operations**

These are essential skills in:

- Data Analysis  
- Data Science  
- Machine Learning preprocessing pipelines  

Reference:  
https://pandas.pydata.org/docs/

---

## 📂 Repository Structure

Each problem is implemented in a **separate notebook or markdown file**, where the full solution is documented.

Each solution typically contains:

- Problem metadata (ID, difficulty, topic)
- Problem description
- Key Pandas concept used
- Python implementation
- Explanation of the solution
- Time and space complexity
- Example dataset


Each file corresponds to **one LeetCode Pandas problem**.

---

## 🧩 Topics Covered

The problems cover essential **Pandas operations**, including:

- DataFrame creation
- Column modification
- Row filtering
- Boolean indexing
- Sorting and selecting
- Aggregations
- Grouping using `groupby`
- Joining datasets with `merge`
- Handling structured tabular data

These operations represent common tasks performed during **data exploration and preprocessing**.

---

## 📌 Example Problem

Example problem included in this repository:

**2884. Modify Columns**

Task:

Given a DataFrame `employees` with the columns:

- `name`
- `salary`

Modify the `salary` column by **doubling each value**.

Example solution:

```python
import pandas as pd

def modifySalaryColumn(employees: pd.DataFrame) -> pd.DataFrame:
    employees['salary'] *= 2
    return employees
```

This uses a **vectorized Pandas operation**, which applies the multiplication to the entire column efficiently.

Reference problem:

https://leetcode.com/problems/modify-columns/

----

## ▶️ How to Use This Repository

1. Clone the repository

```bash
git clone https://github.com/Maryam-Skaik/leetcode-pandas-solutions.git
```

2. Navigate into the repository

```bash
cd solutions
```

3. Open any solution file to explore the problem explanation and implementation.

---

## 👩‍💻 Author

**Maryam Skaik**