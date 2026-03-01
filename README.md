# 🌊 HabitFlow - Full Stack App

> Build habits. Track progress. Flow through life.

## 🌐 Live Links
- 🖥️ Frontend: https://habitflowapplication.netlify.app
- ⚙️ Backend API: https://habitflow-backend-gqzx.onrender.com
- 📁 Frontend Repo: https://github.com/chash-code/habitflow-frontend.git
- 📁 Backend Repo: https://github.com/chash-code/habitflow-backend.git

## 🗄️ Database
- Supabase Project URL: https://rmqcvkgvzhpladfeqrzs.supabase.co
- Database: PostgreSQL via Supabase

## 📋 Project Description
HabitFlow is a modern full-stack habit tracking 
application that helps users build and maintain 
positive daily habits through daily tracking, 
progress visualization, motivational quotes, 
PDF reports and dark/light mode support.

## ✨ Features
- 🔐 User Authentication (Signup/Login/Logout)
- 📊 Interactive Dashboard
- 💬 Rotating Motivational Quotes
- 💧 15 Pre-built Daily Habits
- 🔥 One Tap Daily Habit Tracking
- 📈 Weekly Progress Visualization
- 📄 Download Progress Report as PDF
- 🌙 Dark Mode and Light Mode
- 📱 Fully Responsive Design
- ➕ Create Custom Habits

## 🛠️ Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| React.js | Frontend Framework |
| Tailwind CSS | Styling |
| React Router DOM | Navigation |
| Axios | API Communication |
| Lucide React | Icons |
| jsPDF | PDF Generation |
| Vite | Build Tool |

### Backend
| Technology | Purpose |
|---|---|
| Node.js | Runtime |
| Express.js | Framework |
| Supabase | Database |
| JWT | Authentication |
| CORS | Security |

## 📡 API Endpoints

### Auth
POST /api/auth/signup
POST /api/auth/login
POST /api/auth/logout

### Habits
GET    /api/habits
POST   /api/habits
PUT    /api/habits/:id
DELETE /api/habits/:id

### Logs
GET    /api/logs
POST   /api/logs
DELETE /api/logs/:id

## 🗄️ Database Schema

### habits table
id, user_id, name, category, 
difficulty, frequency, created_at

### habit_logs table
id, habit_id, user_id, 
completed_at, notes, created_at

## ⚙️ Environment Variables Needed

### Frontend

### Backend


## 📁 Project Structure

### Frontend
src/
├── components/
│   └── Navbar.jsx
├── pages/
│   ├── Landing.jsx
│   ├── Login.jsx
│   ├── Signup.jsx
│   ├── Dashboard.jsx
│   ├── Habits.jsx
│   └── Progress.jsx
├── context/
│   └── AuthContext.jsx
├── services/
│   └── api.js
└── App.jsx

### Backend
backend/
├── controllers/
│   ├── authController.js
│   ├── habitController.js
│   └── logController.js
├── routes/
│   ├── authRoutes.js
│   ├── habitRoutes.js
│   └── logRoutes.js
├── middleware/
│   └── auth.js
├── config/
│   └── supabase.js
└── server.js

## 🚀 Deployment
- Frontend deployed on Netlify
- Backend deployed on Render
- Database on Supabase

## 👨‍💻 student 
chash
Full Stack learning 
Capstone Project 2026
