# SWE4206 Group 3 — AI Exam Assistant

An AI-powered exam assistant for university students, built with the
[GRAFT-1B-Agentic](https://huggingface.co/SmallAICreator/GRAFT-1B-Agentic)
open-source language model (~1B parameters, Apache 2.0).

## What it does

- **Exam lookup** — find the date, time and venue for a course exam
- **Study tips** — get AI-generated preparation and revision tips per topic
- **Study plan** — get a day-by-day study schedule up to the exam date

## Repository structure

| Folder | Contents |
|---|---|
| `backend/` | Node.js / Express API — see `backend/API.md` |
| `ai/` | Model setup, smoke test — see `ai/README.md` |
| `frontend/` | Web chat interface (in progress) |
| `exam_assistant.sql` | PostgreSQL schema |

## Quick start

### 1 — Set up the model

See **[ai/README.md](ai/README.md)** for how to download GRAFT-1B-Agentic and
start the local model server.

### 2 — Start the backend

```bash
cd backend
npm install
npm start        # http://localhost:3000
```

### 3 — Run backend tests (no model needed)

```bash
cd backend
npm test
```

### 4 — Verify the model

```bash
node ai/smoke-test.js
```

## Model

| | |
|---|---|
| Name | GRAFT-1B-Agentic |
| Parameters | ~1 billion |
| Licence | Apache 2.0 |
| Source | <https://huggingface.co/SmallAICreator/GRAFT-1B-Agentic> |

## Team

| Role | Members |
|---|---|
| Project Manager | Usman Masud |
| Product Analyst | Rukayya Faruk |
| AI / ML | Abdulhafiz Bello, Adamu Adamu, Joshua Amobi Agu |
| Backend / API | Stephen Tat, Auwalu Muhammad Izziddin, Umar Auwal Saminu |
| Frontend | Mubaraq Ibrahim, Imran Baba, Abubakar Muhammad Shehu |
| QA / DevOps | Ridwan Dolapo, Yasir Isiaka Sallau, Abdussalam Muhammad Hassan |
