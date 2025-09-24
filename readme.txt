Pandas Orders Analysis

Overview
- Small project to explore a retail-style orders dataset with pandas in a Jupyter notebook.
- Primary artifact: pandas.ipynb

Dataset
- File: orders.csv
- Size: 40 rows × 9 columns
- Columns:
  - OrderID (int)
  - CustomerName (str)
  - Product (str)
  - Category (str)
  - Quantity (int)
  - Price (float)
  - OrderDate (YYYY-MM-DD)
  - Shipped ("Yes"/"No")
  - Country (str)

Project structure
- requirements.txt  → Python dependencies (pandas, jupyter, etc.)
- startup.sh        → Creates .venv, upgrades pip, installs requirements
- pandas.ipynb      → Notebook for exploration and analysis
- orders.csv        → Sample dataset

Setup
1) Go to the project directory:
   cd /home/npandey/projects/test/pandas

2) Create and populate a virtual environment (script):
   bash startup.sh

3) Activate the environment (if not already active):
   source .venv/bin/activate

Jupyter usage
- (One-time) Register this venv as a Jupyter kernel:
  python -m ipykernel install --user --name pandas-venv --display-name "Python (.venv pandas)"

- Launch Jupyter and select the kernel:
  jupyter lab
  In Jupyter: open pandas.ipynb → Kernel → Change kernel → "Python (.venv pandas)" → Restart Kernel

Notebook starter
Use this in the first cell if needed:

```python
import pandas as pd

df = pd.read_csv('orders.csv')
df.head()
```

Useful snippets
- Total revenue:
```python
df.assign(Revenue=df['Quantity'] * df['Price'])['Revenue'].sum()
```
- Orders per country:
```python
df['Country'].value_counts()
```
- Shipped rate:
```python
df['Shipped'].value_counts(normalize=True)
```

Troubleshooting
- ModuleNotFoundError: No module named 'pandas'
  - Ensure the venv is active and the notebook kernel is "Python (.venv pandas)".
  - In a notebook cell, run: %pip install -r requirements.txt (or %pip install pandas)
- File not found for orders.csv
  - Start Jupyter from the project root or adjust the path to the CSV.
