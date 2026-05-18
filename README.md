# AI-Powered Resume Screener 🤖

An intelligent resume screening system that automates recruitment by parsing and ranking resumes based on job descriptions using advanced NLP techniques and semantic similarity.

## Features

✨ **Intelligent Parsing**
- Automatically extracts skills, experience, and education from resumes
- Analyzes job descriptions for key requirements
- Uses spaCy for NLP and Named Entity Recognition

🧠 **Semantic Similarity Matching**
- BERT-based semantic similarity for intelligent matching
- Compares resumes and job descriptions at a deeper level
- Skill matching with weighted scoring

📊 **Comprehensive Scoring**
- Multi-factor scoring system (skill match, experience, education, text similarity)
- Match percentages and detailed breakdown
- Visual ranking and results display

🎨 **Modern Web Interface**
- React.js frontend with responsive design
- Real-time results display
- Intuitive file upload and job management

💾 **Data Persistence**
- SQLite database for resumes and job postings
- Historical rankings and screening results
- Easy data export

## Tech Stack

### Backend
- **Python** - Core language
- **FastAPI** - REST API framework
- **spaCy** - NLP processing
- **BERT/Sentence-Transformers** - Semantic similarity
- **SQLite** - Database
- **Uvicorn** - ASGI server

### Frontend
- **React.js** - UI library
- **Vite** - Build tool
- **CSS3** - Styling
- **Axios** - HTTP client

## Project Structure

```
AI-Powered_resume_Screener/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py              # FastAPI application
│   │   ├── database.py          # Database operations
│   │   ├── schemas.py           # Pydantic schemas
│   │   └── nlp_processor.py     # NLP and scoring logic
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── JobForm.jsx
│   │   │   ├── ResumeUpload.jsx
│   │   │   ├── ScreeningButton.jsx
│   │   │   ├── Results.jsx
│   │   │   └── *.css
│   │   ├── pages/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.jsx
│   │   └── index.css
│   ├── package.json
│   ├── vite.config.js
│   ├── index.html
│   └── .env.example
└── README.md
```

## Installation & Setup

### Prerequisites
- Python 3.8+
- Node.js 14+
- npm or yarn

### Backend Setup

1. **Navigate to backend directory:**
   ```bash
   cd backend
   ```

2. **Create and activate virtual environment:**
   ```bash
   # Windows
   python -m venv venv
   venv\Scripts\activate
   
   # macOS/Linux
   python -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Download spaCy model:**
   ```bash
   python -m spacy download en_core_web_sm
   ```

5. **Start the backend server:**
   ```bash
   python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
   ```

   The API will be available at `http://localhost:8000`
   - API Docs: `http://localhost:8000/docs`
   - ReDoc: `http://localhost:8000/redoc`

### Frontend Setup

1. **Navigate to frontend directory (new terminal):**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start development server:**
   ```bash
   npm run dev
   ```

   The app will be available at `http://localhost:5173`

## Usage

### 1. Create a Job Posting

1. On the left panel, enter the job title and description
2. Add any additional requirements
3. Click "Create Job" - the system will automatically extract skills and requirements

### 2. Upload Resumes

1. Select a job posting
2. Click the upload area to select resume files (TXT, PDF, DOCX)
3. Multiple resumes can be uploaded at once
4. Each resume is automatically parsed for skills and experience

### 3. Screen Resumes

1. Click "🚀 Start Screening" button
2. The system will:
   - Compare each resume against the job description
   - Calculate semantic similarity scores
   - Match technical skills
   - Rank candidates

### 4. View Results

- See ranked results with detailed breakdowns
- Click on each result to view:
  - Overall matching score
  - Skill match percentage
  - Matched skills list
  - Score breakdown (skill, experience, education, text similarity)
- Sort by overall score, skill match, or date

## API Endpoints

### Jobs

- `POST /api/jobs` - Create new job posting
- `GET /api/jobs` - List all jobs
- `GET /api/jobs/{job_id}` - Get specific job

### Resumes

- `POST /api/resumes` - Upload resume
- `GET /api/resumes` - List all resumes
- `GET /api/resumes/{resume_id}` - Get specific resume

### Screening

- `POST /api/screen` - Screen resumes against job
- `GET /api/rankings/{job_id}` - Get rankings for a job

### Health

- `GET /api/health` - Health check

## Scoring Algorithm

The system uses a weighted multi-factor scoring approach:

```
Final Score = (Skill Match × 0.40) + (Experience Similarity × 0.30) + 
              (Education Similarity × 0.10) + (Text Similarity × 0.20)
```

### Components:

1. **Skill Match (40%)** - Direct comparison of required vs. candidate skills
2. **Experience Similarity (30%)** - BERT-based semantic similarity of experience sections
3. **Education Similarity (10%)** - Relevance of education background
4. **Text Similarity (20%)** - Overall document similarity

## File Support

Currently supports:
- Plain text (.txt)
- PDF (.pdf)
- Microsoft Word (.docx)

## Database

The application uses SQLite with the following tables:

- **jobs** - Job postings and extracted skills
- **resumes** - Parsed resumes with extracted information
- **rankings** - Screening results and scores

## Environment Variables

### Backend (.env)
```
DATABASE_URL=resume_screener.db
FASTAPI_ENV=development
PORT=8000
```

### Frontend (.env)
```
VITE_API_URL=http://localhost:8000
VITE_APP_NAME=AI Resume Screener
```

## Performance Tips

1. **NLP Models**: First run downloads BERT and spaCy models (~500MB)
2. **Batch Processing**: Screen multiple resumes at once for efficiency
3. **Database**: SQLite works fine for small-medium datasets
4. **Caching**: Consider caching embeddings for faster re-screening

## Troubleshooting

### Model Download Issues
```bash
# If spaCy model doesn't download automatically
python -m spacy download en_core_web_sm

# If BERT model issues, reinstall sentence-transformers
pip install --upgrade sentence-transformers
```

### CORS Issues
Frontend-backend communication is configured via Vite proxy. If issues persist, check:
- Backend running on `http://localhost:8000`
- Frontend running on `http://localhost:5173`

### Database Issues
```bash
# Reset database
rm resume_screener.db
# Restart backend to recreate
```

## Development

### Adding New Skills Detection
Edit the `COMMON_SKILLS` dictionary in `backend/app/nlp_processor.py`

### Customizing Scoring Weights
Modify weights in the `score_resume()` function

### Extending Frontend
Add new components in `frontend/src/components/`

## Future Enhancements

- PDF/DOCX parsing improvements
- Cover letter analysis
- Multi-language support
- Advanced filtering and export options
- Integration with job boards (LinkedIn, Indeed)
- Machine learning model fine-tuning
- Batch processing API
- User authentication and role management

## License

MIT License - Feel free to use and modify

## Support

For issues or questions, please create an issue in the repository.

---

**Made with ❤️ using Python, React, and NLP** 🚀
