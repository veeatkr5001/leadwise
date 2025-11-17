# **Vibe Coaching — iOS Mobile App**
A dual-LLM spiritual growth application powered by React.js, MUI, ChatGPT, and Gemini.

---

## **Overview**

**Vibe Coaching** is a mobile iOS application built with **React.js** and **Material-UI (MUI)**, designed to help users grow spiritually through personalized training programs grounded in Christian principles.

The system uses a **dual-LLM intelligence layer**—OpenAI’s ChatGPT and Google’s Gemini—to:

- Assess user intentions  
- Identify spiritual strengths and weaknesses  
- Detect gaps in practice or knowledge  
- Generate targeted micro-lessons  
- Provide voice-enabled coaching and prayer guidance  
- Create structured growth programs  
- Communicate via chat or voice  

To support scalability and long-term maintainability, the repository is structured as a **frontend + backend monorepo**.

---

# **Monorepo Structure**

```
/leadwise
  /frontend       → React.js + MUI mobile app
  /backend        → Node.js/Express API + AI agents
  README.md
  package.json
```

---

# **Frontend (React.js + MUI)**

### **Location:** `/frontend`

The frontend is the iOS-optimized mobile interface that delivers:

- Chat coaching  
- Voice-based input and output  
- Lesson and devotional views  
- Program dashboards  
- Progress insights  
- Onboarding spiritual assessment  
- Account + preferences management  

### **Frontend Tech Stack**

- React.js  
- Material-UI  
- Vite  
- React Router  
- Zustand or Context API  
- Axios for backend communication  
- Optional: Capacitor or Expo for building the iOS bundle  

### **Frontend Folder Structure**

```
/frontend
  /src
    /components
    /views
    /layout
    /theme
    /hooks
    /context
    /services        → API clients
    /utils
    /assets
```

---

# **Backend (Node.js API + Multi-Agent AI System)**

### **Location:** `/backend`

The backend handles:

- Multi-agent AI orchestration  
- Spiritual assessments  
- Program generation  
- Scripture recommendations  
- Voice processing (STT + TTS)  
- Secure API endpoints  
- User authentication and data storage  

### **AI Agents Included**

- **Strength Agent**  
- **Weakness Agent**  
- **Program Builder Agent**  
- **Voice Agent**  
- **Accountability Agent**  
- **Reflection Agent**  

### **Backend Tech Stack**

- Node.js + Express  
- OpenAI + Gemini API clients  
- Firebase / Supabase (optional)  
- PostgreSQL or Firestore  
- WebSockets (streaming responses)  
- Winston logging  
- Zod validation  
- JWT or Firebase Auth  

### **Backend Folder Structure**

```
/backend
  /src
    /agents
      strengthAgent.js
      weaknessAgent.js
      programBuilderAgent.js
      voiceAgent.js
      accountabilityAgent.js
    /routes
    /controllers
    /services
      openai.js
      gemini.js
    /middleware
    /models
    /utils
    /config
  app.js
```

---

# **Environment Variables**

Create a root `.env` file:

```
OPENAI_API_KEY=your-openai-key
GEMINI_API_KEY=your-gemini-key
DATABASE_URL=your-database-url
JWT_SECRET=your-secret
```

You may also add service-specific `.env` files inside `/frontend` and `/backend`.

---

# **Running the Project**

## **1. Install dependencies**

From the root:

```
npm install
```

Then:

```
cd frontend && npm install
cd ../backend && npm install
```

---

## **2. Start the development environment**

### **Frontend**
```
cd frontend
npm run dev
```

### **Backend**
```
cd backend
npm run dev
```

---

# **Roadmap**

- [ ] Multi-agent orchestration layer  
- [ ] Voice interface (STT + TTS)  
- [ ] Spiritual assessment engine  
- [ ] Personalized micro-lessons  
- [ ] Daily devotionals + scripture generator  
- [ ] Progress dashboard  
- [ ] Push notifications  
- [ ] iOS app packaging  
- [ ] Backend analytics + metrics  

---

# **Contributing**

Pull requests are welcome.  
For major changes, open an issue first to discuss the direction or architectural impact.  
AI tools (ChatGPT, Gemini, Copilot) are encouraged for development.

---

# **License**

MIT License — free for personal, ministry, or commercial use.
