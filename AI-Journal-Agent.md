# Welcome to the AI-Journal-Agent Wiki!

## 🔧 Tech Stack

### Frontend (User Interface)

#### Mobile App:
- **React Native + Expo**:  
  Provides cross-platform development for both iOS and Android, enabling you to quickly prototype and deploy a native-like experience.

#### Optional Web Dashboard:
- **React.js + Tailwind CSS**:  
  A modern web interface for users to review their journal entries, set preferences, and view analytics.

### Backend (APIs & Logic)

- **Node.js + Express.js**:  
  Responsibilities:  
  - Handle core API endpoints.  
  - Manage scheduling (using libraries like `node-cron` or `Agenda.js`).  
  - Trigger Twilio calls.  
  - Manage user authentication and other API logic.  
  - Act as the orchestrator by forwarding AI/NLP tasks to the Python service.

- **Python (FastAPI or Flask)**:  
  Responsibilities:  
  - Process AI/NLP tasks such as generating journaling prompts, summarizing speech-to-text outputs, and sentiment analysis.  
  - Interact with external APIs like OpenAI GPT.

- **Firebase Functions (Optional)**:  
  Use Cases:  
  - Handle lightweight background tasks (e.g., sending notifications, logging, or real-time data syncing).

### Voice & Telephony

- **Twilio**:  
  - Schedule and initiate voice calls.  
  - Record conversations.  
  - Deliver interactive voice response (IVR) prompts to guide the journaling session.

- **Optional Voice SDK**:  
  - **Agora.io**:  
    For real-time voice interactions if you plan to add more interactive features later.

### Speech-to-Text (Transcription)

- **Google Cloud Speech-to-Text**:  
  Offers high accuracy, particularly for phone call quality audio.

- **Whisper API (by OpenAI)**:  
  An alternative known for robust transcription quality and privacy.

### AI & NLP

- **OpenAI GPT (via API)**:  
  - Generate journaling prompts.  
  - Process and analyze user responses.

- **Optional**:  
  - **LangChain or RAG Stack**:  
    For advanced, personalized conversational flows as your project scales.

### Database

#### Primary Options:
1. **PostgreSQL**:  
   Structured, relational database to store user profiles, journal entries, metadata, etc.  
2. **Firebase Firestore**:  
   Good for real-time syncing if you prefer a NoSQL document store.

### Authentication & User Management

- **Firebase Auth**:  
  Easily integrates with social logins (Google, Apple, etc.) and secures user access.

### Cloud & DevOps

#### Hosting/Deployment:
- **Frontend**: Vercel or Netlify.  
- **Backend**: Heroku, Railway, or Render.  
- **Scalability**: AWS, GCP, or Azure if you need more enterprise-level resources.

#### Containerization:
- **Dockerize** both Node.js and Python services to simplify deployment and scaling.

---

## 🏗 Proposed Project Structure

Here’s a folder structure to illustrate how the different components of your application could be organized:

```plaintext
ai-journal-agent/
├── backend/
│   ├── node-service/                  # Node.js + Express APIs
│   │   ├── src/
│   │   │   ├── controllers/           # API endpoint logic
│   │   │   ├── routes/                # Express routes
│   │   │   ├── services/              # Scheduling, Twilio integration, etc.
│   │   │   ├── utils/                 # Helpers & middleware
│   │   │   └── app.js                 # Express app entry point
│   │   ├── config/                    # Environment variables & configuration files
│   │   ├── tests/                     # Node service tests
│   │   └── package.json
│   │
│   ├── ai-service/                    # Python microservice for AI/NLP tasks
│   │   ├── app/                       # FastAPI or Flask application code
│   │   │   ├── endpoints/             # Endpoints like /analyze-journal
│   │   │   ├── models/                # Data models for requests/responses
│   │   │   ├── services/              # Integration with OpenAI GPT, sentiment analysis, etc.
│   │   │   └── main.py                # Entry point for the AI service
│   │   ├── config/                    # Python configurations
│   │   ├── tests/                     # Python service tests
│   │   └── requirements.txt
│   │
│   ├── firebase-functions/            # Optional: Serverless functions for lightweight tasks
│   │   ├── functions/
│   │   │   └── index.js               # Firebase Functions code
│   │   └── package.json
│   │
│   └── docker-compose.yml             # To run multiple backend services together locally
│
├── mobile/                            # React Native + Expo mobile app
│   ├── src/
│   │   ├── components/                # Reusable UI components
│   │   ├── screens/                   # App screens (Journal, Settings, etc.)
│   │   ├── navigation/                # Navigation configuration
│   │   └── App.js                     # Main entry point
│   ├── assets/                        # Images, icons, etc.
│   ├── app.json
│   └── package.json
│
├── web-dashboard/                     # Optional React.js web dashboard
│   ├── public/
│   ├── src/
│   │   ├── components/                # Dashboard components (Calendar, Entry List)
│   │   ├── pages/                     # Different pages of the dashboard
│   │   ├── styles/                    # Tailwind CSS configuration
│   │   └── index.js                   # Dashboard entry point
│   ├── package.json
│   └── tailwind.config.js
│
├── database/                          # Database schema and migration scripts
│   └── migrations/
│
├── docs/                              # Project documentation, API docs, design docs, etc.
│
└── README.md                          # Project overview and setup instructions
```

# 📌 Project Flow Recap
### Mobile/Web Frontend:
Users schedule a journaling session and set preferences via the mobile app or dashboard.
### Backend Orchestration (Node.js + Express):
Receives schedule info, triggers Twilio calls, and handles API requests.
Forwards transcription text to the Python AI service for processing.
### AI/NLP Microservice (Python):
Processes user input (speech-to-text converted content) using AI (OpenAI GPT).
Returns a structured journal entry and analysis.
### Data Persistence:
Journal entries are stored in PostgreSQL or Firebase Firestore.
### Notifications & Real-Time Updates:
Optional Firebase Functions for push notifications or syncing.
###  User Access:
Users review their entries on the mobile app and/or web dashboard.