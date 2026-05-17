# Interview AI Backend

An AI-powered interview preparation system backend built with Express.js, MongoDB, and Google GenAI.

## Features

- **User Authentication**: Secure registration and login with JWT tokens
- **Interview Report Generation**: AI-powered analysis of resumes against job descriptions
- **Preparation Plans**: Personalized day-wise preparation roadmaps
- **Technical & Behavioral Questions**: AI-generated interview questions tailored to the role
- **Resume Analysis**: Skill gap identification with severity levels
- **PDF Generation**: Create interview reports as PDFs
- **Token Blacklist**: Secure logout with token invalidation

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (local or Atlas connection)
- Google GenAI API Key
- npm or yarn

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Setup environment variables**
   ```bash
   cp .env.example .env
   ```
   
   Edit `.env` and add your configuration:
   ```env
   MONGO_URI=mongodb://localhost:27017/interview-ai
   JWT_SECRET=your-secret-key-change-in-production
   GOOGLE_GENAI_API_KEY=your-google-genai-api-key
   CORS_ORIGIN=http://localhost:5173
   PORT=3000
   NODE_ENV=development
   ```

## Running the Server

**Development mode** (with auto-reload):
```bash
npm run dev
```

**Production mode**:
```bash
node server.js
```

The server will start on `http://localhost:3000`

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/logout` - Logout user
- `GET /api/auth/get-me` - Get current user details

### Interview
- `POST /api/interview/` - Generate interview report
- `GET /api/interview/report/:id` - Get specific interview report
- `GET /api/interview/` - Get all user's interview reports
- `POST /api/interview/resume/pdf/:id` - Generate resume PDF

## Project Structure

```
Backend/
├── src/
│   ├── app.js              # Express app configuration
│   ├── config/
│   │   └── database.js     # MongoDB connection
│   ├── controllers/        # Route controllers
│   │   ├── auth.controller.js
│   │   └── interview.controller.js
│   ├── middlewares/        # Custom middlewares
│   │   ├── auth.middleware.js
│   │   └── file.middleware.js
│   ├── models/             # MongoDB schemas
│   │   ├── user.model.js
│   │   ├── interviewReport.model.js
│   │   └── blacklist.model.js
│   ├── routes/             # API routes
│   │   ├── auth.routes.js
│   │   └── interview.routes.js
│   └── services/           # Business logic
│       └── ai.service.js
├── server.js               # Server entry point
├── package.json
└── .env                    # Environment variables (not committed)
```

## Technologies Used

- **Framework**: Express.js
- **Database**: MongoDB with Mongoose
- **Authentication**: JWT with bcryptjs
- **AI**: Google GenAI
- **PDF Generation**: Puppeteer
- **File Upload**: Multer
- **Environment**: dotenv

## Security Features

- Password hashing with bcryptjs
- JWT-based authentication
- Token blacklist for logout
- CORS configuration
- Environment variable protection

## Troubleshooting

### MongoDB Connection Error
- Ensure MongoDB is running locally or update `MONGO_URI` for Atlas
- Check connection string format

### API Key Errors
- Verify `GOOGLE_GENAI_API_KEY` is valid
- Check API quota limits on Google Cloud

### CORS Errors
- Update `CORS_ORIGIN` in `.env` to match frontend URL
- Ensure credentials are enabled in frontend requests

## Development

### Adding New Routes
1. Create controller in `src/controllers/`
2. Create routes file in `src/routes/`
3. Import and use in `src/app.js`

### Adding New Models
1. Create schema in `src/models/`
2. Export model using mongoose

## Deployment

1. Set production environment variables
2. Use a process manager (PM2, Forever, etc.)
3. Configure reverse proxy (Nginx, Apache)
4. Enable HTTPS
5. Update `CORS_ORIGIN` to production frontend URL

## Support

For issues and questions, please create an issue in the repository.
