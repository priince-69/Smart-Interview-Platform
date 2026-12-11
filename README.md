# ByteHire — AI-Powered Smart Interview Platform

**Live Demo:** [https://bytehire-1.onrender.com/](https://bytehire-1.onrender.com/) *(Note: Hosted on Render's free tier—initial load may take ~30–40 seconds if the server is waking from sleep)*  

**Repository:** [github.com/priince-69/Smart-Interview-Platform](https://github.com/priince-69/Smart-Interview-Platform)

**Author:** Prince Kumar ([@priince-69](https://github.com/priince-69))

ByteHire is a full-stack smart interview platform designed to help candidates prepare for technical and behavioral interviews through AI-driven question generation, real-time answer evaluation, and structured performance insights.

---

## Recruiter & Reviewer Quick Access

- **Live Application:** [https://bytehire-1.onrender.com/](https://bytehire-1.onrender.com/)
- 
- **Source Code:** [https://github.com/priince-69/Smart-Interview-Platform](https://github.com/priince-69/Smart-Interview-Platform)
- 
- **Demo Account (Optional):** *Add a test email & password here so recruiters can test a mock interview in one click without registering.*

---

## Key Highlights

- **Full-Stack Production Architecture:** Built with a decoupled React frontend and a Node.js/Express REST API backed by MongoDB, deployed on Render.
- 
- **Role- & Stack-Specific AI Interviews:** Dynamically generates tailored technical and behavioral questions based on target role, experience level, and tech stack.
- 
- **Automated Evaluation & Scoring:** Analyzes candidate responses in real time to deliver actionable feedback, model answers, and readiness scores.
- 
- **Authentication & Session Persistence:** Secure JWT-based authentication with persistent interview history, score tracking, and past session review.
- 
- **Responsive, Distraction-Free UI:** Clean interface built for seamless desktop and mobile mock interview workflows.

---

## Tech Stack

| Layer | Technologies |

| :--- | :--- |
| **Frontend** | React, JavaScript (ES6+), HTML5, CSS3 / Tailwind CSS |
| **Backend** | Node.js, Express.js, RESTful APIs |
| **Database** | MongoDB, Mongoose |
| **AI Integration** | LLM API Integration (Prompt Engineering & Structured Response Evaluation) |
| **Authentication & Security** | JWT (JSON Web Tokens), bcrypt, CORS, Environment-based Configuration |
| **Deployment** | Render |

---

## Core Features

1. **Custom Interview Configuration**
   - Customize mock interviews by job role, tech stack, difficulty level, and question count.
  
2. **Interactive Interview Experience**
   - Step-by-step question flow with clean state management and structured response submission.
- 
1. **AI Feedback & Readiness Report**
   - Evaluates technical accuracy, clarity, and completeness, highlighting key strengths and improvement areas after every session.
- 
1. **Candidate Dashboard & History**
   - Tracks completed mock interviews, average scores, and historical feedback to measure progress over time.

---

## System Architecture

```text
┌──────────────────────┐       HTTPS / JSON        ┌─────────────────────────┐
│    React Frontend    │ ◄───────────────────────► │   Express.js REST API   │
│  (UI, State, Auth)   │                           │ (Auth, Session Routing) │
└──────────────────────┘                           └───────────┬─────────────┘
                                                               │
                                       ┌───────────────────────┴───────────────────────┐
                                       ▼                                               ▼
                         ┌───────────────────────────┐                   ┌───────────────────────────┐
                         │      MongoDB Atlas        │                   │       AI / LLM Engine     │
                         │ (Users, Sessions, Scores) │                   │ (Questions & Evaluation)  │
                         └───────────────────────────┘                   └───────────────────────────┘
```

---

## Local Setup & Installation

### Prerequisites
- Node.js (v18+)
- npm or yarn
- MongoDB connection URI
- AI API Key (e.g., Gemini / OpenAI)

### 1. Clone the Repository
```bash
git clone https://github.com/priince-69/Smart-Interview-Platform.git
cd Smart-Interview-Platform
```

### 2. Configure Environment Variables
Create a `.env` file in your backend directory:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
AI_API_KEY=your_llm_api_key
CLIENT_URL=http://localhost:5173
```

### 3. Install Dependencies & Run

```bash
# Start the backend
cd server
npm install
npm run dev

# In a new terminal, start the frontend
cd client
npm install
npm run dev
```

---

## Future Roadmap

- [ ] Real-time voice-to-text interview mode using Web Speech API
- [ ] Integrated live code editor with automated test-case execution for DSA rounds
- [ ] Downloadable PDF interview performance reports
- [ ] Recruiter portal for generating and sharing custom assessment links

---

## Connect with Me

- **GitHub:** [github.com/priince-69](https://github.com/priince-69)
- **Live Project:** [bytehire-1.onrender.com](https://bytehire-1.onrender.com/)
