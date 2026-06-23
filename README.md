# 🚀 Personal Portfolio — Full Stack

A modern, full-stack personal portfolio built with **React + TypeScript** on the frontend and **Node.js + Express** on the backend.

---

## 📁 Project Structure

```
portfolio/
├── frontend/          # React + TypeScript + Vite
│   ├── src/
│   │   ├── components/   # Reusable UI components
│   │   ├── pages/        # Page-level components
│   │   ├── hooks/        # Custom React hooks
│   │   ├── lib/          # API client & utilities
│   │   └── styles/       # Global CSS & design tokens
│   └── public/
├── backend/           # Node.js + Express + TypeScript
│   └── src/
│       ├── routes/       # API route definitions
│       ├── controllers/  # Request handlers
│       └── middleware/   # Auth, CORS, error handling
├── .github/
│   └── workflows/     # CI/CD GitHub Actions
└── docker-compose.yml
```

---

## ✨ Features

- ⚡ Vite-powered React + TypeScript frontend  
- 🌐 Express REST API backend with TypeScript  
- 📬 Contact form with email sending (Nodemailer)  
- 💼 Projects showcase with live/GitHub links  
- 🎨 Animated hero section with smooth scroll  
- 📱 Fully responsive design  
- 🚀 GitHub Actions CI/CD pipeline  
- 🐳 Docker Compose for local development  

---

## 🛠️ Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/portfolio.git
cd portfolio
```

### 2. Install all dependencies
```bash
# Frontend
cd frontend && npm install

# Backend
cd ../backend && npm install
```

### 3. Configure environment variables

**Frontend** (`frontend/.env`):
```env
VITE_API_URL=http://localhost:4000
```

**Backend** (`backend/.env`):
```env
PORT=4000
EMAIL_USER=your@email.com
EMAIL_PASS=your_app_password
CONTACT_TO=your@email.com
```

### 4. Run locally
```bash
# From root — run both together
npm run dev
```

Or separately:
```bash
cd frontend && npm run dev    # http://localhost:5173
cd backend  && npm run dev    # http://localhost:4000
```

---

## 🐳 Docker

```bash
docker-compose up --build
```

---

## 🚀 Deploy

| Layer    | Recommended Platform |
|----------|----------------------|
| Frontend | Vercel / Netlify     |
| Backend  | Railway / Render     |

Update `VITE_API_URL` in your frontend env to point to the deployed backend URL.

---

## 📄 License

MIT © Your Name
