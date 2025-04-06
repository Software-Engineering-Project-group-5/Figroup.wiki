# 🚀 Install & Deploy

This guide will help you set up and deploy the **FairShare** MERN application both locally and to the cloud using **Render**.

---

## 🧩 Tech Stack

- **MongoDB Atlas** – Cloud-hosted NoSQL database
- **Express.js** – Backend framework
- **React.js (with Vite)** – Frontend (⚡ Fast with dev server)
- **Node.js** – Runtime environment
- **Render** – Deployment platform (for both frontend and backend)
- **Twelve Data API** – Used for fetching real-time investment data

---

## 💻 Local Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/your-username/fairshare.git
cd fairshare
```

### 2. Set up the backend

```bash
cd server
npm install
```

Create a `.env` file inside the `backend/` folder:

```env
PORT=5000
MONGO_URI=your_mongo_atlas_uri
JWT_SECRET=your_jwt_secret
STOCK_API_KEY=your_api_key (12data)
```

Start the backend locally:

```bash
node server.js
```

### 3. Set up the frontend

```bash
cd ../frontend
npm install
```

Run the frontend:

```bash
npm run dev
```

Your app will now be live on:  
Frontend → `http://localhost:5173`  
Backend → `http://localhost:5001`

---

## ☁️ Deployment on Render

You can deploy both the frontend and backend using **Render**.

---

### 🔧 Backend Deployment

1. Go to [Render](https://render.com) and create a new **Web Service**
2. Connect your GitHub repo and select the **server** folder
3. Set the build and start commands:
   ```
   Build Command: npm install
   Start Command: node server.js
   ```
4. Add the following environment variables:

| Key                  | Value                          |
|----------------------|--------------------------------|
| MONGO_URI            | your MongoDB Atlas URI         |
| JWT_SECRET           | your JWT secret                |
| STOCK_API_KEY        | your TwelveData API key        |
| CLIENT_URL           | your frontend render URL       |

---

### 🎨 Frontend Deployment (React + Vite)

1. Create another **Web Service** on Render
2. Choose the `frontend/` folder
3. Set the build and start commands:
   ```
   Build Command: npm install && npm run build
   ```
---

---

## ✅ Final Notes

- Both frontend and backend are deployed as **separate web services** on Render.
- All API calls from the frontend are routed to your backend using the `/api` base path.
- You must have a free account on [TwelveData](https://twelvedata.com) to obtain the stock market API key.

---
