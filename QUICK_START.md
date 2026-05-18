# 🚀 Quick Start Guide - AI Resume Screener

## ⚡ Get Running in 5 Minutes

### Step 1: Start Backend (Terminal 1)

```bash
cd backend
python -m venv venv

# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate

pip install -r requirements.txt
python -m spacy download en_core_web_sm
python -m uvicorn app.main:app --reload
```

✅ Visit: **http://localhost:8000/docs** (API interactive docs)

### Step 2: Start Frontend (Terminal 2)

```bash
cd frontend
npm install
npm run dev
```

✅ Visit: **http://localhost:5173** (The app!)

### Step 3: Test the Application

1. **Create a Job:**
   - Copy text from `SAMPLE_JOB_DESCRIPTION.txt`
   - Paste into job description field
   - Click "Create Job"

2. **Upload Resume:**
   - Use `SAMPLE_RESUME.txt` from project root
   - Select the job you created
   - Upload the resume file

3. **Screen:**
   - Click "🚀 Start Screening"
   - See the results!

---

## 📁 What You Have

### Complete Source Code Include:

✅ **Backend (Python/FastAPI)**
- `app/main.py` - REST API with 8 endpoints
- `app/nlp_processor.py` - NLP + BERT semantic matching
- `app/database.py` - SQLite with 3 tables
- `app/schemas.py` - Data validation models

✅ **Frontend (React)**
- 4 React components with full styling
- Responsive UI (desktop & mobile)
- Real-time display of results
- File upload with progress

✅ **Database (SQLite)**
- Automatic schema creation
- Store jobs, resumes, and rankings
- Full CRUD operations

✅ **Documentation**
- `README.md` - Complete feature guide
- `SETUP.md` - Detailed setup instructions
- `DEVELOPMENT.md` - Development guide
- `SAMPLE_RESUME.txt` & `SAMPLE_JOB_DESCRIPTION.txt` - For testing

---

## 🎯 Features

### Backend Capabilities

1. **NLP Processing**
   - Skill extraction from resumes and JDs
   - Named entity recognition (spaCy)
   - Resume section parsing
   - Technical skill database (30+ skills)

2. **Semantic Matching**
   - BERT-based similarity scoring
   - Experience matching
   - Education relevance
   - Overall text similarity

3. **Intelligent Scoring**
   - Skill match (40%)
   - Experience similarity (30%)
   - Education relevance (10%)
   - Text similarity (20%)
   - **0-100 score with detailed breakdown**

4. **REST API**
   - Create jobs and resumes
   - Screen multiple resumes
   - Get rankings and historical data
   - Health checks

### Frontend Features

1. **Job Management**
   - Create/read job postings
   - View extracted skills
   - Select job for screening

2. **Resume Upload**
   - Single or batch upload
   - Auto skill extraction
   - Upload progress tracking
   - Resume selection

3. **Screening Results**
   - Ranked list (best candidates on top)
   - Color-coded scores (Excellent/Good/Fair/Poor)
   - Detailed breakdown per resume
   - Material matched skills
   - Sort by score/match/date

4. **Responsive Design**
   - Works on desktop & tablet
   - Clean, modern UI
   - Easy navigation

---

## 🛠️ Technology Stack Summary

| Component | Technology | Version |
|-----------|-----------|---------|
| Backend | FastAPI + Uvicorn | 0.104+ |
| Python | Python | 3.8+ |
| NLP | spaCy | 3.7+ |
| Semantic | Sentence-Transformers | 2.2+ |
| Frontend | React + Vite | Latest |
| Database | SQLite | Built-in |

---

## 📊 Project File Tree

