# Health-monitoring-tool
A prototype to show public health signals 
Screenshots (Attached in repo /screenshots/ folder):

Dashboard Overview:


View link
- Shows global COVID stats, country list, filters applied.
Filtered View:


View link
- Filtered by "Brazil", cases > 1M.
Error Handling:


View link
- Simulated failed request.

health-monitoring-tool/
├── frontend/          # React app
│   ├── public/
│   ├── src/
│   │   ├── App.js
│   │   ├── components/Dashboard.js
│   │   └── ...
│   ├── Dockerfile
│   └── package.json
├── backend/           # Node.js Express API proxy
│   ├── server.js
│   ├── Dockerfile
│   └── package.json
├── docker-compose.yml
├── .github/workflows/deploy.yml
├── README.md
└── screenshots/

Frameworks/Languages Used
Frontend: React.js (with Axios for API calls, Bootstrap for UI).
Backend: Node.js + Express.js (simple proxy to avoid CORS).
Containerization: Docker + Docker Compose.
API: https://disease.sh/v3/covid-19/all (global) and /countries/{country} (filtered).
Setup & Execution Instructions
Local Development

git clone https://github.com/yourusername/health-monitoring-tool.git
cd health-monitoring-tool

Frontend:

cd frontend
npm install
npm start

Runs on http://localhost:3000

Backend (in new terminal):

cd backend
npm install
npm start

Runs on http://localhost:5000

Docker 
docker-compose up --build

Frontend: http://localhost:3000
Backend: http://localhost:5000

Stop: docker-compose down

Pipeline Explanation:

Build: Checkout + Lint (ESLint).
Test: Run Jest unit tests (e.g., API fetch mock).
Docker Build/Push: To Docker Hub.
Deploy: Manual docker-compose up or auto to Heroku/EC2 (extendable).
What I Would Add/Improve (More Time)
More APIs: Integrate PAHO/WHO for multi-disease.
Charts: Recharts for epi-curves/maps (Leaflet).
Auth/DB: JWT + MongoDB for user data.
Advanced Filters: Date range, severity slider.
Mobile-Responsive: Full Bootstrap.
CI/CD: Auto-deploy to Vercel/AWS.
Tests: 80% coverage, E2E Cypress.
Performance: Caching (Redis), pagination.
