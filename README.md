# PAI Assignment 1 - Student Marks Analysis

**Course:** Programming for Artificial Intelligence (Fall 2026)  
**Assignment:** Assignment-01 (in pairs)  
**Student 1:**  Noman Nadeem / CSD241060
**Student 2:** Raif Ur Rehman / CSD241008

## Part (a): Create a virtual environment

### Commands used
```bash
# 1. Install uv (Windows PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# 2. Create the project folder
mkdir pai-a1
cd pai-a1

# 3. Create a virtual environment inside it
uv venv

# 4. Activate the virtual environment (Windows PowerShell)
.venv\Scripts\Activate.ps1

# (Alternative activation on Command Prompt)
# .venv\Scripts\activate.bat
```

### Why a virtual environment is needed
A virtual environment keeps this project's Python packages separate from other projects and the system Python. This avoids version conflicts between libraries and makes the project easy to reproduce on another computer using `requirements.txt`.

## Part (b): Install the libraries

### Commands used
```bash
# Install NumPy, Pandas and Matplotlib
uv pip install numpy pandas matplotlib

# Save the installed packages
uv pip freeze > requirements.txt

# Run the environment check
python check_env.py
```

## How to run the analysis
```bash
# Make sure the virtual environment is activated, then run:
python analysis.py
```

## Files in this repository
- `.gitignore` - ignores the virtual environment folder (`.venv`) and cache files
- `README.md` - this file (commands and explanation)
- `requirements.txt` - installed packages list
- `check_env.py` - prints library versions and environment folder
- `students.csv` - sample marks data (40 students)
- `analysis.py` - NumPy analysis for Parts (c) to (h)
