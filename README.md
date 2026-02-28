# 🥗 SnapNutri — Snap Your Food. Know Everything.

> **AMD Slingshot 2025 Hackathon Project**  
> Full-stack AI nutrition tracker: React + Node.js + MongoDB + Gemini Vision AI

---

## 🚀 Live Features

- 📷 **Live Camera Scan** — Open camera, point at food, capture → Gemini AI analyzes instantly
- 🖼️ **Photo Upload** — Upload any food photo for AI nutrition analysis
- 🔬 **Real AI Analysis** — Google Gemini Vision returns calories, carbs, protein, fat, vitamins, minerals
- 🔐 **Auth System** — Full Login / Signup with JWT tokens stored in MongoDB
- 📊 **Dashboard** — Real-time calorie ring, macro bars, water tracker, meal log (from MongoDB)
- 👤 **Profile Page** — BMI calculator, achievements, body metrics, personalized calorie target
- 🥗 **7-Day Meal Plan** — Changes based on user's goal (Lose Weight / Gain Muscle / etc.)
- 🎨 **Stunning Landing Page** — Animated particle background, gradient text, feature cards

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, React Router v6, Framer Motion, Recharts |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas (free cluster) + Mongoose |
| AI | Google Gemini 1.5 Flash Vision API (FREE) |
| Auth | JWT tokens + bcryptjs password hashing |
| Styling | Custom CSS variables, Google Fonts (Syne + DM Sans) |

---

## ⚡ Quick Setup (10 minutes)

### Step 1 — Get Free API Keys

**MongoDB Atlas (Free)**
1. Go to [cloud.mongodb.com](https://cloud.mongodb.com)
2. Create free account → Create a free M0 cluster
3. Click "Connect" → "Drivers" → Copy connection string
4. Replace `<username>` and `<password>` in the string

**Gemini AI (Free, no billing)**
1. Go to [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
2. Click "Create API Key"
3. Copy the key (starts with `AIzaSy...`)

---

### Step 2 — Setup Server

```bash
cd SnapNutri/server

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Edit .env and fill in your values:
# MONGODB_URI=mongodb+srv://user:pass@cluster0.xxxxx.mongodb.net/snapnutri
# JWT_SECRET=any_long_random_string_here
# GEMINI_API_KEY=AIzaSyYOUR_KEY_HERE
# PORT=5000
# CLIENT_URL=http://localhost:3000

# Start server
npm run dev
```

Server will start at `http://localhost:5000`  
You should see: `✅ MongoDB connected` and `🚀 SnapNutri Server running on port 5000`

---

### Step 3 — Setup Client

```bash
cd SnapNutri/client

# Install dependencies
npm install

# Start React app
npm start
```

React app will open at `http://localhost:3000`

---

### Step 4 — Test It!

1. Open `http://localhost:3000`
2. Click "Get Started Free"
3. Sign up with your name, email, goal
4. Go to Scan → Type "Masala Dosa" → Click Analyze
5. See real Gemini AI nutrition data!
6. Click "+" to log meal → Check Dashboard

---

## 📁 Project Structure

```
SnapNutri/
├── server/
│   ├── index.js              # Express app entry
│   ├── .env.example          # Environment template
│   ├── models/
│   │   ├── User.js           # User schema (auth, profile, BMI)
│   │   └── Meal.js           # Meal log schema
│   ├── routes/
│   │   ├── auth.js           # POST /api/auth/signup, /login, GET /me
│   │   ├── food.js           # POST /api/food/analyze-text, /analyze-image
│   │   ├── meals.js          # POST /api/meals/log, GET /today, /history
│   │   └── user.js           # GET/PUT /api/user/profile
│   └── middleware/
│       └── auth.js           # JWT protect middleware
│
└── client/
    ├── public/index.html
    └── src/
        ├── App.jsx            # Router setup
        ├── styles.css         # Global styles
        ├── context/
        │   └── AuthContext.jsx  # Auth state + API calls
        └── pages/
            ├── Landing.jsx    # Get Started page (animated)
            ├── Auth.jsx       # Login / Signup
            ├── AppShell.jsx   # Header + nav wrapper
            ├── ScanView.jsx   # Camera + upload + AI results
            ├── Dashboard.jsx  # Calorie ring + meal log
            ├── DietPlan.jsx   # 7-day personalized plan
            └── Profile.jsx    # User profile + BMI + achievements
```

---

## 🌐 API Endpoints

```
POST /api/auth/signup     → Create account
POST /api/auth/login      → Login, returns JWT
GET  /api/auth/me         → Get current user

POST /api/food/analyze-text   → Analyze food by name (Gemini AI)
POST /api/food/analyze-image  → Analyze food from base64 image (Gemini Vision)

POST /api/meals/log       → Save logged meal to MongoDB
GET  /api/meals/today     → Get today's meals + totals
GET  /api/meals/history   → Last 50 meals

GET  /api/user/profile    → Get full profile
PUT  /api/user/profile    → Update profile
```

---

## 🏆 Hackathon Highlights

- ✅ **Real AI** — Gemini 1.5 Flash Vision (not dummy data)
- ✅ **Full Stack** — React + Node.js + MongoDB (all 3 required)
- ✅ **Camera Scan** — Live camera with scan overlay UI
- ✅ **Auth System** — JWT + bcrypt, no shortcuts
- ✅ **Persistent Data** — Meals saved to MongoDB, dashboard shows real data
- ✅ **Beautiful UI** — Animated landing, gradient text, particle background
- ✅ **Mobile Ready** — Responsive design throughout

---

## 🔧 Troubleshooting

**"GEMINI_API_KEY not set"** → Add key to `server/.env` file  
**"MongoDB connection error"** → Check MONGODB_URI in `.env`, whitelist your IP in Atlas  
**Camera not working** → Browser needs HTTPS or localhost, allow camera permission  
**CORS error** → Make sure `CLIENT_URL=http://localhost:3000` in server `.env`  

---

Built with ❤️ for AMD Slingshot 2025