```
AI-Powered_resume_Screener/
├── README.md                          # Main documentation
├── SETUP.md                           # Detailed setup guide
├── DEVELOPMENT.md                     # Dev guidelines
├── QUICK_START.md                     # This file
├── .gitignore
├── SAMPLE_RESUME.txt                  # Sample for testing
├── SAMPLE_JOB_DESCRIPTION.txt         # Sample for testing
│
├── backend/
│   ├── requirements.txt               (12 dependencies)
│   ├── .env.example
│   └── app/
│       ├── main.py                    (FastAPI with 8 endpoints)
│       ├── database.py                (SQLite ops)
│       ├── schemas.py                 (Pydantic models)
│       ├── nlp_processor.py          (NLP + scoring)
│       └── __init__.py
│
└── frontend/
    ├── package.json
    ├── vite.config.js
    ├── index.html
    ├── .env.example
    └── src/
        ├── App.jsx                    (Main component)
        ├── App.css
        ├── index.jsx
        ├── index.css
        ├── components/
        │   ├── JobForm.jsx            (+ CSS)
        │   ├── ResumeUpload.jsx       (+ CSS)
        │   ├── ScreeningButton.jsx    (+ CSS)
        │   └── Results.jsx            (+ CSS)
        └── pages/
            └── Home.jsx
```

---

## 🔧 Common Commands

### Backend

```bash
# Install dependencies
pip install -r requirements.txt

# Download NLP model
python -m spacy download en_core_web_sm

# Run server (auto-reload)
python -m uvicorn app.main:app --reload

# Run on specific port
python -m uvicorn app.main:app --port 8001

# Reset database (delete old data)
rm resume_screener.db
```

### Frontend

```bash
# Install dependencies
npm install

# Development server (with hot reload)
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

---

## 🎨 API Endpoints Reference

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/jobs` | Create job posting |
| GET | `/api/jobs` | List all jobs |
| GET | `/api/jobs/{id}` | Get specific job |
| POST | `/api/resumes` | Upload resume |
| GET | `/api/resumes` | List all resumes |
| GET | `/api/resumes/{id}` | Get specific resume |
| POST | `/api/screen` | Screen resumes (main!) |
| GET | `/api/rankings/{job_id}` | Get results |
| GET | `/api/health` | Health check |

---

## 🎓 Example Usage

### Create a Job
```json
POST /api/jobs
{
  "title": "Senior Python Developer",
  "description": "We need an experienced Python developer with FastAPI...",
  "requirements": "5+ years experience with Python"
}
```

### Screen Resumes
```json
POST /api/screen
{
  "job_id": 1,
  "resume_ids": null  // null = screen all resumes
}
```

### Response
```json
{
  "success": true,
  "results": [
    {
      "resume_id": 1,
      "filename": "john_doe.txt",
      "score": 87.5,
      "skill_match": 95.0,
      "matched_skills": ["Python", "FastAPI", "PostgreSQL"],
      "breakdown": {
        "skill_score": 40,
        "experience_score": 28,
        "education_score": 7,
        "text_similarity": 12.5
      }
    }
  ]
}
```

---

## ⚠️ Troubleshooting

### Model Download Issues
```bash
python -m spacy download en_core_web_sm
pip install --upgrade sentence-transformers
```

### Port in Use
- Backend: Use `--port 8001`
- Frontend: Edit `vite.config.js` port setting

### CORS Issues
Ensure services running on:
- Backend: `http://localhost:8000`
- Frontend: `http://localhost:5173`

### Database Reset
```bash
rm backend/resume_screener.db
# Restart backend to recreate
```

---

## 📈 Performance Notes

- **First Run**: 2-5 min (downloads ~500MB models)
- **Per Resume**: 1-2 seconds to screen
- **Supports**: Hundreds of resumes at once
- **Scale**: SQLite works for small-medium (upgrade to PostgreSQL for enterprise)

---

## 🚀 Next Steps

1. ✅ Follow Quick Start above
2. 📖 Read full [README.md](README.md) for features
3. 💻 Check [DEVELOPMENT.md](DEVELOPMENT.md) for customization
4. 🎯 Test with samples, then add your own
5. 🔧 Modify scoring algorithm as needed
6. 📦 Deploy to production (see README for options)

---

## 📞 Support Files

- **Setup Issues?** → See [SETUP.md](SETUP.md)
- **Features/Usage?** → See [README.md](README.md)
- **Want to Customize?** → See [DEVELOPMENT.md](DEVELOPMENT.md)
- **Stuck?** → Check browser console (F12) + backend logs

---

## ✨ You're All Set!

Everything is configured and ready to go. Just run the commands above and you'll have a fully functional AI Resume Screener application! 🎉

**Questions?** Check the documentation files or the code comments for more details.

---

*Created: 2024 • Built with Python, React, BERT, and ❤️*
