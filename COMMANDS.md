# Smart Civic Guardian — Terminal Commands

Run these commands from the project root folder (the folder containing `run.py`), or from its parent folder(s) — the snippets below automatically locate `run.py` even if the repo is nested inside `smart-civic-guardian-main`.

---

## 1. Install All Requirements

**Windows (PowerShell):**
```powershell
while (-not (Test-Path "run.py") -and (Test-Path "smart-civic-guardian-main")) { Set-Location "smart-civic-guardian-main" }; python -m pip install -r requirements.txt; python -m pip install -r backend/requirements.txt; python -m pip install -r frontend/requirements.txt
```

**Windows (Command Prompt / cmd):**
```cmd
if not exist run.py (if exist smart-civic-guardian-main\run.py (cd smart-civic-guardian-main) else if exist smart-civic-guardian-main\smart-civic-guardian-main\run.py (cd smart-civic-guardian-main\smart-civic-guardian-main))
python -m pip install -r requirements.txt && python -m pip install -r backend/requirements.txt && python -m pip install -r frontend/requirements.txt
```

**macOS / Linux (bash / zsh):**
```bash
while [ ! -f "run.py" ] && [ -d "smart-civic-guardian-main" ]; do cd smart-civic-guardian-main; done
python3 -m pip install -r requirements.txt && python3 -m pip install -r backend/requirements.txt && python3 -m pip install -r frontend/requirements.txt
```

---

## 2. Run Backend Only

Starts the dedicated Backend REST API server on `http://127.0.0.1:5000`:

**Windows (PowerShell):**
```powershell
while (-not (Test-Path "run.py") -and (Test-Path "smart-civic-guardian-main")) { Set-Location "smart-civic-guardian-main" }; python backend/run.py
```

**Windows (Command Prompt / cmd):**
```cmd
if not exist run.py (if exist smart-civic-guardian-main\run.py (cd smart-civic-guardian-main) else if exist smart-civic-guardian-main\smart-civic-guardian-main\run.py (cd smart-civic-guardian-main\smart-civic-guardian-main))
python backend/run.py
```

**macOS / Linux (bash / zsh):**
```bash
while [ ! -f "run.py" ] && [ -d "smart-civic-guardian-main" ]; do cd smart-civic-guardian-main; done
python3 backend/run.py
```

---

## 3. Run Frontend Only

Starts the dedicated Frontend web server on `http://127.0.0.1:3000` (connects to backend on port `5000`):

**Windows (PowerShell):**
```powershell
while (-not (Test-Path "run.py") -and (Test-Path "smart-civic-guardian-main")) { Set-Location "smart-civic-guardian-main" }; python frontend/run.py
```

**Windows (Command Prompt / cmd):**
```cmd
if not exist run.py (if exist smart-civic-guardian-main\run.py (cd smart-civic-guardian-main) else if exist smart-civic-guardian-main\smart-civic-guardian-main\run.py (cd smart-civic-guardian-main\smart-civic-guardian-main))
python frontend/run.py
```

**macOS / Linux (bash / zsh):**
```bash
while [ ! -f "run.py" ] && [ -d "smart-civic-guardian-main" ]; do cd smart-civic-guardian-main; done
python3 frontend/run.py
```

---

## 4. Run Both Frontend and Backend at the Same Time

### Option A: Separate Backend (`:5000`) + Frontend (`:3000`) services

**Windows (PowerShell):**
```powershell
while (-not (Test-Path "run.py") -and (Test-Path "smart-civic-guardian-main")) { Set-Location "smart-civic-guardian-main" }; Start-Process powershell -ArgumentList "-NoExit", "-Command", "python backend/run.py"; python frontend/run.py
```

**Windows (Command Prompt / cmd):**
```cmd
if not exist run.py (if exist smart-civic-guardian-main\run.py (cd smart-civic-guardian-main) else if exist smart-civic-guardian-main\smart-civic-guardian-main\run.py (cd smart-civic-guardian-main\smart-civic-guardian-main))
start "Backend" cmd /k python backend/run.py && python frontend/run.py
```

