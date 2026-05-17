# Interview AI - YouTube Tutorial Project

An AI-powered interview preparation system built with React + Vite (Frontend) and Express.js (Backend).

![Status](https://img.shields.io/badge/status-production--ready-brightgreen)
![License](https://img.shields.io/badge/license-ISC-blue)

## 🎯 Overview

Interview AI is a full-stack application that helps job candidates prepare for interviews by:
- Analyzing resumes against job descriptions
- Generating personalized interview questions (technical & behavioral)
- Identifying skill gaps with severity levels
- Creating day-by-day preparation roadmaps
- Providing interview reports as downloadable PDFs

All powered by Google's GenAI for intelligent analysis.

## 🚀 Quick Start

### Prerequisites
- Node.js v14+
- MongoDB (local or Atlas)
- Google GenAI API Key
- npm or yarn

### Clone & Setup

```bash
# Clone repository
git clone <repository-url>
cd interview-ai-yt-main

# Backend Setup
cd Backend
npm install
cp .env.example .env
# Edit .env with your credentials

# Frontend Setup (in new terminal)
cd Frontend
npm install
cp .env.example .env
```

### Run Development Servers

```bash
# Terminal 1: Backend
cd Backend
npm run dev

# Terminal 2: Frontend
cd Frontend
npm run dev
```

Backend runs on `http://localhost:3000`
Frontend runs on `http://localhost:5173`

## 📁 Project Structure

```
interview-ai-yt-main/
├── Backend/                    # Express.js API server
│   ├── src/
│   │   ├── app.js             # Express app setup
│   │   ├── config/            # Configuration
│   │   ├── controllers/       # Route handlers
│   │   ├── middlewares/       # Custom middlewares
│   │   ├── models/            # MongoDB schemas
│   │   ├── routes/            # API routes
│   │   └── services/          # Business logic & AI
│   ├── server.js              # Server entry point
│   ├── package.json
│   ├── .env.example           # Example env variables
│   └── README.md              # Backend documentation
│
└── Frontend/                   # React + Vite application
    ├── src/
    │   ├── features/          # Feature modules
    │   │   ├── auth/          # Authentication
    │   │   └── interview/     # Interview reports
    │   ├── App.jsx
    │   ├── main.jsx
    │   └── style/
    ├── index.html
    ├── vite.config.js
    ├── package.json
    ├── .env.example           # Example env variables
    └── README.md              # Frontend documentation
```

## 🔐 Security Checklist

✅ **Implemented:**
- Environment variables for all secrets
- Password hashing with bcryptjs
- JWT-based authentication
- Token blacklist for logout
- CORS protection
- `.env` files gitignored

✅ **What to do before pushing:**
- [ ] Create GitHub repo
- [ ] Update `.gitignore` to exclude `.env` files
- [ ] Review and update environment variables for production
- [ ] Set secure JWT_SECRET in production
- [ ] Configure CORS_ORIGIN for production frontend URL
- [ ] Enable HTTPS on production servers
- [ ] Set up MongoDB Atlas with authentication

## 📚 Documentation

- [Backend Documentation](Backend/README.md) - Setup, API endpoints, and troubleshooting
- [Frontend Documentation](Frontend/README.md) - Features, usage, and deployment

## 🛠️ Technology Stack

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB + Mongoose
- **Authentication**: JWT + bcryptjs
- **AI**: Google GenAI
- **PDF**: Puppeteer
- **File Upload**: Multer

### Frontend
- **Framework**: React 19
- **Build**: Vite
- **Routing**: React Router v7
- **HTTP**: Axios
- **Styling**: SCSS
- **State**: React Context API

## 🔄 Workflow

1. **User Registration/Login**
   - Secure authentication with JWT tokens
   - Tokens stored in HTTP-only cookies

2. **Upload Resume & Job Description**
   - Resume parsing from PDF/DOCX
   - Job description analysis
   - Optional self-description

3. **AI Report Generation**
   - Google GenAI analyzes profile vs job
   - Generates technical questions
   - Creates behavioral questions
   - Identifies skill gaps
   - Produces preparation plan

4. **View Report**
   - Match score calculation
   - Interactive question/answer interface
   - Skill gap severity indicators
   - Day-by-day roadmap

5. **Download PDF**
   - Generate personalized report PDF
   - Share or print preparation guide

## 📝 Environment Variables

### Backend (.env)
```env
MONGO_URI=mongodb://localhost:27017/interview-ai
JWT_SECRET=your-secret-key-here
GOOGLE_GENAI_API_KEY=your-api-key
CORS_ORIGIN=http://localhost:5173
PORT=3000
NODE_ENV=development
```

### Frontend (.env)
```env
VITE_API_BASE_URL=http://localhost:3000
```

## 🚀 Deployment

### Backend
- Deploy to Heroku, Railway, Render, or AWS
- Update environment variables for production
- Configure MongoDB Atlas connection
- Set CORS_ORIGIN to production frontend URL

### Frontend
- Deploy to Vercel, Netlify, or traditional hosting
- Set VITE_API_BASE_URL to production backend URL
- Run `npm run build` to create optimized production build

## 🐛 Common Issues

### MongoDB Connection Error
- Ensure MongoDB is running
- Check connection string in `.env`

### CORS Errors
- Verify `CORS_ORIGIN` matches frontend URL
- Restart backend server after env changes

### API Connection Failed
- Check backend is running on correct port
- Verify `VITE_API_BASE_URL` in frontend `.env`

See detailed troubleshooting in [Backend README](Backend/README.md) and [Frontend README](Frontend/README.md).

## 📖 Learning Resources

This project demonstrates:
- Full-stack JavaScript development
- MERN stack concepts
- API design and authentication
- React hooks and Context API
- MongoDB schema design
- Express middleware
- Async/await patterns
- File upload handling
- External API integration

## 🤝 Contributing

1. Create a feature branch
2. Make your changes
3. Test thoroughly
4. Submit a pull request

## 📄 License

ISC

## ⭐ Support

If you find this project helpful, please give it a star! For issues or questions, create an issue in the repository.

---

**Created for YouTube Tutorial** - Learn full-stack development with AI integration!
