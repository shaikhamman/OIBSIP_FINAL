# OIBSIP — Oasis Infobyte Summer Internship Program

## 🌐 Track: Web Development & Designing

This repository contains **all 8 tasks** of the Web Development & Designing track, across all three levels.
Each folder follows the required naming format `OIBSIP/[TrackName]-[Level/Task]-[ProjectName]/` and includes its source code, a `README.md`, and screenshots.

| Level | Task | Project | Tech | Folder |
|---|---|---|---|---|
| 1 | 1 | Landing Page (Brewly Coffee) | HTML5, CSS3 (no JS) | [`WebDev-L1-LandingPage`](WebDev-L1-LandingPage) |
| 1 | 2 | Personal Portfolio | HTML5, CSS3, JS | [`WebDev-L1-Portfolio`](WebDev-L1-Portfolio) |
| 1 | 3 | Temperature Converter | HTML5, CSS3, Vanilla JS | [`WebDev-L1-TemperatureConverter`](WebDev-L1-TemperatureConverter) |
| 2 | 1 | Calculator (no `eval`) | HTML5, CSS Grid, Vanilla JS | [`WebDev-L2-Calculator`](WebDev-L2-Calculator) |
| 2 | 2 | Tribute Page — Dr. Vikram Sarabhai | HTML5, CSS3 | [`WebDev-L2-TributePage`](WebDev-L2-TributePage) |
| 2 | 3 | To-Do Web App (TaskFlow) | HTML5, CSS3, Vanilla JS, localStorage | [`WebDev-L2-TodoApp`](WebDev-L2-TodoApp) |
| 2 | 4 | Login Authentication System | HTML5, CSS3, JS, salted SHA-256, localStorage | [`WebDev-L2-LoginAuth`](WebDev-L2-LoginAuth) |
| 3 | 1 | Pizza Delivery Full-Stack App | React, Node/Express, MongoDB, Razorpay, Socket.IO, node-cron | [`WebDev-L3-PizzaDelivery`](WebDev-L3-PizzaDelivery) |

> The completion rule is "all tasks of any one Level". This repo completes **every level**, which strengthens LOR eligibility.

## 🌍 Live demos
- **Homepage linking all projects (GitHub Pages):** `https://YOUR-USERNAME.github.io/OIBSIP/`
- **Pizza Delivery app (Render):** `https://pizza-palace.onrender.com` (replace with your URL)

👉 **Step-by-step upload & hosting instructions:** [`DEPLOYMENT_GUIDE.md`](DEPLOYMENT_GUIDE.md)

## ▶️ Running the projects
- **Levels 1 & 2:** open each folder's `index.html` in a browser. Nothing to install.
- **Level 3:** see [`WebDev-L3-PizzaDelivery/README.md`](WebDev-L3-PizzaDelivery/README.md). In short: `npm install && npm run dev` in `backend/` and in `frontend/`.

## ✏️ Before you submit
1. Personalise the **Portfolio**: replace `Your Name`, the avatar, email and links (see that folder's README).
2. Put the repo on GitHub as **`OIBSIP`** (all caps), with a public profile.
3. Record a demo video for each task. It must start with a **2-second title card** (your name + track + task title).
4. Post on LinkedIn, tag **Oasis Infobyte**, and use `#oasisinfobyte`.
5. Leave substantive comments on at least 2 fellow interns' demo videos.
6. Submit the repo link through the Task Submission Form.

```bash
git init
git add .
git commit -m "OIBSIP Web Development & Designing — all tasks"
git branch -M main
git remote add origin https://github.com/<your-username>/OIBSIP.git
git push -u origin main
```
(The `.gitignore` files already exclude `node_modules`, `dist` and `.env`.)
