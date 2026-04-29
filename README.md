# 📦 1. IMPORTING MODULES

### Basic imports

```python
import math
import random
```

### Import specific functions

```python
from math import sqrt, pi
```

### Import with alias

```python
import numpy as np
import pandas as pd
```

### Import custom modules

```python
from models.farm import Farm
```

---

# 📁 2. FILE HANDLING

### Read a CSV file

```python
import pandas as pd

df = pd.read_csv("file.csv")
```

### Handle missing file safely

```python
try:
    df = pd.read_csv("file.csv")
except FileNotFoundError:
    print("File not found")
```

### Save file

```python
df.to_csv("output.csv", index=False)
```

---

# 🧱 3. CLASSES (OOP)

### Basic class

```python
class Person:
    def __init__(self, name):
        self.name = name
```

### Method

```python
class Person:
    def greet(self):
        return "Hello"
```

### Encapsulation (private variable)

```python
class Account:
    def __init__(self):
        self._balance = 0
```

### Raise exception

```python
if value < 0:
    raise ValueError("Invalid value")
```

---

# 📊 4. NUMPY BASICS

### Create array

```python
import numpy as np

arr = np.array([1, 2, 3])
```

### Basic operations

```python
np.mean(arr)
np.min(arr)
np.max(arr)
```

---

# 🧾 5. PANDAS DATAFRAME BASICS

### Create DataFrame

```python
import pandas as pd

data = {"A": [1, 2], "B": [3, 4]}
df = pd.DataFrame(data)
```

### View data

```python
df.head()
df.info()
df.describe()
```

### Select column

```python
df["A"]
```

### Select multiple columns

```python
df[["A", "B"]]
```

---

# 🧹 6. DATA CLEANING

### Check missing values

```python
df.isnull()
df.isnull().sum()
```

### Fill missing values

```python
df.fillna(0, inplace=True)
df["col"].fillna(df["col"].mean(), inplace=True)
```

### Drop missing values

```python
df.dropna(inplace=True)
```

### Remove duplicates

```python
df.drop_duplicates(inplace=True)
```

---

# ➕ 7. ADDING / MODIFYING COLUMNS

### Add new column

```python
df["new_col"] = df["A"] + df["B"]
```

### Conditional column

```python
df["flag"] = df["A"] > 10
```

### Using conditions (multiple)

```python
df["category"] = df["A"].apply(lambda x: "High" if x > 10 else "Low")
```

### Using numpy where

```python
import numpy as np

df["category"] = np.where(df["A"] > 10, "High", "Low")
```

---

# 🔍 8. FILTERING DATA

### Filter rows

```python
df[df["A"] > 10]
```

### Multiple conditions

```python
df[(df["A"] > 10) & (df["B"] < 5)]
```

---

# 📊 9. GROUPING & AGGREGATION

### Group by

```python
df.groupby("category").mean()
```

### Multiple aggregations

```python
df.groupby("category").agg({
    "A": "mean",
    "B": "sum"
})
```

---

# 🔄 10. SORTING

```python
df.sort_values("A", ascending=False)
```

---

# 🔢 11. NORMALIZATION (MIN-MAX)

### Using sklearn

```python
from sklearn.preprocessing import MinMaxScaler

scaler = MinMaxScaler()
df[["A"]] = scaler.fit_transform(df[["A"]])
```

### Manual formula

```python
df["A"] = (df["A"] - df["A"].min()) / (df["A"].max() - df["A"].min())
```

---

# 📈 12. VISUALIZATION

## Line Plot

```python
import matplotlib.pyplot as plt

plt.plot(df["A"])
plt.title("Line Plot")
plt.show()
```

## Bar Chart

```python
df["A"].value_counts().plot(kind="bar")
plt.show()
```

## Histogram

```python
df["A"].plot(kind="hist")
plt.show()
```

## Scatter Plot

```python
plt.scatter(df["A"], df["B"])
plt.show()
```

## Heatmap

```python
import seaborn as sns

sns.heatmap(df.corr(), annot=True)
plt.show()
```

---

# 📅 13. DATE HANDLING

```python
df["date"] = pd.to_datetime(df["date"])
```

---

# ⚡ 14. LIST & DICTIONARY COMPREHENSIONS

### List comprehension

```python
[x for x in range(10) if x > 5]
```

### Dictionary comprehension

```python
{k: k*k for k in range(5)}
```

---

# 🔐 15. SECURITY (TOKENS)

```python
import secrets

token = secrets.token_hex(16)
```

---

# 🪵 16. LOGGING

### Basic setup (usually in main file)

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s"
)
```

### Using logger in other files/modules

```python
import logging

logger = logging.getLogger(__name__)

logger.info("Info message")
logger.warning("Warning message")
logger.error("Error message")
```

---

# 🧪 17. TESTING (UNIT TESTING + PYTEST)

## 🔹 Basic Unit Test Function

```python
def add(a, b):
    return a + b

def test_add():
    assert add(2, 3) == 5
```

---

## 🔹 Multiple Test Cases

```python
def test_cases():
    assert add(1, 1) == 2
    assert add(0, 5) == 5
    assert add(-1, 1) == 0
```

---

## 🔹 Testing with Expected Exception

```python
import pytest

def divide(a, b):
    return a / b

def test_divide_zero():
    with pytest.raises(ZeroDivisionError):
        divide(5, 0)
```

---

## 🔹 Using Fixtures (Reusable Setup)

```python
import pytest

@pytest.fixture
def sample_data():
    return [1, 2, 3]

def test_sum(sample_data):
    assert sum(sample_data) == 6
```

---

## 🔹 Running Tests

### Run all tests

```bash
pytest
```

### Run specific file

```bash
pytest test_file.py
```

### Run with verbose output

```bash
pytest -v
```

### Run specific test function

```bash
pytest test_file.py::test_add
```

---

## 🔹 Naming Conventions (IMPORTANT)

* Test file name → starts with `test_`
* Test function name → starts with `test_`

Example:

```bash
test_math.py
test_data.py
```

---

# ⚠️ 18. EXCEPTION HANDLING

```python
try:
    x = int("abc")
except ValueError:
    print("Conversion failed")
```
