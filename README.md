# Be My Friend 🎓

**A student-centric social platform for planning campus activities and meeting peers safely.**

Be My Friend lets university students create and join campus events, and is limited to verified students: only university e-mail addresses (`@ogr.ktu.edu.tr`, `@ktu.edu.tr`) can register.

## ✨ Features

- **Verified student sign-up** – registration is restricted to KTU e-mail domains
- **Secure authentication** – passwords are hashed with **bcrypt** before they are stored
- **Event management** – create events with title, category, capacity, end date and description
- **Live event feed** – only events that have not expired are listed, newest first
- **Profile page** and responsive UI built with React + Tailwind CSS

## 🛠 Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, Tailwind CSS |
| Backend | Node.js, Express 5, REST API |
| Database | PostgreSQL (Neon), `pg` |
| Security | bcrypt password hashing, e-mail domain validation, parameterized SQL queries |

## 📁 Project Structure

```
be_my_friend/
├── frontend/   # React + Vite + Tailwind UI (Login, Register, Main page, Events, Profile)
├── backend/    # Express server and API routes (auth, events, profile, notifications)
└── database/   # PostgreSQL schema
```

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register with a university e-mail |
| POST | `/api/auth/login` | Log in |
| POST | `/api/etkinlikler/olustur` | Create a new event |
| GET | `/api/etkinlikler/hepsi` | List all active events |

## 🚀 Getting Started

**Backend**
```bash
cd backend
npm install
# create a .env file containing: DATABASE_URL=<your PostgreSQL connection string>
node server.js          # runs on http://localhost:5000
```

**Frontend**
```bash
cd frontend
npm install
npm run dev
```

**Database**: run `database/shema.sql` on your PostgreSQL instance.

## 👥 Team

Developed as a Software Engineering course project by [Gökçe Kılınç](https://github.com/KlncGokcee) and [Selim Kırım](https://github.com/Selimkirim).
