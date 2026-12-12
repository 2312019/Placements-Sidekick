# AI Placement Preparation Sidekick (Vlinder AI Agent Hackathon — Track 2)

An adaptive, memory-grounded personal placement preparation assistant built with **FastAPI**, **SQLite**, **Chart.js**, **HTML5/CSS3/Vanilla JS**, and **Google Gemini API** (with a clearly labeled **Mock AI Mode** when no API key is configured).

---

## Key Capabilities
1. **AI-Guided Onboarding (No Assumptions)**: Detects missing details (degree, career goal, target companies, skills, struggling topics, explanation style) and asks follow-up questions before generating the baseline plan.
2. **7-Step AI Agent Workflow** (`backend/agent/orchestrator.py`):
   1. Understand the user's request
   2. Retrieve relevant long-term memories from SQLite
   3. Identify the student's current goal
   4. Decide which backend tool(s) are required
   5. Execute modular tools (`generate_study_plan`, `generate_quiz`, `analyze_performance`, `identify_weak_topics`, `track_progress`, `process_feedback`)
   6. Save results, logs, and new memories
   7. Generate a personalized, preference-adapted response
3. **Long-Term SQLite Memory System (11 Tables)**: Persists profiles, preferences, sessions, conversations, quiz scores, weak topics, study plans/tasks, feedback, `agent_memory`, and `tool_execution_logs`.
4. **Feedback Loop**: Session feedback directly updates `student_preferences` and `agent_memory`, visibly changing explanations and study plans in subsequent sessions.
5. **Session 1 vs Session 5 Demonstration**: Pre-built synthetic scenario ("Aarav Sharma") proving how the agent evolves from a generic Session 1 beginner plan to a Session 5 plan and SQL Joins drill shaped by quiz performance and feedback.
6. **Safety & Control**: API keys loaded via `.env`, Pydantic input validation, `X-Student-Id` student memory isolation, and confirmation-phrase protection for destructive database actions.

---

## Project Structure
```text
Vinder/
├── backend/
│   ├── agent/
│   │   ├── orchestrator.py      # 7-step PlacementAgent workflow
│   │   └── tools.py             # 6 modular tools + tool_execution_logs
│   ├── database/
│   │   ├── schema.sql           # 11 SQLite tables with FKs & indexes
│   │   ├── db.py                # Connection & context manager
│   │   └── init_db.py           # CLI DB initialization & demo seeding
│   ├── models/
│   │   └── schemas.py           # Pydantic request validation
│   ├── routes/
│   │   ├── security.py          # Student isolation guard
│   │   ├── students.py          # Onboarding, profile, safe reset
│   │   ├── mentor.py            # Sessions & AI mentor chat
│   │   ├── planner.py           # Study plans & task toggling
│   │   ├── practice.py          # Aptitude, Technical & Interview practice
│   │   ├── feedback.py          # Feedback & preference updates
│   │   └── dashboard.py         # Progress, history, logs & Session 1 vs 5 demo
│   ├── services/
│   │   ├── llm_service.py       # Pluggable LLM layer (Gemini + Mock AI Mode)
│   │   ├── memory_service.py    # Ranked long-term memory retrieval
│   │   ├── question_bank.py     # Aptitude, Technical & Interview questions
│   │   └── demo_service.py      # Synthetic Session 1-5 seeder & comparison
│   ├── config.py
│   └── main.py                  # FastAPI entry point
├── frontend/
│   ├── index.html               # 9-view SaaS dashboard
│   ├── css/styles.css           # White & light-blue responsive theme
│   └── js/
│       ├── api.js               # REST client with X-Student-Id isolation
│       ├── charts.js            # Chart.js progress visualizations
│       ├── demo.js              # Session 1 vs Session 5 comparison renderer
│       └── app.js               # SPA state & interactions
├── tests/                       # Pytest unit & end-to-end tests
├── docs/API.md                  # REST API reference
├── requirements.txt
└── .env.example
```

---

## Setup & Execution

### 1. Create Virtual Environment & Install Dependencies
```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. Configure Environment Variables
```bash
copy .env.example .env
```
- To use **Google Gemini**, set `GEMINI_API_KEY=your_key_here` in `.env`.
- Leave `GEMINI_API_KEY=` empty to run in **Mock AI Mode** (clearly labeled in the UI and responses).

### 3. Initialize Database & Seed Session 1–5 Demo (Optional — also auto-seeds on first boot)
```bash
python -m backend.database.init_db --seed-demo
```

### 4. Start the Application
```bash
uvicorn backend.main:app --reload --host 127.0.0.1 --port 8000
```
Open `http://127.0.0.1:8000` in your browser. FastAPI Swagger docs are at `http://127.0.0.1:8000/docs`.

### 5. Run Automated Tests
```bash
pytest -v
```

"# Placement-Sidekick" 
"# Placements-Sidekick" 
