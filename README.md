# 🎓 SkillSwap - Peer Learning & Collaboration Platform

![SkillSwap](https://img.shields.io/badge/version-1.0.0-blue)
![Node.js](https://img.shields.io/badge/node-v16%2B-green)
![React](https://img.shields.io/badge/react-18.3-blue)
![MongoDB](https://img.shields.io/badge/mongodb-7.0-green)

**SkillSwap** is a full-stack web application that connects students and learners to exchange skills. Users can list skills they can teach, discover skills they want to learn, and connect with learning partners for mutual skill exchange through scheduled sessions.

## 🌟 Features

- **👤 User Authentication**: Secure signup/login with JWT tokens
- **📚 Skill Management**: Add, edit, and manage skills you can teach
- **🎯 Learning Goals**: Track goals for skills you want to learn with progress monitoring
- **👥 Smart Matching**: Get recommendations based on skill complementarity
- **📅 Session Management**: Schedule, complete, and rate learning sessions
- **📊 Progress Dashboard**: Visualize learning progress and statistics
- **⭐ Rating System**: Rate learning partners and sessions
- **📈 Analytics**: Track sessions completed, hours learned, and improvement

## 🏗️ Tech Stack

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB ODM
- **JWT** - Authentication
- **bcryptjs** - Password hashing
- **CORS** - Cross-origin resource sharing

### Frontend
- **React 18** - UI library
- **Vite** - Build tool
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling
- **shadcn/ui** - Component library
- **React Router** - Navigation
- **Fetch API** - HTTP requests

## 📋 Prerequisites

Before you begin, ensure you have installed:
- **Node.js** (v16 or higher) - [Download](https://nodejs.org/)
- **npm** (comes with Node.js)
- **MongoDB** (local or [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) - free)
- **Git** - [Download](https://git-scm.com/)

## 🚀 Quick Start

### Step 1: Clone or Extract Project

```bash
# Navigate to project directory
cd skillswap
```

### Step 2: Backend Setup

```bash
cd server

# Install dependencies
npm install

# Create .env file (if not exists)
# Edit .env with your MongoDB URI and JWT secret
cat > .env << EOF
MONGODB_URI=mongodb://localhost:27017/skillswap
JWT_SECRET=your_super_secret_jwt_key_change_in_production_12345
PORT=5000
NODE_ENV=development
EOF

# Start backend server
npm run dev
```

**Backend will be running on:** `http://localhost:5000`

### Step 3: Frontend Setup (New Terminal)

```bash
cd client

# Install dependencies
npm install

# Create .env file (if not exists)
cat > .env << EOF
VITE_API_URL=http://localhost:5000/api
EOF

# Start frontend development server
npm run dev
```

**Frontend will be running on:** `http://localhost:5173`

### Step 4: MongoDB Setup

#### Option A: Local MongoDB
```bash
# macOS (with Homebrew)
brew install mongodb-community
brew services start mongodb-community

# Ubuntu/Debian
sudo systemctl start mongod

# Windows
# Run MongoDB service from Services
```

#### Option B: MongoDB Atlas (Cloud)
1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create free account
3. Create a free cluster
4. Get connection string
5. Update `MONGODB_URI` in `server/.env`

## 🔑 Demo Credentials

Once setup is complete, you can login with:

```
Email: demo@skillswap.com
Password: demo123456
```

Or create your own account.

## 📚 API Documentation

### Authentication Endpoints

#### POST `/api/auth/signup`
Register a new user
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

#### POST `/api/auth/login`
Login user and get JWT token
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

#### GET `/api/auth/profile`
Get current user profile (requires auth)

#### PUT `/api/auth/profile`
Update user profile (requires auth)

### Skills Endpoints

#### POST `/api/skills/add`
Add a new skill (requires auth)
```json
{
  "name": "React",
  "proficiency": "advanced",
  "description": "Frontend development",
  "yearsOfExperience": 4
}
```

#### PUT `/api/skills/update/:skillIndex`
Update a skill (requires auth)

#### DELETE `/api/skills/delete/:skillIndex`
Delete a skill (requires auth)

#### GET `/api/skills/recommended`
Get recommended learning partners (requires auth)

### Learning Goals Endpoints

#### POST `/api/learning/goal/add`
Add a learning goal (requires auth)
```json
{
  "skill": "Machine Learning",
  "targetProficiency": "intermediate",
  "description": "Learn ML basics"
}
```

#### PUT `/api/learning/goal/update/:goalIndex`
Update learning goal (requires auth)

#### DELETE `/api/learning/goal/delete/:goalIndex`
Delete learning goal (requires auth)

#### GET `/api/learning/progress`
Get learning progress and stats (requires auth)

### Sessions Endpoints

#### POST `/api/sessions/create`
Create a new learning session (requires auth)
```json
{
  "studentId": "userId",
  "skillTaught": "React",
  "skillLearned": "Web Design",
  "title": "Learn React Basics",
  "description": "Introduction to React",
  "sessionDate": "2024-03-15T10:00:00Z",
  "duration": 60
}
```

#### GET `/api/sessions/my-sessions`
Get all user sessions (requires auth)

#### PUT `/api/sessions/complete/:sessionId`
Mark session as completed (requires auth)

#### PUT `/api/sessions/rate/:sessionId`
Rate a session (requires auth)
```json
{
  "score": 5,
  "feedback": "Great session!",
  "ratedBy": "student"
}
```

#### GET `/api/sessions/stats`
Get session statistics (requires auth)

## 🗄️ Database Schema

### User
```javascript
{
  name: String,
  email: String (unique),
  password: String (hashed),
  bio: String,
  avatar: String,
  skills: [{
    name: String,
    proficiency: 'beginner' | 'intermediate' | 'advanced' | 'expert',
    description: String,
    yearsOfExperience: Number
  }],
  learningGoals: [{
    skill: String,
    targetProficiency: String,
    description: String,
    status: 'not-started' | 'in-progress' | 'completed',
    progress: Number (0-100)
  }],
  connections: [ObjectId],
  matches: [{
    userId: ObjectId,
    matchedSkill: String,
    wantedSkill: String,
    status: String
  }],
  ratings: {
    average: Number,
    count: Number
  },
  sessionsCompleted: Number
}
```

### Session
```javascript
{
  teacher: ObjectId,
  student: ObjectId,
  skillTaught: String,
  skillLearned: String,
  title: String,
  description: String,
  duration: Number (minutes),
  sessionDate: Date,
  status: 'scheduled' | 'completed' | 'cancelled',
  rating: {
    fromStudent: { score: Number, feedback: String },
    fromTeacher: { score: Number, feedback: String }
  }
}
```

## 🎯 User Guide

### 1. Sign Up
- Navigate to `/signup`
- Enter name, email, and password
- Click "Sign Up"
- Automatically logged in and redirected to dashboard

### 2. Add Skills
- Go to Skills tab
- Click "Add Skill"
- Enter skill name, proficiency level, and experience
- Skills appear in your profile

### 3. Set Learning Goals
- Go to Learning Goals tab
- Click "Add Goal"
- Set target skill and proficiency level
- Track progress with visual bars

### 4. Find Learning Partners
- View recommended users based on skill matches
- View their skills and ratings
- Create sessions to learn together

### 5. Manage Sessions
- Schedule sessions with learning partners
- Mark sessions as completed
- Rate sessions and provide feedback
- Track total hours and sessions completed

## 🔧 Troubleshooting

### Issue: MongoDB Connection Error
**Solution:**
- Ensure MongoDB is running (`mongod` command)
- Check `MONGODB_URI` in `.env` file
- For Atlas, ensure IP is whitelisted

### Issue: CORS Errors
**Solution:**
- Verify backend is running on port 5000
- Check `VITE_API_URL` in client `.env`
- Ensure CORS is enabled in Express

### Issue: Token Expired
**Solution:**
- Login again to get new token
- Token expires after 30 days
- Check browser console for errors

### Issue: Port Already in Use
**Solution:**
```bash
# Find process using port (macOS/Linux)
lsof -i :5000  # Backend
lsof -i :5173  # Frontend

# Kill process
kill -9 <PID>
```

## 📦 Deployment

### Deploy Backend (Heroku/Railway)
1. Create account on hosting platform
2. Push code to GitHub
3. Connect repo to hosting platform
4. Set environment variables
5. Deploy

### Deploy Frontend (Vercel/Netlify)
1. Push code to GitHub
2. Connect repo to Vercel/Netlify
3. Set `VITE_API_URL` to your backend URL
4. Deploy automatically on push

### Database (MongoDB Atlas)
- Use free tier for development
- Upgrade for production

## 📝 Project Structure

```
skillswap/
├── server/
│   ├── src/
│   │   ├── models/
│   │   │   ├── User.js
│   │   │   └── Session.js
│   │   ├── routes/
│   │   │   ├── auth.js
│   │   │   ├── skills.js
│   │   │   ├── learning.js
│   │   │   └── sessions.js
│   │   ├── middleware/
│   │   │   └── auth.js
│   │   └── server.js
│   ├── package.json
│   ├── .env
│   └── seed.js
├── client/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── SignIn.jsx
│   │   │   ├── SignUp.jsx
│   │   │   └── Dashboard.jsx
│   │   ├── components/
│   │   │   ├── ProtectedRoute.jsx
│   │   │   ├── SkillsSection.jsx
│   │   │   ├── LearningGoals.jsx
│   │   │   └── SessionsSection.jsx
│   │   ├── context/
│   │   │   └── AuthContext.jsx
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── package.json
│   ├── .env
│   └── vite.config.ts
└── README.md
```

## 🎓 Learning Resources

- [Express.js Documentation](https://expressjs.com/)
- [MongoDB Documentation](https://docs.mongodb.com/)
- [React Documentation](https://react.dev/)
- [JWT Authentication](https://jwt.io/)
- [Tailwind CSS](https://tailwindcss.com/)

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- Built with love for peer learning
- Inspired by skill exchange communities
- Thanks to all contributors

## 📞 Support

Need help? 
- Check [Troubleshooting](#-troubleshooting) section
- Review [API Documentation](#-api-documentation)
- Check browser console for error messages
- Review server logs for backend errors

---

**Made with ❤️ for learners everywhere**

**Happy Learning! 🚀**
