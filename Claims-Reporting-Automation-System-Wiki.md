
# 📚 Claims Reporting Automation System Wiki

Welcome to the **Claims Reporting Automation System** wiki!  
This space documents the project’s architecture, features, roadmap, and guides for contributors.

---

## 🏠 Home
### Overview
The Claims Reporting Automation System is a **cloud‑native simulation** of a real enterprise workflow:

- **Mainframe output → Report generation (Excel/PDF) → Cloud upload → ML-powered predictions → Dashboard download**
- Built with **FastAPI, React, GCP Cloud Run, Cloud Storage, PostgreSQL, and Python automation**
- Uses **mock data** for safe and compliant demonstration

### Key Features
- End‑to‑end automated reporting pipeline  
- ML-powered claims prediction (Random Forest)  
- Cloud-native architecture with modern UI  
- Enterprise-grade modules with error handling and validation  

---

## 🚀 Getting Started
### Prerequisites
- Python 3.11+  
- Node.js 16+  
- (Optional) PostgreSQL for production setup  

### Local Setup
1. Clone repo & create virtual environment  
2. Install backend dependencies (`pip install -r requirements.txt`)  
3. Configure `.env` file (DB + GCP bucket)  
4. Start backend (`uvicorn app.main:app --reload`)  
5. Start frontend (`npm start` in `/frontend`)  
6. Open `http://localhost:3000` and upload sample claims data  

---

## 🧱 Architecture
### High-Level Workflow
```
Upload File → Parse & Clean → Aggregate Data 
→ Excel/PDF Generation → Upload to GCP → Metadata Saved 
→ Dashboard Download
```

### ML Prediction Flow
```
Upload CSV → Feature Engineering → Train Model 
→ Predict Pending Claims → Display Results in Dashboard
```

### Tech Stack
- **Frontend:** React, Tailwind CSS, Axios  
- **Backend:** FastAPI, pandas, scikit-learn, SQLAlchemy, Pydantic  
- **Cloud:** GCP Cloud Run, Cloud Storage, Cloud SQL, Cloud Scheduler  

---

## 🔌 API Reference
- `POST /reports/upload` → Upload CSV/TXT, generate reports, upload to GCS  
- `POST /reports/predict` → Upload CSV, get ML predictions  
- `GET /reports` → List processed reports  
- `GET /health` → Health check  
- `GET /docs` → Swagger UI  
- `GET /redoc` → ReDoc  

---

## 📊 Screenshots
- **Claims Prediction Dashboard** → Interactive ML predictions with probability scores  
- **API Docs (Swagger UI)** → Auto-generated FastAPI documentation  

---

## 📌 Roadmap
### Current Features
- ✅ CSV/TXT upload & validation  
- ✅ Excel/PDF report generation  
- ✅ GCS integration  
- ✅ ML-powered predictions  
- ✅ Interactive React dashboard  
- ✅ RESTful API with docs  
- ✅ SQLite/PostgreSQL support  

### Future Enhancements
- [ ] Model persistence (save/load trained models)  
- [ ] Prediction history in DB  
- [ ] Batch processing for large files  
- [ ] Export predictions as CSV  
- [ ] Role-based access control  
- [ ] Email notifications  
- [ ] Multi-file parallel processing  

---

## 🧪 Testing & Troubleshooting
### Testing ML Prediction
1. Start backend & frontend servers  
2. Upload `sample_data/claims_export_2025.txt`  
3. Click "Predict Claims"  
4. View results in dashboard  

### Common Issues
- **Import errors:** reinstall `scikit-learn==1.3.2 numpy==1.26.4`  
- **CORS errors:** check `app/main.py` middleware  
- **File not found:** verify sample data path  
- **Frontend connection errors:** confirm backend runs on port 8000  

---

## 🤝 Contributing
- Fork the repo & create feature branches  
- Submit PRs with clear descriptions  
- Follow coding standards & add documentation  

---

## 📄 License
MIT License — free to use and modify.

---
