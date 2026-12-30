# 🍱 Swad Tiffins — Full Stack App
## MongoDB Atlas + Express Backend + React Native (Expo) Frontend

---

## 🏗️ Architecture

```
📱 Android App (React Native / Expo)
        ↕  HTTP API calls
🚀 Backend (Express.js on Render.com) — FREE hosting
        ↕  Mongoose ODM
🍃 MongoDB Atlas — FREE cloud database
```

---

## STEP 1 — Set up MongoDB Atlas (Free Database)

1. Go to **https://cloud.mongodb.com** and create a free account
2. Click **"Build a Database"** → Choose **FREE (M0 Sandbox)**
3. Select region: **Mumbai (ap-south-1)** → Click **Create**
4. Create a database user:
   - Username: `swadtiffins`
   - Password: make a strong password (write it down!)
   - Click **Create User**
5. Under **"Where would you like to connect from?"** → choose **"Allow access from anywhere"** → Add `0.0.0.0/0` → Click **Add Entry** → **Finish**
6. Click **Connect** → **Connect your application** → copy the connection string

It looks like:
```
mongodb+srv://swadtiffins:<password>@cluster0.abc123.mongodb.net/?retryWrites=true&w=majority
```

Replace `<password>` with your actual password and add `/swadtiffins` before the `?`:
```
mongodb+srv://swadtiffins:yourpassword@cluster0.abc123.mongodb.net/swadtiffins?retryWrites=true&w=majority
```

---

## STEP 2 — Deploy Backend to Render.com (Free Hosting)

1. Go to **https://github.com** → Create a free account
2. Click **+** → **New Repository** → name it `swad-tiffins-backend` → **Create**
3. Upload all files from the **`backend/`** folder of this ZIP to that repository
4. Go to **https://render.com** → Create free account → **New +** → **Web Service**
5. Connect your GitHub → select `swad-tiffins-backend`
6. Fill in:
   - **Name:** `swad-tiffins-api`
   - **Runtime:** Node
   - **Build Command:** `npm install`
   - **Start Command:** `node server.js`
7. Click **Add Environment Variable**:
   - Key: `MONGO_URI`
   - Value: your MongoDB connection string from Step 1
   - Key: `PORT`  Value: `5000`
8. Click **Create Web Service** → wait 2-3 minutes for deploy

Your API URL will be: `https://swad-tiffins-api.onrender.com`

Test it: open `https://swad-tiffins-api.onrender.com` in browser — you should see the API response JSON.

---

## STEP 3 — Add Your API URL to the App

Open `frontend/src/utils/api.js` and change line 11:

```js
// BEFORE:
export const API_BASE = 'https://swad-tiffins-api.onrender.com/api';

// AFTER (put YOUR Render URL):
export const API_BASE = 'https://YOUR-APP-NAME.onrender.com/api';
```

---

## STEP 4 — Seed Your Data into MongoDB

After backend is live, open this URL in your browser to load all 15 default customers:

```
https://your-app-name.onrender.com/api/customers/seed/defaults
```

You'll see: `{"success":true,"message":"Seeded 15 customers"}`

---

## STEP 5 — Run App on Android Phone

### Install required tools on your computer:

**A) Install Node.js:**
→ Go to https://nodejs.org → Download LTS version → Install

**B) Install Expo CLI:**
Open Terminal / Command Prompt:
```
npm install -g expo-cli
```

**C) Install Expo Go on your Android phone:**
→ Open Play Store → search "Expo Go" → Install (it's free)

### Run the app:

1. Open Terminal inside the `frontend/` folder
2. Run:
```
npm install
```
3. Then:
```
npx expo start
```
4. A QR code will appear in the terminal
5. Open **Expo Go** on your phone → tap **"Scan QR Code"** → scan it
6. The app will load on your phone! ✅

---

## STEP 6 — Build a Real APK (to install without Expo Go)

To get a proper `.apk` file you can share with anyone:

1. Create free account at **https://expo.dev**
2. In terminal, inside `frontend/` folder:
```
npm install -g eas-cli
eas login
eas build:configure
eas build -p android --profile preview
```
3. Wait 10-15 minutes → EAS will give you a download link for the `.apk`
4. Download it → transfer to your Android phone → install it

---

## 📁 File Structure

```
SwadTiffinsFullStack/
├── backend/                         ← Express + MongoDB backend
│   ├── server.js                    ← Main server entry point
│   ├── .env                         ← Put your MONGO_URI here
│   ├── models/
│   │   ├── Customer.js              ← MongoDB Customer schema
│   │   └── Settings.js              ← MongoDB Settings schema
│   ├── routes/
│   │   ├── customers.js             ← All customer API endpoints
│   │   └── settings.js              ← Settings API endpoints
│   └── package.json
│
└── frontend/                        ← React Native (Expo) app
    ├── App.js                       ← Navigation setup
    ├── app.json                     ← Expo config
    ├── package.json
    └── src/
        ├── utils/
        │   └── api.js               ← ⚠️ PUT YOUR API URL HERE
        ├── context/
        │   └── AppContext.js        ← Global state + API calls
        ├── theme/
        │   └── index.js             ← Colors, styles
        ├── components/
        │   └── index.js             ← Shared UI components
        └── screens/
            ├── HomeScreen.js        ← Customer list
            ├── CustomerDetailScreen.js ← Full customer view
            ├── EditCustomerScreen.js   ← Edit customer
            ├── AddCustomerScreen.js    ← Add customer
            ├── WhatsAppScreen.js    ← WhatsApp reminders
            ├── ReportScreen.js      ← Monthly report
            └── SettingsScreen.js    ← App settings
```

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/customers` | Get all customers |
| POST | `/api/customers` | Create customer |
| PUT | `/api/customers/:id` | Update customer |
| DELETE | `/api/customers/:id` | Delete customer |
| POST | `/api/customers/:id/payment` | Mark payment |
| POST | `/api/customers/:id/adddate` | Add tiffin date |
| GET | `/api/customers/stats/summary` | Get totals |
| POST | `/api/customers/seed/defaults` | Seed 15 customers |
| GET | `/api/settings` | Get settings |
| PUT | `/api/settings` | Update settings |

---

## ❓ Troubleshooting

**App shows "Connection Failed"**
→ Check your API URL in `frontend/src/utils/api.js`
→ Make sure backend is deployed and running on Render

**MongoDB connection failed (backend)**
→ Check your `MONGO_URI` environment variable on Render
→ Make sure your IP `0.0.0.0/0` is whitelisted in MongoDB Atlas

**Expo QR not working**
→ Make sure phone and computer are on the SAME WiFi network
→ Try pressing `w` in expo terminal to open web version first

**Build error: npm install fails**
→ Delete `node_modules` folder and run `npm install` again

---

Built with ❤️ for Swad Tiffins
Stack: MongoDB Atlas + Express.js + React Native + Expo
