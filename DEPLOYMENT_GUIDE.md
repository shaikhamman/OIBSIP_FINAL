# 🚀 How to put OIBSIP on GitHub so anyone can run it

There are 3 parts. Each takes about 10 minutes.

| Part | What | Where it runs | Cost |
|---|---|---|---|
| **1** | Upload the code to GitHub | github.com/YOUR-USERNAME/OIBSIP | Free |
| **2** | Publish the 7 Level 1/2 websites | **GitHub Pages**: `https://YOUR-USERNAME.github.io/OIBSIP/` | Free |
| **3** | Host the Level 3 Pizza app (needs a server and database) | **Render** + **MongoDB Atlas** | Free |

> **Why two hosts?** GitHub Pages can only serve static files (HTML/CSS/JS). The Pizza app needs a running Node.js server and a MongoDB database, which Render and Atlas provide for free. Render deploys directly from your GitHub repo.

---

## ✏️ Step 0 — Personalise before uploading
1. `index.html` (root homepage): replace **`by Your Name`**.
2. `WebDev-L1-Portfolio/index.html`: replace **`Your Name`** everywhere, your email, LinkedIn and GitHub links. Put your photo in `assets/` and update the `<img src>`.

---

## PART 1 — Upload to GitHub

### 1.1 Create the repository
1. Sign in at **https://github.com**. Make sure your **profile is public**.
2. Click **+** (top right) → **New repository**.
3. **Repository name:** `OIBSIP` (exactly this, all caps, as required by Oasis Infobyte).
4. Choose **Public**. Do **not** tick "Add a README" (you already have one).
5. Click **Create repository**.

### 1.2 Upload the files. Pick ONE option.

#### Option A — Git command line (recommended)
Install Git from https://git-scm.com, then open a terminal **inside the unzipped `OIBSIP` folder**:
```bash
git init
git add .
git commit -m "OIBSIP: Web Development & Designing — all tasks"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/OIBSIP.git
git push -u origin main
```
When asked to log in, use your GitHub username and a **Personal Access Token** as the password. Create one at GitHub → Settings → Developer settings → Personal access tokens → *Tokens (classic)* → tick `repo`.

#### Option B — GitHub Desktop (no commands)
1. Install **https://desktop.github.com** and sign in.
2. **File → Add local repository** → choose the `OIBSIP` folder → click "create a repository" if asked.
3. Click **Publish repository**, untick "Keep this code private", and publish.

#### Option C — Upload in the browser
1. On your empty repo page, click **"uploading an existing file"**.
2. Open the unzipped `OIBSIP` folder, select **everything inside it** (not the folder itself), and drag it into the browser.
3. GitHub allows **100 files per upload**. If it complains, upload in two batches: first the root files and the `WebDev-L1-*` and `WebDev-L2-*` folders, then `WebDev-L3-PizzaDelivery` and `render.yaml`.
4. Click **Commit changes**.

> ⚠️ Never upload `node_modules/` or `.env` files. The included `.gitignore` already excludes them, and the zip doesn't contain them.

✅ Check: your repo should show `README.md`, `index.html`, `render.yaml`, `.nojekyll` and 8 `WebDev-…` folders at the top level.

---

## PART 2 — Publish Levels 1 & 2 with GitHub Pages
1. In your repo, go to **Settings → Pages**.
2. **Source:** *Deploy from a branch*. **Branch:** `main`, folder **`/ (root)`**. Click **Save**.
3. Wait 1–2 minutes, then refresh. GitHub shows: *"Your site is live at `https://YOUR-USERNAME.github.io/OIBSIP/`"*.

Your project links:
```
https://YOUR-USERNAME.github.io/OIBSIP/                                 ← homepage linking all projects
https://YOUR-USERNAME.github.io/OIBSIP/WebDev-L1-LandingPage/
https://YOUR-USERNAME.github.io/OIBSIP/WebDev-L1-Portfolio/
https://YOUR-USERNAME.github.io/OIBSIP/WebDev-L1-TemperatureConverter/
https://YOUR-USERNAME.github.io/OIBSIP/WebDev-L2-Calculator/
https://YOUR-USERNAME.github.io/OIBSIP/WebDev-L2-TributePage/
https://YOUR-USERNAME.github.io/OIBSIP/WebDev-L2-TodoApp/
https://YOUR-USERNAME.github.io/OIBSIP/WebDev-L2-LoginAuth/
```
Tip: on the repo's main page, click the ⚙️ next to **About** and tick *"Use your GitHub Pages website"* so the link shows on your repo.

---

## PART 3 — Host the Level 3 Pizza app (Render + MongoDB Atlas)

### 3.1 Create a free database (MongoDB Atlas)
1. Sign up at **https://www.mongodb.com/cloud/atlas/register**.
2. **Create a cluster** → choose the **Free (M0)** tier → pick a nearby region (e.g. Mumbai) → **Create**.
3. **Database user:** set a username and password and **save them**. Avoid `@ : / ?` in the password.
4. **Network Access** → *Add IP Address* → **Allow access from anywhere** (`0.0.0.0/0`). Render needs this.
5. Click **Connect → Drivers** and copy the connection string. It looks like:
   ```
   mongodb+srv://myuser:<db_password>@cluster0.abcde.mongodb.net/?retryWrites=true&w=majority
   ```
   Replace `<db_password>` with your password and add a database name before `?`:
   ```
   mongodb+srv://myuser:MyPass123@cluster0.abcde.mongodb.net/pizza_delivery?retryWrites=true&w=majority
   ```

