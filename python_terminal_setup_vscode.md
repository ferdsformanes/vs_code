# Setting Up Python as Default Terminal in VS Code (Windows 11)

This guide shows how to configure Visual Studio Code (VS Code) so that the integrated terminal opens directly in Python.

---

## Step 1: Find Your Python Path
1. Open **PowerShell** (or Command Prompt).
2. Run the command:
```powershell
python -c "import sys; print(sys.executable)"
```
3. Copy the full path it prints. Example:
```
C:\Users\Ferds\AppData\Local\Programs\Python\Python311\python.exe
```

---

## Step 2: Open VS Code Settings (JSON)
1. Open VS Code.
2. Press **Ctrl + ,** to open Settings.
3. Click the **Open Settings (JSON)** icon (top-right, looks like `{}`).

---

## Step 3: Add Python Terminal Profile
In the `settings.json` file, search terminal.integrated.profiles.windows and add the following snippet (replace with your Python path):

```json
"terminal.integrated.profiles.windows": {
    "Python": {
        "path": "C:\\Users\\Ferds\\AppData\\Local\\Programs\\Python\\Python311\\python.exe"
    },
    "PowerShell": {
        "path": "C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe"
    }
},
"terminal.integrated.defaultProfile.windows": "Python"
```

- This creates a **Python terminal profile**.
- The last line sets **Python as the default terminal**.

---

## Step 4: Open the Terminal
1. Press **Ctrl + `** (backtick).
2. The terminal should start in Python immediately, showing the `>>>` prompt.

---

✅ **Done!** Every time you open the terminal in VS Code, it will automatically start Python.

---

## Optional: Python Interactive in VS Code
- Install the **Python extension** in VS Code.
- Press **Ctrl+Shift+P → Python: Start REPL** to open Python without changing settings.
- For code cells, use `# %%` in your `.py` file and run with **Run Cell** buttons.

---

This setup is perfect for quickly testing Python code directly in VS Code's terminal.

