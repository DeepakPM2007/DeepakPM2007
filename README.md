<div align="center">

# Deepak PM

**Engineering Student at VSB Engineering College, Karur · AI Systems & Full-Stack Developer**

[![GitHub](https://img.shields.io/badge/GitHub-DeepakPM2007-181717?style=flat-square&logo=github)](https://github.com/DeepakPM2007)
[![Location](https://img.shields.io/badge/Location-Karur%2C%20Tamil%20Nadu%2C%20India-007ACC?style=flat-square)](#)

</div>

I build applied AI/ML pipelines, full-stack web applications, and local-first Progressive Web Apps—focusing on deterministic safety layers around LLMs, retrieval-augmented generation (RAG), computer vision, and interactive browser tools.

---

## Featured Projects

### [Image Restoration Engine (SemiconRestormerSR)](https://github.com/DeepakPM2007/Image-Restoration)
**SEMICON India Hackathon 2026 · Semiconductor Wafer Inspection**
- Restores degraded Scanning Electron Microscope (SEM) wafer images affected by speckle noise, Gaussian noise, and low resolution (2x super-resolution).
- Built a 9.7M-parameter NAFNet-SR architecture in **PyTorch** with 3-phase training (Charbonnier, SSIM, and Sobel edge loss), PSNR-collapse auto-rollback, and 8-fold TTA evaluation.
- Includes a **FastAPI** inference backend and a **Next.js 16 / React 19 / TypeScript** comparison UI (`ImageSlider`, `UploadForm`).

### [CivicShield AI](https://github.com/DeepakPM2007/Civic-shield)
**DeepSprint Hackathon · Civic Issue Reporting & Municipal Routing**
- End-to-end civic complaint platform where citizens upload photos and GPS coordinates of road/infrastructure issues.
- Combines **YOLOv8** local object detection with **Gemini 2.5 Flash** severity scoring, Haversine geospatial routing to Tamil Nadu municipal stations, and **Twilio WhatsApp / Gmail SMTP** alerts.
- Built with **FastAPI**, **SQLite**, and a **Next.js 16 / TypeScript / Leaflet** government dashboard.

### [Banking — Transaction Risk Investigation Assistant](https://github.com/DeepakPM2007/Banking---Transaction-Risk-Investigation-Assistant)
**Track PS06 · Auditable Fraud Screening Workbench**
- Separates deterministic fraud rules (`R1`–`R4` in unit-tested pure Python) from LLM prose generation so the model cannot invent findings or override risk banding.
- Uses **Google Gemini** (`google-genai`) strictly for citation-validated investigation narratives with template fallback, served via **FastAPI**.

### [LitSense AI](https://github.com/DeepakPM2007/Litsense-AI)
**RAG Book Recommendation Engine & Learning Pathway Generator**
- Performs semantic "vibe" book search using **ChromaDB** (`all-MiniLM-L6-v2` embeddings), metadata storage in **PostgreSQL** (SQLAlchemy), and conversational curriculum generation with local **Llama-3.2-3B-Instruct** (4-bit quantization via Hugging Face `transformers` / `bitsandbytes`).
- Includes a **FastAPI** API, custom vanilla JS SPA, and Streamlit frontend.

### [Level Up (`Ai-Habit-Tracker`)](https://github.com/DeepakPM2007/Ai-Habit-Tracker)
**Local-First Habit Tracking Progressive Web App**
- Mobile-first offline-capable **React 19 + TypeScript + Vite** PWA with service worker caching and **Dexie (IndexedDB)** persistence.
- Implements XP/coin progression, an idempotent wallet ledger with a sync mutation queue (`docs/database-schema.sql` for PostgreSQL), and a Web Worker AI streak-protection planner outputting strict JSON schedule adjustments.

### [IndusMind AI (`IndustrialBrain`)](https://github.com/DeepakPM2007/IndustrialBrain)
**Radeon Hackathon 2026 · Industrial Asset Intelligence & RCA Copilot**
- Unifies maintenance records, inspection reports, and safety procedures into a local-first RAG and root-cause analysis workspace (submitted in `Radeon-hackathon-2026-07` under `Track2_Deepak_IndustrialBrain`; forked team repo).
- Multi-service stack: **React 19 + TypeScript + Vite**, **Java 21 + Spring Boot 3.5 + JWT + PostgreSQL/H2**, and **Python FastAPI + ChromaDB + 4-bit LoRA LLaMA-3**.

---

## More Public Repositories

| Repository | What It Is | Core Stack |
|---|---|---|
| [GameLife (`ARISE`)](https://github.com/DeepakPM2007/GameLife) | Gamified life-leveling & focus-timer PWA with quest board, study tracker, and streak penalties | Vanilla JS, Service Worker, `localStorage` |
| [Civic-Pulse CRM](https://github.com/DeepakPM2007/civic-pulse-crm) | Public grievance CRM with custom PyTorch urgency classifier (`deep_civic.py`) and analytics UI | Python, FastAPI, PyTorch, PostgreSQL, Chart.js |
| [Johar Trails](https://github.com/DeepakPM2007/johar-trails) | Zero-commission eco & cultural tourism platform for Jharkhand deployed via GitHub Pages | React 19, Vite, Tailwind CSS v4, HashRouter |
| [Web-Based Quiz Generator](https://github.com/DeepakPM2007/Web-Based-Quiz-Generator) | Real-time quiz & AI question generator with WebSocket rooms and Docker/Render deployment | React 19, STOMP/SockJS, Spring Boot, Docker |
| [Automated Attendance System](https://github.com/DeepakPM2007/AUTOMATED-ATTENDENC) | Real-time teacher/student classroom attendance via expiring 6-digit PINs | Node.js, Express 5, MongoDB, Socket.io, JWT |
| [Hiver Support Agent Eval](https://github.com/DeepakPM2007/Hiver-repo) | Customer support routing agent and reproducible 150-example evaluation harness | Python, OpenAI SDK, scikit-learn, pandas |
| [E-Voting System](https://github.com/DeepakPM2007/E-Voting_System) | Forked two-machine voting simulator and REST backend | Java 17+, Spring Boot 3.3, PostgreSQL, Swing |
| [Sudoku Solver](https://github.com/DeepakPM2007/Sudoku-solver) | Interactive CLI backtracking solver supporting custom puzzles and all-solution search | Python, NumPy |

---

## Technical Stack

- **Languages:** Python, TypeScript, JavaScript, Java, SQL
- **AI / ML & Retrieval:** PyTorch, Hugging Face (`transformers`, `peft`, `bitsandbytes`), YOLOv8, SentenceTransformers, ChromaDB, Google Gemini API, OpenAI API, scikit-learn
- **Backend & Data:** FastAPI, Spring Boot, Node.js / Express, Socket.io, PostgreSQL, MongoDB, SQLite, IndexedDB (Dexie)
- **Frontend & Tooling:** Next.js, React, Vite, Tailwind CSS, Progressive Web Apps (Service Workers), Three.js, Docker, GitHub Actions
