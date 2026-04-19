# 🧑‍💻 Using Jupyter Notebook in VS Code

## 1. Install Required Extensions

Open VS Code → Extensions (Ctrl + Shift + X) and install:

* Python extension (by Microsoft)
* Jupyter extension (by Microsoft)

## 2. Install Jupyter in Python

Open the terminal in VS Code and run:

```bash
pip install notebook
```

## 3. Open Your Project Folder

* Click File → Open Folder
* Select your working directory

## 4. Create a Jupyter Notebook

* Press Ctrl + Shift + P
* Type: Jupyter: Create New Notebook
* Or create a file with `.ipynb` extension

## 5. Select Python Interpreter (Kernel)

* Click “Select Kernel” at the top right
* Choose your Python environment (venv or system Python)

## 6. Write and Run Code

* Each block is a cell
* Type Python code inside a cell
* Click Run or press Shift + Enter

Example:

```python
import pandas as pd

df = pd.DataFrame({"a": [1, 2, 3]})
df
```

## 7. View Output Instantly

* Output appears below each cell
* Useful for data analysis, visualization, and debugging

## 8. Useful Shortcuts

* Shift + Enter → Run cell
* A → Add cell above
* B → Add cell below
* DD → Delete cell

## 9. (Optional) Use Virtual Environment

If using venv:

```bash
python -m venv .venv
```

Then select it as your kernel in VS Code.

## ✅ Summary

* Install required extensions
* Install Jupyter
* Create `.ipynb` file
* Run cells interactively
