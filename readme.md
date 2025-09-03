🎥 Screen Recorder (React + Express + Cloudinary + SQLite)

A full-stack screen recorder app built with React (Vite + Tailwind) on the frontend and Node.js (Express + Multer + SQLite + Cloudinary) on the backend.
It records the current browser tab + microphone (max 3 minutes), lets you preview/download, uploads to a backend, and streams recordings directly from Cloudinary.

📂 GitHub Repositories

Frontend (React + Vite + Tailwind)
👉 screen-recorder-frontend

Backend (Express + Multer + SQLite + Cloudinary)
👉 screen-recorded-backend

🚀 Features
Frontend

Record tab + mic audio

Timer with auto-stop at 3 minutes

Preview recordings

Download .webm

Upload to backend

List/playback uploaded recordings

Clean Tailwind UI

Backend

Upload recordings (POST /api/recordings)

Store metadata in SQLite

List all recordings (GET /api/recordings)

Redirect to Cloudinary URL (GET /api/recordings/:id)

Delete recordings (optional)

🗂 Project Structure
screen-recorder/
├─ screen-recorder-frontend/    # React + Vite + Tailwind app
└─ screen-recorded-backend/     # Express + Multer + SQLite + Cloudinary API

⚙️ Prerequisites

Node.js 18+

npm

Cloudinary account (Cloud name, API key, API secret)

(Optional for prod) PostgreSQL (SQLite is used locally/dev)

🔑 Environment Variables
Backend (screen-recorded-backend/.env)
CLOUDINARY_CLOUD_NAME=deggrjkxy
CLOUDINARY_API_KEY=228398925544785
CLOUDINARY_API_SECRET=your_api_secret_here
FRONTEND_ORIGIN=http://localhost:5173
PORT=5000

Frontend (screen-recorder-frontend/.env)
VITE_API_URL=http://localhost:5000

🛠️ Setup & Run
Backend
cd screen-recorded-backend
npm install
cp .env.example .env   # set your Cloudinary keys
npm run dev
# → http://localhost:5000

Frontend
cd screen-recorder-frontend
npm install
cp .env.example .env   # set VITE_API_URL if backend is remote
npm run dev
# → http://localhost:5173

📌 Usage

Start the backend service.

Start the frontend app.

Open frontend → start recording → stop → preview.

Upload to backend → stored in Cloudinary + SQLite.

View recordings list → play, open, or delete.

🔍 API Endpoints
Method	Endpoint	Description
POST	/api/recordings	Upload new recording
GET	/api/recordings	List all recordings
GET	/api/recordings/:id	Redirect to Cloudinary URL
DELETE	/api/recordings/:id	Delete recording
🌐 Deployment (Render)

Backend → Render Web Service

Build command: npm install

Start command: npm start

Root directory: screen-recorded-backend

Add .env vars for Cloudinary + PORT

Frontend → Render Static Site

Root directory: screen-recorder-frontend

Build command: npm run build

Publish directory: dist

Add env: VITE_API_URL=https://screen-recorder-frontend-q6sh.onrender.com/