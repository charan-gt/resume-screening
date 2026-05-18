# Development guidelines for AI Resume Screener

## Code Structure

### Backend Architecture

```
backend/
├── app/
│   ├── main.py           # FastAPI app and routes
│   ├── database.py       # SQLite operations and schema
│   ├── schemas.py        # Pydantic models/validation
│   ├── nlp_processor.py  # Core NLP and scoring logic
│   └── __init__.py
└── requirements.txt      # Dependencies
```

### Key Backend Functions

1. **NLP Processing** (`nlp_processor.py`)
   - `extract_skills()` - Extract technical skills using regex matching
   - `extract_entities()` - Use spaCy for NER (organizations, locations, etc.)
   - `extract_sections()` - Parse resume into sections
   - `parse_resume()` - Full resume parsing pipeline
   - `parse_job_description()` - Extract job requirements
   - `calculate_semantic_similarity()` - BERT for semantic matching
   - `score_resume()` - Multi-factor scoring algorithm

2. **Database** (`database.py`)
   - SQLite with 3 tables: jobs, resumes, rankings
   - Connection pooling with context managers
   - CRUD operations for all entities

3. **API Routes** (`main.py`)
   - POST/GET /api/jobs
   - POST/GET /api/resumes
   - POST /api/screen (main screening endpoint)
   - GET /api/rankings/{job_id}

### Frontend Architecture

```
frontend/
├── src/
│   ├── components/
│   │   ├── JobForm.jsx
│   │   ├── ResumeUpload.jsx
│   │   ├── ScreeningButton.jsx
│   │   ├── Results.jsx
│   │   └── *.css
│   ├── pages/
│   ├── App.jsx
│   └── index.jsx
└── package.json
```

### Key Frontend Components

1. **JobForm** - Create and select job postings
2. **ResumeUpload** - Upload and manage resumes
3. **ScreeningButton** - Trigger screening process
4. **Results** - Display ranked results with details

## Development Workflow

### Backend Development

1. Update models in `schemas.py`
2. Implement logic in `nlp_processor.py` or `database.py`
3. Add routes to `app/main.py`
4. Test at `http://localhost:8000/docs`

### Frontend Development

1. Create new component in `src/components/`
2. Add component-specific CSS file
3. Import and use in `App.jsx` or other components
4. Test in dev server at `http://localhost:5173`

## Testing Guide

### Manual Testing

1. **Create Job**
   - Use sample job description from SAMPLE_JOB_DESCRIPTION.txt
   - Verify skills extraction on UI

2. **Upload Resume**
   - Use SAMPLE_RESUME.txt
   - Check skill extraction on UI

3. **Screen**
   - Click screening button
   - Verify results display correctly
   - Check score breakdown

### API Testing

```bash
# Test health endpoint
curl http://localhost:8000/api/health

# Create job
curl -X POST http://localhost:8000/api/jobs \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Python Developer",
    "description": "We need a Python developer..."
  }'

# List jobs
curl http://localhost:8000/api/jobs
```

## Customization Guide

### Adding New Skills

Edit `COMMON_SKILLS` dict in `backend/app/nlp_processor.py`:

```python
COMMON_SKILLS = {
    'programming_languages': ['python', 'javascript', 'rust', ...],
    'your_category': ['skill1', 'skill2', ...]
}
```

### Changing Scoring Weights

Modify `score_resume()` in `nlp_processor.py`:

```python
skill_score = skill_match_percentage / 100 * 0.40  # Change 0.40
experience_score = experience_similarity * 0.30    # Change 0.30
# etc.
```

### Styling

- Global styles: `frontend/src/index.css`
- Component styles: `frontend/src/components/*.css`
- App layout: `frontend/src/App.css`

## Performance Optimization

1. **Model Caching** - BERT embeddings reused per session
2. **Database Indexing** - Could add indexes to job/resume IDs
3. **Frontend Memoization** - Use React.memo for heavy components
4. **Lazy Loading** - Load models on first use

## Deployment Considerations

### Backend
- Use production ASGI server (Gunicorn + Uvicorn)
- Add environment variables for database path
- Set up proper error logging
- Consider API rate limiting

### Frontend
- Build for production: `npm run build`
- Deploy dist/ folder to static hosting
- Use environment variables for API endpoints
- Enable gzip compression

## Known Limitations

1. PDF/DOCX parsing limited to text extraction
2. Single database cannot handle enterprise scale
3. NLP models loaded on first request
4. No user authentication currently
5. Synchronous screening (could be async)

## Future Improvements

- [ ] User authentication
- [ ] Advanced PDF/DOCX parsing
- [ ] PostgreSQL for scalability
- [ ] Async job screening queue
- [ ] WebSocket for real-time updates
- [ ] Resume ranking history
- [ ] Batch import/export
- [ ] Custom skill libraries
- [ ] Multi-language support
- [ ] Integration tests with pytest
- [ ] Docker compose setup
- [ ] CI/CD pipeline
