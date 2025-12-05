# Setup Day 1: Development Environment
## Junior Data Engineer Journey - Documentation

> **Completed on:** November 23, 2025  
> **Duration:** ~2-3 hours  
> **Status:** ✅ Complete

---

## 📋 Overview

Setup Day 1 focuses on preparing the complete development environment needed for the 6-week Data Engineering journey. This includes Python, PostgreSQL, VS Code, Git, and GitHub setup.

---

## 🎯 Objectives

By the end of Setup Day 1, you will have:
- ✅ Python 3.13.7 installed and working
- ✅ PostgreSQL 14.12 installed and running
- ✅ VS Code configured for Python development
- ✅ Database connection from Python verified
- ✅ Git configured for version control
- ✅ GitHub repository created and pushed

---

## 🛠️ Tools Installed

| Tool | Version | Purpose |
|------|---------|---------|
| Python | 3.13.7 (64-bit) | Programming language |
| PostgreSQL | 14.12 | Database system |
| VS Code | Latest | Code editor |
| Git | 2.28.0 | Version control |
| psycopg2-binary | Latest | Python-PostgreSQL adapter |

---

## 📝 Step-by-Step Process

### Step 1: Environment Verification (15 min)

#### 1.1 Check Python Installation

```bash
# Check Python version
python --version
# Output: Python 3.13.7

# Find Python location
where python
# Output: C:\Python313\python.exe
```

#### 1.2 Check PostgreSQL Installation

```bash
# Check PostgreSQL version
psql --version
# Output: psql (PostgreSQL) 14.12

# Find PostgreSQL location
where psql
# Output: C:\Program Files\PostgreSQL\14\bin\psql.exe
```

#### 1.3 Check Git Installation

```bash
# Check Git version
git --version
# Output: git version 2.28.0.windows.1
```

---

### Step 2: PostgreSQL Service Setup (15 min)

#### 2.1 Start PostgreSQL Service

**Method 1: Via Windows Services (Recommended)**

1. Press `Win + R`
2. Type: `services.msc`
3. Find: `postgresql-x64-14`
4. Right-click → **Start**
5. Right-click → **Properties**
6. Set **Startup type** to: **Automatic**
7. Click **Apply** → **OK**

**Method 2: Via Command Line**

```bash
# Run as Administrator
net start postgresql-x64-14
```

#### 2.2 Verify Service is Running

```bash
# Connect to PostgreSQL
psql -U postgres

# You'll be prompted for password
# Enter your PostgreSQL password
```

---

### Step 3: Database Setup (20 min)

#### 3.1 Create Learning Database

```sql
-- In psql prompt
CREATE DATABASE de_learning;

-- List all databases
\l

-- Connect to new database
\c de_learning

-- Create test table
CREATE TABLE test_connection (
    id SERIAL PRIMARY KEY,
    message TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Insert test data
INSERT INTO test_connection (message) 
VALUES ('Hello from PostgreSQL!');

-- Query test data
SELECT * FROM test_connection;

-- Exit psql
\q
```

---

### Step 4: Python Libraries Installation (20 min)

#### 4.1 Install Core Libraries

```bash
# Install PostgreSQL adapter
pip install psycopg2-binary

# Install data manipulation libraries
pip install pandas numpy

# Install Jupyter notebook
pip install jupyter notebook

# Install additional utilities
pip install python-dotenv sqlalchemy
```

#### 4.2 Verify Installation

```bash
# Check installed packages
pip list | grep psycopg2
pip list | grep pandas
```

---

### Step 5: Python-PostgreSQL Connection Test (15 min)

#### 5.1 Create Test Script

Create file: `test_db.py`

```python
import psycopg2

try:
    # Connect to PostgreSQL
    conn = psycopg2.connect(
        host="localhost",
        database="de_learning",
        user="postgres",
        password="your_password",  # Replace with your password
        port=5432
    )
    
    print("[SUCCESS] Connected to PostgreSQL successfully!")

    # Create cursor
    cursor = conn.cursor()
    
    # Test query: Get PostgreSQL version
    cursor.execute("SELECT version();")
    version = cursor.fetchone()
    print(f"\nPostgreSQL version: {version[0][:80]}...")
    
    # Test query: Insert data
    cursor.execute("""
        INSERT INTO test_connection (message) 
        VALUES ('Connection test from Python at ' || CURRENT_TIMESTAMP)
        RETURNING id, message, created_at;
    """)
    result = cursor.fetchone()
    print(f"\n[SUCCESS] Data inserted!")
    print(f"ID: {result[0]}, Message: {result[1]}")
    
    # Commit changes
    conn.commit()
    
    # Close connection
    cursor.close()
    conn.close()
    print("\n[SUCCESS] Connection closed properly!")
    
except Exception as e:
    print(f"[ERROR] {e}")
```

