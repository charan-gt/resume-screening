# Setup Guide for AI Resume Screener

## Quick Start (5 minutes)

### Terminal 1: Start Backend

```bash
cd backend
python -m venv venv

# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate

pip install -r requirements.txt
python -m spacy download en_core_web_sm
python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

**Expected Output:**
```
Uvicorn running on http://0.0.0.0:8000
```

### Terminal 2: Start Frontend

```bash
cd frontend
npm install
npm run dev
```

**Expected Output:**
```
Local:   http://localhost:5173/
```

### Terminal 3: Test API (Optional)

```bash
curl http://localhost:8000/api/health
```

## First Time Usage

1. **Open Browser:** Navigate to `http://localhost:5173`

2. **Create a Job:**
   - Fill in job title and description
   - Click "Create Job"
   - Job skills will be extracted automatically

3. **Upload Resumes:**
   - Select the job you created
   - Click upload area and select resume files
   - Supported formats: TXT, PDF, DOCX

4. **Screen Resumes:**
   - Click "🚀 Start Screening"
   - Wait for processing
   - View ranked results

## Common Issues & Solutions

### Python Virtual Environment Issues

**Problem:** `python: command not found`
```bash
# Use python3 on macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### Pip Install Fails

```bash
# Upgrade pip
pip install --upgrade pip

# Reinstall requirements
pip install -r requirements.txt
```

### spaCy Model Issues

```bash
# Download manually
python -m spacy download en_core_web_sm

# Or reinstall
pip uninstall spacy
pip install spacy
python -m spacy download en_core_web_sm
```

### Node/npm Issues

```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Port Already in Use

**Backend (8000):**
```bash
# Use different port
python -m uvicorn app.main:app --port 8001
```

**Frontend (5173):**
Update `vite.config.js` port setting

### CORS/Connection Issues

Ensure both services are running:
- Backend: `http://localhost:8000` ✓
- Frontend: `http://localhost:5173` ✓

## Performance Notes

- **First Run**: Takes 2-5 mins to download BERT and spaCy models (~500MB)
- **Screening**: 1-2 seconds per resume depending on resume length
- **Database**: Resumes and jobs are stored in `resume_screener.db`

## File Locations

- Backend code: `./backend/app/`
- Frontend code: `./frontend/src/`
- Database: `./backend/resume_screener.db`
- Logs: Terminal output

## Next Steps

- Read [README.md](README.md) for feature details
- Check API documentation at `http://localhost:8000/docs`
- Customize skills in `backend/app/nlp_processor.py`
- Modify scoring weights as needed

## Support

Run all three terminals and check logs for errors:
1. Backend terminal (Uvicorn logs)
2. Frontend terminal (Vite logs)
3. Browser console (F12)
