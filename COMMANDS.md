# Smart Civic Guardian — Terminal Commands

All PowerShell commands below automatically enter the inner `smart-civic-guardian-main` folder if you run them from `C:\Users\raksh\Downloads\smart-civic-guardian-main`.

---

## 1. Install All Requirements

**PowerShell:**
```powershell
if (Test-Path "smart-civic-guardian-main\run.py") { Set-Location "smart-civic-guardian-main" }; pip install -r requirements.txt; pip install -r backend/requirements.txt; pip install -r frontend/requirements.txt
```

**Command Prompt (cmd) / Git Bash** *(run from inside `smart-civic-guardian-main\smart-civic-guardian-main`)*:
```cmd
pip install -r requirements.txt && pip install -r backend/requirements.txt && pip install -r frontend/requirements.txt
```

---

## 2. Run Backend Only

Starts the dedicated Backend REST API server on `http://127.0.0.1:5000`:

```powershell
if (Test-Path "smart-civic-guardian-main\run.py") { Set-Location "smart-civic-guardian-main" }; python backend/run.py
```

---

## 3. Run Frontend Only

Starts the dedicated Frontend web server on `http://127.0.0.1:3000` (connects to backend on port `5000`):

```powershell
if (Test-Path "smart-civic-guardian-main\run.py") { Set-Location "smart-civic-guardian-main" }; python frontend/run.py
```

---

## 4. Run Both Frontend and Backend at the Same Time

### Option A: Separate Backend (`:5000`) + Frontend (`:3000`) services (PowerShell)
Starts Backend in a new PowerShell window and Frontend in the current terminal:

```powershell
if (Test-Path "smart-civic-guardian-main\run.py") { Set-Location "smart-civic-guardian-main" }; Start-Process powershell -ArgumentList "-NoExit", "-Command", "python backend/run.py"; python frontend/run.py
```

### Option B: Unified Full-Stack App (single process)
Serves both the website and REST API together on `http://127.0.0.1:5000`:

```powershell
if (Test-Path "smart-civic-guardian-main\run.py") { Set-Location "smart-civic-guardian-main" }; python run.py
```

---

## 5. Install All Requirements & Run Both Frontend and Backend at the Same Time

### Separate Backend (`:5000`) + Frontend (`:3000`) (PowerShell)
```powershell
if (Test-Path "smart-civic-guardian-main\run.py") { Set-Location "smart-civic-guardian-main" }; pip install -r requirements.txt; pip install -r backend/requirements.txt; pip install -r frontend/requirements.txt; Start-Process powershell -ArgumentList "-NoExit", "-Command", "python backend/run.py"; python frontend/run.py
```

### Unified Full-Stack (`:5000`) (PowerShell)
```powershell
if (Test-Path "smart-civic-guardian-main\run.py") { Set-Location "smart-civic-guardian-main" }; pip install -r requirements.txt; pip install -r backend/requirements.txt; pip install -r frontend/requirements.txt; python run.py
```