#### 5.2 Run Test Script

```bash
python test_db.py
```

**Expected Output:**
```
[SUCCESS] Connected to PostgreSQL successfully!

PostgreSQL version: PostgreSQL 14.12, compiled by Visual C++ build 1914, 64-bit...

[SUCCESS] Data inserted!
ID: 2, Message: Connection test from Python at 2025-11-23 ...

[SUCCESS] Connection closed properly!
```

---

### Step 6: VS Code Configuration (15 min)

#### 6.1 Install Python Extension

1. Open VS Code
2. Click Extensions icon (Ctrl+Shift+X)
3. Search: **"Python"**
4. Install: **Python by Microsoft**
5. Reload VS Code

#### 6.2 Configure Python Path

Create `.vscode/settings.json` in project folder:

```json
{
    "python.defaultInterpreterPath": "C:\\Python313\\python.exe",
    "python.analysis.extraPaths": [
        "C:\\Python313\\Lib\\site-packages"
    ],
    "python.autoComplete.extraPaths": [
        "C:\\Python313\\Lib\\site-packages"
    ]
}
```

#### 6.3 Test Python in VS Code

Create `test.py`:

```python
import sys

print("Python is working!")
print(f"Python version: {sys.version}")
print(f"Python path: {sys.executable}")
```

Run in terminal:
```bash
python test.py
```

---

### Step 7: Git Configuration (10 min)

#### 7.1 Set Git Identity

```bash
# Set name
git config --global user.name "MahfudWaluyo"

# Set email
git config --global user.email "mafudwaluyo@gmail.com"

# Verify configuration
git config --list
```

#### 7.2 Configure Credential Helper

```bash
# Save credentials securely
git config --global credential.helper wincred
```

---

### Step 8: Git Repository Setup (15 min)

#### 8.1 Initialize Local Repository

```bash
# Navigate to project folder
cd data-engineering-journey

# Initialize git
git init
```

#### 8.2 Create .gitignore

Create `.gitignore` file:

```
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
env/
venv/
*.egg-info/
.ipynb_checkpoints

# Database
*.db
*.sqlite

# IDE
.vscode/
.idea/

# OS
.DS_Store
Thumbs.db

# Secrets
.env
config.ini
*_password.txt
```

#### 8.3 First Commit

```bash
# Stage all files
git add .

# Commit
git commit -m "Initial commit - Setup environment"

# Check status
git status
```

**Expected Output:**
```
On branch master
nothing to commit, working tree clean
```

---

### Step 9: GitHub Repository Setup (20 min)

#### 9.1 Create GitHub Account

1. Visit: https://github.com/signup
2. Username: `MahfudWaluyo`
3. Email: Your email
4. Choose **Free plan**
5. Verify email

#### 9.2 Create New Repository

1. Visit: https://github.com/new
2. Repository name: `data-engineering-journey`
3. Description: `My 6-week journey to become a Junior Data Engineer`
4. Visibility: **Public**
5. Do NOT check: "Add README" or "Add .gitignore"
6. Click: **Create repository**

#### 9.3 Create Personal Access Token (PAT)

1. Visit: https://github.com/settings/tokens
2. Click: **Generate new token** → **Generate new token (classic)**
3. Note: `Data Engineering Journey - VS Code Push`
4. Expiration: **90 days**
5. Select scopes: Check **`repo`**
6. Click: **Generate token**
7. **COPY TOKEN IMMEDIATELY** (format: `ghp_xxx...`)
8. Save token securely

#### 9.4 Connect Local to GitHub

```bash
# Add remote origin
git remote add origin https://github.com/MahfudWaluyo/data-engineering-journey.git

# Verify remote
git remote -v

# Push to GitHub
git push -u origin master
```

