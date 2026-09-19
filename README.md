# AI-Powered Job Application Assistance Platform

A full-stack SaaS platform designed to streamline and automate the job application lifecycle. The application leverages AI algorithms to parse job descriptions, compare candidate qualifications, and dynamically synthesize tailored resumes and cover letters.

---

## Architecture & System Design

- **Frontend Application:** Built with **React** and **TypeScript**, providing an interactive user interface for job description submission, real-time application tracking, and export previews.
- **Backend API:** Powered by **FastAPI** (Python), delivering high-performance asynchronous endpoints for AI prompt synthesis, user authentication, and data parsing pipelines.
- **Data Persistence:** Relational schema managed via **SQLAlchemy** ORM and backed by **SQLite** to persist user profiles, historical resumes, versioned cover letters, and submission metrics.

---

## Key Features

- **Automated Resume & Cover Letter Generation:** Dynamically synthesizes customized application documents optimized against specific job descriptions.
- **Unified Relational Data Store:** Manages user application history, profile attributes, and document artifacts with strict relational integrity.
- **State & Persistence Pipelines:** Handles real-time frontend status updates and visual historical tracking metrics across application stages.

---

## Tech Stack

- **Frontend:** React, TypeScript, Modern CSS
- **Backend:** Python, FastAPI, SQLAlchemy
- **Database:** SQLite
- **Tools & Workflows:** Git, GitHub, RESTful APIs

---

## Local Development & Setup

### 1. Backend Setup
```bash
# Navigate to backend directory
cd backend

# Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run migrations / start FastAPI dev server
uvicorn main:app --reload --port 8000
```

### 2. Frontend Setup 
```bash
# Navigate to frontend directory
cd frontend

# Install node dependencies
npm install

# Start local development server
npm run dev
```
