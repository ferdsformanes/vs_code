# 🧑‍💻 How to Set Up Jupyter Notebook in VS Code (Step-by-Step)

## 1. Install Required Extensions

Open VS Code → Extensions (Ctrl + Shift + X) and install:

* Python extension (by Microsoft)  
* Jupyter extension (by Microsoft)  

---

## 2. Install Jupyter in Python

Open the terminal in VS Code and run:

```bash
pip install notebook
```

---

## 3. Verify Jupyter Installation

After installing, run:

```bash
jupyter --version
```

If installed correctly, it will display the Jupyter version.  

You can also check by running:

```bash
jupyter notebook
```

This should open Jupyter in your browser.

---

## 4. Open Your Project Folder

* Click File → Open Folder  
* Select your working directory  

---

## 5. Create a Jupyter Notebook

* Press Ctrl + Shift + P  
* Type: `Jupyter: Create New Notebook`  
* Or create a file with `.ipynb` extension  

---

## 6. Select Python Interpreter (Kernel)

* Click “Select Kernel” at the top right  
* Choose your Python interpreter  

---

## 7. Write and Run Code

* Each block is a cell  
* Type Python code inside a cell  
* Click Run or press **Shift + Enter**  

Example:

```import pandas as pd

df = pd.DataFrame({
    "device": ["R1", "R2", "SW1"],
    "ip_address": ["192.168.1.1", "192.168.1.2", "192.168.1.10"]
})
df
```

## 9. Useful Shortcuts

* Shift + Enter → Run cell  
* A → Add cell above  
* B → Add cell below  
* DD → Delete cell  

---

## ✅ Summary

* Install required extensions  
* Install and verify Jupyter  
* Create `.ipynb` file  
* Run cells interactively  


References: https://code.visualstudio.com/docs/datascience/jupyter-notebooks
