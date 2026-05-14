<!-- ========================================================= -->
<!--                    SKILLFORGE AI                          -->
<!-- ========================================================= -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1026,50:1B2A49,100:3A86FF&height=240&section=header&text=SkillForge%20AI&fontSize=44&fontColor=ffffff&animation=fadeIn&fontAlignY=38"/>

<br/>

<img src="https://cdn-icons-png.flaticon.com/512/2103/2103832.png" width="130" alt="SkillForge AI Logo">

<h1>🧠 SkillForge — Skill Gap Analyzer</h1>

<p><strong>Next-Generation AI Career & Skill Progression Ecosystem</strong></p>

<p>
  <a href="https://nextjs.org/">
    <img src="https://img.shields.io/badge/Frontend-Next.js-black?style=for-the-badge&logo=next.js&logoColor=white" />
  </a>

  <a href="https://fastapi.tiangolo.com/">
    <img src="https://img.shields.io/badge/Backend-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  </a>

  <a href="https://groq.com/">
    <img src="https://img.shields.io/badge/AI_Engine-Groq_Llama_3.3-f55036?style=for-the-badge" />
  </a>

  <a href="https://firebase.google.com/">
    <img src="https://img.shields.io/badge/Auth-Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=white" />
  </a>

  <a href="https://www.netlify.com/">
    <img src="https://img.shields.io/badge/Deployment-Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white" />
  </a>
</p>

<br/>

### 🌐 Live Demo  
https://skill-gap-analyze.netlify.app/

> **Bridge the gap between where you are and where you want to be — powered by AI.**

</div>

---

# 📚 Table of Contents

1. Project Overview  
2. Core Features  
3. AI-Powered Learning Ecosystem  
4. System Architecture  
5. User Journey Flow  
6. Technical Stack  
7. Project Structure  
8. Security Posture  
9. Installation & Local Setup  
10. API Endpoints  
11. Deployment  
12. Contribution Guide  
13. Disclaimer  
14. Author & License  

---

# 1. 🚀 Project Overview

SkillForge AI is an end-to-end AI-powered career progression ecosystem designed to help developers, students, and professionals identify skill gaps and generate personalized learning roadmaps.

The platform combines:

- AI-driven gap analysis
- Dynamic roadmap generation
- Real-time progress tracking
- YouTube resource aggregation
- Secure authentication
- Career intelligence analytics

SkillForge transforms scattered learning into a structured and optimized growth journey.

---

# 2. 🌟 Core Features

## 2.1 AI Skill Gap Analyzer

- Analyze current skills
- Compare against target job roles
- Identify missing technologies
- Detect theoretical knowledge gaps
- Generate personalized recommendations

---

## 2.2 AI Roadmap Generator

- Step-by-step learning paths
- Weekly progression modules
- Topic dependency mapping
- Smart learning prioritization
- Adaptive roadmap restructuring

---

## 2.3 Resource Recommendation Engine

- YouTube API integration
- Curated educational content
- Topic-based learning resources
- Updated and relevant tutorials
- In-app learning support

---

## 2.4 Analytics Dashboard

- Completion tracking
- Progress visualization
- Learning statistics
- Remaining skill analysis
- Personalized insights

---

## 2.5 Authentication System

- Firebase Authentication
- Google OAuth
- GitHub OAuth
- Session persistence
- Secure cloud synchronization

---

# 3. 🧠 AI-Powered Learning Ecosystem

## 3.1 Intelligent Career Mapping

The AI engine analyzes:

- Current technical stack
- Experience level
- Career goals
- Industry expectations
- Market demand trends

and converts them into a fully personalized curriculum.

---

## 3.2 Dynamic Curriculum Generation

The platform generates:

1. Learning priorities
2. Recommended technologies
3. Weekly study plans
4. Estimated completion timelines
5. Practical project suggestions

---

## 3.3 Smart Educational Resource Aggregation

Integrated YouTube APIs automatically fetch:

- Best tutorials
- Crash courses
- Project-based learning videos
- Interview preparation resources

for every roadmap topic.

---

# 4. 🏗️ System Architecture

```mermaid
flowchart LR
    A[User Browser] --> B[Next.js Frontend]
    B --> C[FastAPI Backend]
    C --> D[Groq AI Engine]
    C --> E[YouTube API]
    C --> F[Firebase Authentication]
    C --> G[Firestore Database]
```

---

# 5. 🔄 User Journey Flow

## 5.1 High-Level User Flow

```mermaid
flowchart TD
    A[User Login] --> B[Skill Input]
    B --> C[Target Role Selection]
    C --> D[AI Skill Analysis]
    D --> E[Roadmap Generation]
    E --> F[Dashboard Tracking]
```

---

## 5.2 AI Roadmap Flow

```mermaid
flowchart TD
    A[Current Skills] --> B[AI Processing]
    B --> C[Gap Detection]
    C --> D[Priority Mapping]
    D --> E[Roadmap Generation]
    E --> F[Learning Resources]
```

---

# 6. ⚙️ Technical Stack

## Frontend

- Next.js
- React
- Tailwind CSS
- TypeScript

---

## Backend

- FastAPI
- Python
- Groq API
- REST Architecture

---

## Database & Authentication

- Firebase Authentication
- Firestore Database

---

## Deployment

- Netlify
- Render

---

# 7. 📁 Project Structure