### 3.2 Deploy on Render
1. Sign up at **https://render.com** using **"Sign in with GitHub"**.
2. Click **New + → Blueprint** → connect/select your **OIBSIP** repo.
3. Render reads the included `render.yaml` and creates a web service called **pizza-palace**.
4. When it asks for environment values:
   - **MONGO_URI** → paste your Atlas string from step 3.1
   - **RAZORPAY_KEY_ID / RAZORPAY_KEY_SECRET** → optional (see 3.4). Leave them blank to use the built-in simulated test checkout.
5. Click **Apply**. The first build takes about 3–5 minutes.
6. When it says **Live**, open the URL, e.g. `https://pizza-palace.onrender.com` (yours may have a suffix).

**Manual alternative (if you don't want to use the Blueprint):** New + → **Web Service** → pick the repo →
Root Directory `WebDev-L3-PizzaDelivery` · Build Command `npm run build` · Start Command `npm start` · Instance **Free** → add the environment variables listed in `render.yaml` (`NODE_ENV=production`, `MONGO_URI`, `JWT_SECRET`, `SHOW_DEV_LINKS=true`, `MONGOMS_DISABLE_POSTINSTALL=1`).

### 3.3 Try it
- Customer: **Sign up**. Because `SHOW_DEV_LINKS=true`, a *"click here to verify"* link appears on screen, so anyone can test without a real inbox. All sent emails are also listed at `/dev/mailbox`.
- Admin: go to **`/admin/login`** → `admin@pizzapalace.com` / `Admin@123`.
  🔒 **Change `ADMIN_PASSWORD`** in Render → Environment before sharing the link publicly. (The admin account is only created the first time the server starts with an empty database. To change the password later, update the user in Atlas or wipe the database.)

### 3.4 (Optional) Real Razorpay test checkout
1. Sign up at **https://dashboard.razorpay.com** and stay in **Test Mode**.
2. **Settings → API Keys → Generate Test Key**.
3. In Render → your service → **Environment**, set `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET` → **Save**. Render redeploys automatically.
4. At checkout, choose Netbanking → any bank → click **Success**.

### 3.5 (Optional) Send real emails
Add to Render → Environment, e.g. for Gmail (needs 2-Step Verification and an **App Password**):
```
SMTP_HOST=smtp.gmail.com   SMTP_PORT=465   SMTP_SECURE=true
SMTP_USER=you@gmail.com    SMTP_PASS=<16-char app password>
EMAIL_FROM=Pizza Palace <you@gmail.com>
ALERT_EMAIL=you@gmail.com
SHOW_DEV_LINKS=false
```
If your host blocks SMTP ports, use an email provider with an HTTP-friendly relay (Brevo, Mailtrap, etc.) and its SMTP settings. Until then, keep `SHOW_DEV_LINKS=true` so the demo keeps working.

### 3.6 Link it from your homepage
Edit the root `index.html`: replace `https://pizza-palace.onrender.com` with your actual Render URL, then commit and push.

### ℹ️ Free-tier notes
- Render's free service **sleeps after 15 minutes without visitors**. The next visit takes about 50 seconds to wake it up, and the low-stock cron job doesn't run while it's asleep (stock is still checked after every order, and with the "Run stock check" button).
- Atlas M0 gives 512 MB of storage, which is plenty for this project.

---

## 💻 Running it on someone's own computer
Anyone can also clone the repo and run everything locally:
```bash
git clone https://github.com/YOUR-USERNAME/OIBSIP.git
cd OIBSIP
# Levels 1–2: just open any folder's index.html in a browser

# Level 3 (needs Node.js 18+; MongoDB optional, an in-memory DB is used by default)
cd WebDev-L3-PizzaDelivery/backend  && npm install && npm run dev
cd ../frontend                      && npm install && npm run dev   # in a second terminal
# open http://localhost:5173
```

---

## 🧯 Troubleshooting
| Problem | Fix |
|---|---|
| Pages shows 404 | Wait 2 minutes. Check Settings → Pages is set to `main` and `/ (root)`, and that `index.html` is at the top level of the repo (not inside an extra `OIBSIP/` folder) |
| Files ended up in `OIBSIP/OIBSIP/...` | You uploaded the folder itself instead of its contents. Delete and re-upload the contents, or move them with Git |
| Render build fails: `vite: not found` | Make sure the build command is `npm run build` and the root directory is `WebDev-L3-PizzaDelivery` |
| Render logs show `MongoServerError: bad auth` | Wrong user or password in `MONGO_URI`. Special characters in the password must be URL-encoded |
| Render logs show `MongooseServerSelectionError` | In Atlas → Network Access, allow `0.0.0.0/0` |
| Site takes about 50 seconds to open | Normal on Render's free tier (it was asleep) |
| Login works, but the order status doesn't update live | Hard-refresh the page. It also falls back to polling every 15 seconds |
