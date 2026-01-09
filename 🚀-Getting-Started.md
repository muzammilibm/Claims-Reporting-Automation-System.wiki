Prerequisites
- Python 3.11+
- Node.js 16+
- (Optional) PostgreSQL for production setup
Local Setup
- Clone repo & create virtual environment
- Install backend dependencies (pip install -r requirements.txt)
- Configure .env file (DB + GCP bucket)
- Start backend (uvicorn app.main:app --reload)
- Start frontend (npm start in /frontend)
- Open http://localhost:3000 and upload sample claims data