**macOS / Linux (bash / zsh):**
```bash
while [ ! -f "run.py" ] && [ -d "smart-civic-guardian-main" ]; do cd smart-civic-guardian-main; done
python3 backend/run.py & python3 frontend/run.py
```

### Option B: Unified Full-Stack App (single process)
Serves both the website and REST API together on `http://127.0.0.1:5000`:

**Windows (PowerShell):**
```powershell
while (-not (Test-Path "run.py") -and (Test-Path "smart-civic-guardian-main")) { Set-Location "smart-civic-guardian-main" }; python run.py
```

**Windows (Command Prompt / cmd):**
```cmd
if not exist run.py (if exist smart-civic-guardian-main\run.py (cd smart-civic-guardian-main) else if exist smart-civic-guardian-main\smart-civic-guardian-main\run.py (cd smart-civic-guardian-main\smart-civic-guardian-main))
python run.py
```

**macOS / Linux (bash / zsh):**
```bash
while [ ! -f "run.py" ] && [ -d "smart-civic-guardian-main" ]; do cd smart-civic-guardian-main; done
python3 run.py
```

---

## 5. Install All Requirements & Run Both Frontend and Backend at the Same Time

### Separate Backend (`:5000`) + Frontend (`:3000`)

**Windows (PowerShell):**
```powershell
while (-not (Test-Path "run.py") -and (Test-Path "smart-civic-guardian-main")) { Set-Location "smart-civic-guardian-main" }; python -m pip install -r requirements.txt; python -m pip install -r backend/requirements.txt; python -m pip install -r frontend/requirements.txt; Start-Process powershell -ArgumentList "-NoExit", "-Command", "python backend/run.py"; python frontend/run.py
```

**Windows (Command Prompt / cmd):**
```cmd
if not exist run.py (if exist smart-civic-guardian-main\run.py (cd smart-civic-guardian-main) else if exist smart-civic-guardian-main\smart-civic-guardian-main\run.py (cd smart-civic-guardian-main\smart-civic-guardian-main))
python -m pip install -r requirements.txt && python -m pip install -r backend/requirements.txt && python -m pip install -r frontend/requirements.txt && start "Backend" cmd /k python backend/run.py && python frontend/run.py
```

**macOS / Linux (bash / zsh):**
```bash
while [ ! -f "run.py" ] && [ -d "smart-civic-guardian-main" ]; do cd smart-civic-guardian-main; done
python3 -m pip install -r requirements.txt && python3 -m pip install -r backend/requirements.txt && python3 -m pip install -r frontend/requirements.txt && (python3 backend/run.py & python3 frontend/run.py)
```

### Unified Full-Stack (`:5000`)

**Windows (PowerShell):**
```powershell
while (-not (Test-Path "run.py") -and (Test-Path "smart-civic-guardian-main")) { Set-Location "smart-civic-guardian-main" }; python -m pip install -r requirements.txt; python -m pip install -r backend/requirements.txt; python -m pip install -r frontend/requirements.txt; python run.py
```

**Windows (Command Prompt / cmd):**
```cmd
if not exist run.py (if exist smart-civic-guardian-main\run.py (cd smart-civic-guardian-main) else if exist smart-civic-guardian-main\smart-civic-guardian-main\run.py (cd smart-civic-guardian-main\smart-civic-guardian-main))
python -m pip install -r requirements.txt && python -m pip install -r backend/requirements.txt && python -m pip install -r frontend/requirements.txt && python run.py
```

**macOS / Linux (bash / zsh):**
```bash
while [ ! -f "run.py" ] && [ -d "smart-civic-guardian-main" ]; do cd smart-civic-guardian-main; done
python3 -m pip install -r requirements.txt && python3 -m pip install -r backend/requirements.txt && python3 -m pip install -r frontend/requirements.txt && python3 run.py
```
