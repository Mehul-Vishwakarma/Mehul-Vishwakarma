# Mehul Vishwakarma

**Software Developer · Backend Engineer · AI/ML Engineer**

B.Tech in Computer Science and Engineering (AI & ML) at Shri Ram Institute of Technology, Jabalpur (2023–2027) · CGPA 8.65/10

I build backend systems, REST APIs, full-stack applications and applied AI/ML products. I care about the boundary between a language model and the code that makes decisions: models can explain, but deterministic code should own the logic that matters.

> **"LLMs propose; code decides."**

[Portfolio](https://mehulvishwakarma.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/mehulvishwakarma/) · [Email](mailto:mehulvinodv@gmail.com) · [Resume](https://mehulvishwakarma.vercel.app/resume.pdf)

---

## What I work on

- **Backend engineering** - REST APIs with Express/TypeScript and FastAPI, JWT authentication, request validation, relational schemas in PostgreSQL, MySQL and SQLite.
- **Applied AI/ML** - Scikit-learn pipelines from preprocessing and evaluation to a usable interface.
- **Full-stack applications** - React and Next.js front ends over typed APIs, with the data model designed first.
- **Generative AI** - Gemini and local LLM features with structured outputs and retrieved context, kept separate from deterministic logic.

## Core stack

| Area | Technologies |
|---|---|
| Languages | Python, Java, JavaScript, TypeScript, SQL |
| Backend & databases | FastAPI, Express.js, REST APIs, JWT authentication, PostgreSQL, MySQL, SQLite, Prisma |
| AI/ML & GenAI | Scikit-learn, Pandas, NumPy, Generative AI (Gemini), RAG, Ollama, MediaPipe |
| Frontend | React, Next.js, HTML, CSS, Tailwind CSS, Vite |
| Tools & testing | Git, GitHub, Docker, Vitest, Pytest, Streamlit, Vercel |

---

## Featured projects

### PathFinder - Adaptive Learning Path Recommender

[Repository](https://github.com/Mehul-Vishwakarma/PathFinder) · [Live Demo](https://path-finder-zeta-blond.vercel.app/) · `Live Demo`

React 18, TypeScript, Express, Vite, JWT, bcrypt, Vitest, Supertest, Gemini API

- Deterministic engine ranks skill gaps by gap × importance, resolves prerequisite readiness (ready/blocked), orders a phased roadmap and recalculates it after each assessment; mastery blends as `round(0.3 × previous + 0.7 × score, 2)`.
- Current catalog: 5 careers, 15 skills, 25 career-skill requirements and 13 prerequisite edges (11 hard, 2 soft), served by 9 Express route modules.
- JWT auth with bcrypt hashing and 33 Vitest/Supertest test cases across 4 suites. Gemini 2.5 Flash explains decisions and falls back to a deterministic tutor when unavailable.
- Learner state is in memory by design: accounts and progress reset when the server restarts.

```mermaid
flowchart LR
    A["Learner UI<br/>React 18 + Vite"] --> B["Express API<br/>TypeScript + JWT"]
    B --> C["Deterministic path engine<br/>gaps · readiness · ordering"]
    C --> D["Seed catalog<br/>5 careers · 15 skills · 13 edges"]
    B --> E["Gemini 2.5 Flash<br/>explain only"]
    E --> A
    C --> A
```

### Local YouTube Transcript RAG

[Repository](https://github.com/Mehul-Vishwakarma/Local-YouTube-Transcript-RAG) · `Open Source`

Python, Ollama (`nomic-embed-text`, `phi3:mini`), pytest

- Local-first RAG over YouTube course transcripts: sentence-aware chunks (1,200 characters, 2-sentence overlap) embedded with Ollama and searched with hybrid semantic + keyword scoring.
- Threshold-gated generation: if no chunk clears the relevance floor, the tool declines instead of answering. Every answer cites the source video, video ID and chunk ID.
- No paid API, cloud database or transcript upload; works with English and Hindi transcripts.

### Smart Irrigation System

[Repository](https://github.com/Mehul-Vishwakarma/smart-irrigation-mv) · `Open Source` · Built at the Edunet Foundation × AICTE × Shell India internship

Python, Scikit-learn, Pandas, NumPy, Streamlit

- Multi-output Random Forest classifier over 20 environmental sensor features predicting irrigation need for 3 parcels (2,000-row dataset, MinMax scaling, 80/20 split).
- Held-out test accuracy: **86.75% / 90.75% / 88.00%** per parcel (88.50% average), **70.75%** exact match across all three.
- Streamlit dashboard for sensor input, zone predictions and irrigation status.

### FitRep - Computer-Vision Fitness Tracker

[Repository](https://github.com/Mehul-Vishwakarma/FitRep-AI-Fitness-Tracker) · [Prototype Demo](https://fit-rep-ai-fitness-tracker.vercel.app/) · `Prototype`

Next.js, TypeScript, MediaPipe Tasks Vision, Prisma, PostgreSQL, Tailwind CSS

- In-browser pose estimation over webcam frames: landmark detection, joint-angle math and skeleton rendering. Video never leaves the device.
- Rep-counting state machine with set tracking, range-of-motion form scoring and posture feedback; workout history persists through Prisma/PostgreSQL API routes.

### HealthAI Guardian - AI Health Assistant Prototype

[Repository](https://github.com/Mehul-Vishwakarma/HealthAI-Guardian--void-hacks7.0) · [Live Demo](https://healthguardianai-two.vercel.app/) · `Prototype`

React, TypeScript, Vite, Tailwind CSS, Gemini 2.5 Flash

- Gemini 2.5 Flash chat with voice input and text-to-speech output, backed by a deterministic emergency-keyword filter that short-circuits the conversation before any model call.
- Built at VOID Hacks 7.0 (SVVV Indore). Clinical screens (vitals, MRI, face analysis, risk scores) are simulated demo features, not trained medical models; the app carries non-diagnostic disclaimers and demo-only auth.

### FRA Atlas - Forest Rights Act Claims Dashboard

[Live Demo](https://fra-prototype-25108.vercel.app) · `Prototype` · Private repository

Next.js 15, TypeScript, React 19, Leaflet, Tailwind CSS

- Real Leaflet map with OSM/Esri tiles and claim polygons over a static JSON dataset (6 claims, 6 villages, 3 appeals).
- Document upload/OCR, eligibility checks and sign-in are simulated prototype flows; the Prisma schema is not wired into the app. No trained model or persisted accounts in the current build.

---

## Experience

**AI & Green Skills Intern** - Edunet Foundation, AICTE & Shell India · Jul 2025 – Aug 2025
- Trained and evaluated a multi-output irrigation classifier on a 2,000-row sensor dataset and shipped a Streamlit dashboard for zone-level decisions.

**GDG SRIT - Volunteer** · 2024 – present
- Support AI and cybersecurity workshops, peer-learning sessions and technical activities.

## Achievements

- **VOID Hacks 7.0** - National Hackathon Finalist, Top 15 of 250+ teams (2025)
- **NexGen Hack Ghaziabad 2025** - National Hackathon Finalist, Top 30 of 400+ teams

## Education and certifications

**B.Tech in Computer Science and Engineering (AI & ML)** - Shri Ram Institute of Technology, Jabalpur · 2023–2027 · **CGPA 8.65/10** (through 5th semester)

**Class XII (PCM)** - Central Academy Higher Secondary School, Shahdol · 2023 · **91.8%**

Certifications: IBM AI Fundamentals · Cisco CyberOps Associate · Python Essentials 1 · Junior Cybersecurity Analyst · Cybersecurity Essentials · Deloitte Australia Data Analytics Job Simulation (Forage)

---

## GitHub activity

<p>
  <img src="https://github-readme-stats.vercel.app/api?username=Mehul-Vishwakarma&show_icons=true&hide_border=true&hide=issues,contribs&count_private=true&include_all_commits=true&title_color=2DD4A7&icon_color=2DD4A7&text_color=E6EAF2&bg_color=0B0E14" height="165" alt="GitHub stats for Mehul Vishwakarma" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Mehul-Vishwakarma&layout=compact&hide_border=true&title_color=2DD4A7&text_color=E6EAF2&bg_color=0B0E14" height="165" alt="Top languages used by Mehul Vishwakarma" />
</p>

## Contact

- Portfolio: [mehulvishwakarma.vercel.app](https://mehulvishwakarma.vercel.app/)
- LinkedIn: [in/mehulvishwakarma](https://www.linkedin.com/in/mehulvishwakarma/)
- Email: [mehulvinodv@gmail.com](mailto:mehulvinodv@gmail.com)
- Resume: [PDF](https://mehulvishwakarma.vercel.app/resume.pdf)

Open to software engineering internships and 2027 new-grad roles across backend, full-stack and applied AI/ML.