```bash
skill-gap-analyzer/
│
├── frontend/                      # Next.js application
│   ├── src/
│   │   ├── app/                   # App router pages
│   │   │   ├── layout.tsx         # Root layout
│   │   │   ├── page.tsx           # Landing page
│   │   │   ├── globals.css        # Global styles
│   │   │   ├── login/             # Login page
│   │   │   ├── skill-input/       # Skill input page
│   │   │   ├── dashboard/         # Dashboard page
│   │   │   └── roadmap/           # Roadmap page
│   │   ├── components/            # Reusable UI components
│   │   │   ├── AnalysisResults.tsx
│   │   │   ├── AuthGuard.tsx
│   │   │   ├── LearningTimeline.tsx
│   │   │   ├── ProgressChart.tsx
│   │   │   ├── RoadmapSteps.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   ├── SkillForm.tsx
│   │   │   ├── SkillGapCards.tsx
│   │   │   └── YoutubeResourceList.tsx
│   │   ├── context/               # React Context providers
│   │   │   └── AuthContext.tsx
│   │   ├── data/                  # Mock/fallback data
│   │   │   └── mockData.ts
│   │   └── lib/                   # Firebase config & utilities
│   │       └── firebase.ts
│   ├── public/                    # Static assets
│   ├── netlify.toml               # Netlify deployment config
│   ├── next.config.ts             # Next.js configuration
│   ├── package.json
│   ├── tsconfig.json
│   ├── postcss.config.mjs
│   ├── eslint.config.mjs
│   └── .env.example               # Environment template
│
├── backend/                       # FastAPI application
│   ├── main.py                    # Entry point & route registration
│   ├── models/
│   │   ├── __init__.py
│   │   └── schemas.py             # Pydantic request/response models
│   ├── routes/
│   │   ├── __init__.py
│   │   ├── analysis.py            # AI gap analysis endpoints
│   │   ├── dashboard.py           # Dashboard data endpoints
│   │   ├── jobs.py                # Job roles endpoint
│   │   ├── resources.py           # YouTube resource endpoints
│   │   └── roadmap.py             # Roadmap generation endpoint
│   ├── services/
│   │   ├── __init__.py
│   │   ├── ai_service.py          # Groq AI integration
│   │   ├── skill_service.py       # Skill processing logic
│   │   └── youtube_service.py     # YouTube API integration
│   ├── data/
│   │   └── jobs.json              # Job roles reference data
│   ├── requirements.txt           # Python dependencies
│   └── .env.example               # Environment template
│
├── .gitignore
└── README.md
```

---

# 8. 🔒 Security Posture

- 🔐 HTTPS-secured APIs
- 🛡️ Firebase OAuth authentication
- 🔒 Firestore security rules
- ✅ Protected routes
- ☁️ Secure cloud synchronization
- 🚫 No raw password storage

---

# 9. ⚡ Installation & Local Setup

## Prerequisites

| Requirement | Version |
|---|---|
| Node.js | v18.0.0 or higher |
| Python | v3.9+ |
| npm / yarn | Latest stable |

---

## Clone Repository

```bash
git clone https://github.com/Iqra-Fatima-07/SkillForge.git
cd SkillForge
```

---

## Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on:

```bash
http://localhost:3000
```

---

## Backend Setup

```bash
cd backend

pip install -r requirements.txt

uvicorn main:app --reload
```

Backend runs on:

```bash
http://localhost:8000
```

---

## Environment Variables

### Backend `.env`

```env
GROQ_API_KEY=your_key
YOUTUBE_API_KEY=your_key
```

---

### Frontend `.env.local`

```env
NEXT_PUBLIC_FIREBASE_API_KEY=your_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_domain
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project
NEXT_PUBLIC_BACKEND_URL=http://localhost:8000
```

---

# 10. 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | /analyze-skills | AI gap analysis |
| POST | /roadmap | Generate roadmap |
| GET | /dashboard | Dashboard analytics |
| GET | /youtube-resources | Fetch learning resources |

---

# 11. 🚀 Deployment

## Frontend Deployment

- Netlify

---

## Backend Deployment

- Render

---

## Authentication & Database

- Firebase

---

# 12. 🤝 Contribution Guide

## Commit Structure

```bash
type(scope): short description
```

Examples:

```bash
feat(ai): add roadmap optimization
fix(auth): resolve login persistence issue
docs(readme): improve documentation
```

---

## Branch Naming Convention

```bash
feature/roadmap-engine
feature/dashboard-ui
fix/firebase-auth
refactor/backend-cleanup
```

---

## Pull Request Format

- Description of changes
- Screenshots if UI changes
- Testing instructions
- Related issue references

---

# 13. ⚠️ Disclaimer

SkillForge AI provides educational and career guidance assistance only.

Generated roadmaps and recommendations are AI-assisted suggestions and should be combined with practical industry experience and mentorship.

---

# 14. 👨‍💻 Author & License

## Author

Iqra Fatima  
AI Engineer | Full-Stack Developer | AI Systems Builder

GitHub Profile:  
https://github.com/Iqra-Fatima-07

Project Repository:  
https://github.com/Iqra-Fatima-07/SkillForge

---

## License

This project is licensed under the MIT License.

Copyright (c) 2026 Iqra Fatima

Permission is hereby granted, free of charge, to any person obtaining a copy  
of this software and associated documentation files (the "Software"), to deal  
in the Software without restriction.

The Software is provided "AS IS", without warranty of any kind.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:3A86FF,50:1B2A49,100:0B1026&height=140&section=footer"/>

<br/>

### ⭐ If you found SkillForge useful, consider starring the repository!

</div>