**When prompted:**
- Username: `MahfudWaluyo`
- Password: Paste your Personal Access Token

**Expected Output:**
```
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Writing objects: 100% (5/5), 1.23 KiB | 1.23 MiB/s, done.
Total 5 (delta 0), reused 0 (delta 0)
To https://github.com/MahfudWaluyo/data-engineering-journey.git
 * [new branch]      master -> master
Branch 'master' set up to track remote branch 'master' from 'origin'.
```

#### 9.5 Verify on GitHub

Visit: https://github.com/MahfudWaluyo/data-engineering-journey

You should see:
- ✅ 3 files: `.gitignore`, `test.py`, `test_db.py`
- ✅ Commit: "Initial commit - Setup environment"
- ✅ Public repository badge

---

## 🐛 Common Issues & Solutions

### Issue 1: PostgreSQL Connection Refused

**Problem:** `connection to server at "localhost" failed: Connection refused`

**Solution:**
```bash
# Start PostgreSQL service
net start postgresql-x64-14

# Or via services.msc GUI
```

---

### Issue 2: psycopg2 Import Error in VS Code

**Problem:** `Import "psycopg2" could not be resolved`

**Solution:**
1. Library is installed but VS Code doesn't detect it
2. Create `.vscode/settings.json` with Python path
3. Reload VS Code
4. **Note:** File will run correctly even with warning

---

### Issue 3: Unicode Error with Emoji

**Problem:** `UnicodeEncodeError: 'charmap' codec can't encode character`

**Solution:**
- Avoid using emoji (✅, ❌) in Python code on Windows
- Use text alternatives: `[SUCCESS]`, `[ERROR]`

---

### Issue 4: Git Password Not Accepted

**Problem:** GitHub doesn't accept password for push

**Solution:**
- GitHub no longer accepts passwords for HTTPS operations
- Must use Personal Access Token (PAT)
- Create token at: https://github.com/settings/tokens

---

## 📊 Verification Checklist

Before moving to Setup Day 2, verify all items:

- [ ] Python runs: `python --version` shows 3.13.7
- [ ] PostgreSQL runs: `psql -U postgres` connects successfully
- [ ] Database created: `de_learning` exists
- [ ] Python connects to DB: `test_db.py` runs without error
- [ ] Git configured: `git config --list` shows name and email
- [ ] GitHub repo exists: Visit your repo URL and see files
- [ ] All files pushed: 3 files visible on GitHub

---

## 🎯 What You Achieved

**Technical Skills:**
- ✅ Environment configuration
- ✅ Database setup and management
- ✅ Python-Database integration
- ✅ Version control with Git
- ✅ Remote repository management
- ✅ Troubleshooting technical issues

**Soft Skills:**
- ✅ Problem-solving mindset
- ✅ Following documentation
- ✅ Using command line effectively
- ✅ Patience and persistence

---

## 📁 Project Structure After Setup Day 1

```
data-engineering-journey/
├── .git/                    # Git repository data
├── .vscode/
│   └── settings.json       # VS Code Python configuration
├── .gitignore              # Files to ignore in Git
├── test.py                 # Python verification script
└── test_db.py              # PostgreSQL connection test
```

---

## 🔗 Useful Links

- **GitHub Repository:** https://github.com/MahfudWaluyo/data-engineering-journey
- **PostgreSQL Docs:** https://www.postgresql.org/docs/14/
- **Python Docs:** https://docs.python.org/3/
- **Git Docs:** https://git-scm.com/doc
- **VS Code Python:** https://code.visualstudio.com/docs/python/python-tutorial

---

## 📝 Notes for Next Session

**Setup Day 2 will cover:**
1. Google Cloud Platform (GCP) free account setup
2. Additional Python libraries installation
3. First real ETL pipeline creation
4. Docker Desktop installation (for Airflow)

**Prerequisites completed:**
- ✅ All local development tools ready
- ✅ Git workflow established
- ✅ GitHub portfolio started

---

## 🎉 Congratulations!

You've successfully completed Setup Day 1 and built a solid foundation for your Data Engineering journey!

**Next:** Setup Day 2 - Cloud Setup & First Data Pipeline

---

*Documentation created: November 23, 2025*  
*Last updated: November 23, 2025*  
*Author: Junior Data Engineer Training Program*