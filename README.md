<div align="center">
 
# 🏏 Cricket AI & Player Trajectory: Frontend
 
### Predict a player's next 5 years. Find their career twin.
 
React web app that shows **runs, strike rate and batting average** forecasts, and the historical player whose career most resembles yours.
 
<br />
 
[**🌐 Live Demo**](https://criciqmodel.vercel.app) &nbsp;•&nbsp; [**📖 API Docs**](https://cricketiq-api.greensmoke-b995db74.eastasia.azurecontainerapps.io/docs) &nbsp;•&nbsp; [**⚙️ Backend Repo**](https://github.com/Hafiz-Ismail-nadeem/cricketiq-backend) &nbsp;•&nbsp; [**🐛 Report a Bug**](https://github.com/Hafiz-Ismail-nadeem/cricketiq-frontend/issues)
 
<br />
 
![React](https://img.shields.io/badge/React-18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Azure](https://img.shields.io/badge/API_on-Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
 
</div>
 
---
 

 
## ✨ Features
 
- 🔮 **Multi-year trajectory prediction**: forecast a player's future **runs**, **strike rate** and **batting average** (1 to 5 years).
- 🧬 **Career twin finder**: shows the historical player with the most similar career.
- 🔎 **Instant player search**: type a name, get matching players.
- ⚖️ **Compare mode**: put two players side by side.
- 👤 **Accounts**: register, log in and manage your profile.
- 🎬 **Cinematic UI**: full-screen video hero, smooth scroll animations and interactive charts.
 
---
 
## 🛠️ Tech Stack
 
| Layer | Technology |
|---|---|
| Framework | React, Vite |
| UI | Framer Motion, Recharts, Lucide Icons |
| Hosting | Vercel |
| Backend | FastAPI on Azure Container Apps ([backend repo](https://github.com/Hafiz-Ismail-nadeem/cricketiq-backend)) |
 
---
 
## 🗂️ Project Structure
 
```
frontend/
├── src/
│   ├── config.js            # API_BASE_URL (reads VITE_API_URL)
│   ├── api/
│   │   └── client.js        # all calls to the backend
│   ├── pages/               # Home, Predict, Compare, Account
│   └── components/
├── public/                  # static assets (hero video etc.)
├── index.html
├── package.json
├── vite.config.js
└── vercel.json              # rewrites every route to index.html
```
 
---
 
## 🚀 Run it locally
 
### Prerequisites
 
- [Node.js 18+](https://nodejs.org/)
- [Git](https://git-scm.com/)
 
### Steps
 
```bash
git clone https://github.com/Hafiz-Ismail-nadeem/cricketiq-frontend.git
cd cricketiq-frontend
npm install
npm run dev
```
 
Open **http://localhost:5173**.
 
By default the app calls a local backend at `http://127.0.0.1:8000`. Either run the [backend](https://github.com/Hafiz-Ismail-nadeem/cricketiq-backend) locally, or point the app at the live API by creating a `.env` file in the project root:
 
```env
VITE_API_URL=https://cricketiq-api.greensmoke-b995db74.eastasia.azurecontainerapps.io
```
 
Restart `npm run dev` after changing `.env`.
 
### Environment variables
 
| Variable | Description |
|---|---|
| `VITE_API_URL` | Base URL of the backend. Use `https://` and **no trailing slash** |
 
The value is read in `src/config.js`:
 
```js
export const API_BASE_URL = import.meta.env.VITE_API_URL || "http://127.0.0.1:8000";
```
 
---
 
## ☁️ Deployment
 
| Part | Platform | Notes |
|---|---|---|
| Frontend | [Vercel](https://vercel.com) | Framework: Vite, output directory: `dist` |
| Backend | Azure Container Apps | Scales to zero, so the first request can take 30 to 60 seconds |
 
**Deploy on Vercel**
 
1. Push this repo to GitHub.
2. On Vercel choose **Add New → Project** and import the repo.
3. Open **Settings → Environment Variables** and add `VITE_API_URL` with the backend address.
4. Deploy.
 
> ⚠️ Vite bakes `VITE_API_URL` in at **build time**. After adding or changing it, go to **Deployments → ⋯ → Redeploy** (untick the build cache).
 
`vercel.json` stops refreshes on routes like `/predict` from returning a 404:
 
```json
{ "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }] }
```
 
After deploying, make sure the Vercel URL is allowed in the backend's CORS `allow_origins` list.
 
---
 
## 🧯 Troubleshooting
 
| Problem | Cause and fix |
|---|---|
| Blank page, `API_BASE_URL is not defined` | Missing import. Add `import { API_BASE_URL } from "../config";` with the right path |
| "Cannot reach the API at http://127.0.0.1:8000" | `VITE_API_URL` was not set when the site was built. Add it in Vercel and redeploy |
| 404 when refreshing a page | `vercel.json` is missing or not in the project root |
| First prediction is very slow | The backend is waking up from sleep. Wait up to a minute |
| CORS error in the browser console | Check `allow_origins` in the backend's `main.py` |
 
---
 
## 🗺️ Roadmap
 
- [ ] Bowling analytics
- [ ] Team-level projections
- [ ] Exportable player report (PDF)
- [ ] More formats (T20 / ODI / Test split)
 
---
 
## 👤 Author
 
**Ismail**, student at FAST-NUCES
 
[![GitHub](https://img.shields.io/badge/GitHub-Hafiz--Ismail--nadeem-181717?style=flat-square&logo=github)](https://github.com/Hafiz-Ismail-nadeem)
 
---
 
<div align="center">
 
⭐ If you found this useful, give the repo a star!
 
</div>
 
