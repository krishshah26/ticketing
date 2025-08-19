# Lead Generation Platform - Setup Guide

## Step 1: Unzip the folder 'lead_gen'
Extract in Downloads or wherever you feel good

## Step 2: Do you have Python? Confirm it!

### Windows (PowerShell)
Open PowerShell and try these:
```powershell
python --version
py --version
py -0p
```

### macOS (Terminal)  
Open Terminal and try these:
```bash
python3 --version
python3.10 --version
```

**What you're looking for:** Python 3.10.x (like 3.10.7)  
**If you see that** → Skip to Step 4  
**If you don't** → Continue to Step 3

---

## Step 3: Install Python 3.10.7 (if you don't have it)

We specifically need Python 3.10.7 because it plays nicely with all our packages.

### Download links:
- **Windows 64-bit:** https://www.python.org/ftp/python/3.10.7/python-3.10.7-amd64.exe
- **Windows 32-bit:** https://www.python.org/ftp/python/3.10.7/python-3.10.7.exe  
- **macOS:** https://www.python.org/ftp/python/3.10.7/python-3.10.7-macos11.pkg

### Installation tips:
**Windows:**  **CHECK "Add Python 3.10 to PATH"** (super important!)  
**macOS:** Just run the installer, it handles everything.

---

## Step 4: Set up the project

### Windows Setup:
```powershell
# Navigate to your project folder
cd "C:\Users\YourName\Downloads\lead_gen"

# Double-check Python 3.10 is available
py -3.10 --version

# Create a clean environment
py -3.10 -m venv .venv

# Activate it (you should see (.venv) appear in your prompt)
.\.venv\Scripts\Activate

# Upgrade the basics
python -m pip install --upgrade pip setuptools wheel

# Install our packages
pip install -r requirements.txt

# Install the browser for scraping
python -m playwright install chromium

# Run! 
streamlit run app_chat.py
```

### macOS Setup:
```bash
# Navigate to your project folder
cd ~/Downloads/lead_gen

# Double-check Python 3.10 is available
python3.10 --version

# Create a clean environment
python3.10 -m venv .venv

# Activate it (you should see (.venv) in your prompt)
source .venv/bin/activate

# Upgrade the basics
python -m pip install --upgrade pip setuptools wheel

# Install our packages
pip install -r requirements.txt

# Install the browser for scraping
python -m playwright install chromium

# Run! 
streamlit run app_chat.py
```

---

## What to expect:

1. **Browser opens automatically** to ex:http://localhost:8501 
**Important:** Each person will get their own local URL when they run the app.

2. **You see the Lead Generation Platform dashboard**
3. **Ready to start scraping leads!**

---

## Common Problems and solutions:

**"Python not found"** -> Make sure you installed Python and checked "Add to PATH"

**"streamlit not found"** -> Try `python -m streamlit run app_chat.py` instead

**Permission errors** -> Run PowerShell/Terminal as administrator

**Package install fails** -> Try installing packages one by one:
```bash
pip install streamlit==1.28.0
pip install pandas==2.1.4
pip install plotly==5.17.0
pip install numpy==1.24.3
pip install playwright==1.40.0
```

**Playwright browser fails** → Run `playwright install chromium` again

---


