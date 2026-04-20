# 🧑‍💻 How to Set Up Jupyter Notebook in VS Code (Step-by-Step)

## 1. Install Required Extensions

Open **VS Code → Extensions** (`Ctrl + Shift + X`) and install:

- **Python** extension (by Microsoft)
- **Jupyter** extension (by Microsoft)

---

## 2. Install Jupyter in Python

Open the terminal in VS Code and install Jupyter using `pip`.

### Option A: Install classic Jupyter Notebook (official and supported)

```bash
pip install notebook
```

This installs the **classic Jupyter Notebook**, as documented on https://jupyter.org/install.

### Option B: Install the full Jupyter meta-package (optional)

```bash
pip install jupyter
```

This installs Jupyter Notebook **plus additional Jupyter tools** (for example, common Jupyter server components). Either option works with VS Code.

> **Tip:** Make sure Jupyter is installed in the **same Python interpreter** that you will select as the notebook kernel (especially important when using virtual environments).

---

## 3. Verify Jupyter Installation

Run:

```bash
jupyter --version
```

If installed correctly, it will display the Jupyter version.

You can also verify by running:

```bash
jupyter notebook
```

> This command opens Jupyter in your **web browser**.
> This step is only for verification.
> In **VS Code**, notebooks run **directly inside the editor** and do not require the browser UI.

---

## 4. Open Your Project Folder

- Click **File → Open Folder**
- Select your working directory

---

## 5. Create a Jupyter Notebook

You can create a notebook in either way:

- Press `Ctrl + Shift + P` → type **`Jupyter: Create New Notebook`**
- Or create a new file with a **`.ipynb`** extension

---

## 6. Select Python Interpreter (Kernel)

- Click **“Select Kernel”** at the top right of the notebook
- Choose the Python interpreter **that has Jupyter installed**

---

## 7. Write and Run Code

- Each block is called a **cell**
- Type Python code inside a cell
- Click **Run** or press **Shift + Enter**

Example:

```python
import pandas as pd

df = pd.DataFrame({
    "device": ["R1", "R2", "SW1"],
    "ip_address": ["192.168.1.1", "192.168.1.2", "192.168.1.10"]
})

df
```

---

## 8. Save Your Notebook

- Press `Ctrl + S` to save
- The notebook will be saved as a **`.ipynb`** file

---

## 9. Useful Shortcuts

- **Shift + Enter** → Run current cell
- **A** → Add cell above
- **B** → Add cell below
- **DD** → Delete selected cell

---

## ✅ Summary

- Install required VS Code extensions
- Install Jupyter (`notebook` or `jupyter`)
- Verify installation
- Open a project folder
- Create a `.ipynb` notebook
- Select the correct Python kernel
- Run cells interactively

---

### References

- https://code.visualstudio.com/docs/datascience/jupyter-notebooks
- https://jupyter.org/install
