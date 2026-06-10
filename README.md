# AI Dungeon Master

An AI-powered fantasy RPG that combines Large Language Models with structured state management, validation, and memory compression to create coherent long-form interactive storytelling.

---

## Overview

Large Language Models are excellent storytellers, but they often struggle to maintain consistency over long conversations. Traditional LLM-based games frequently suffer from:

* Hallucinated inventory items
* Sudden location changes ("teleportation")
* Quest inconsistencies
* Unexplained health changes
* Loss of long-term context

AI Dungeon Master addresses these challenges by treating the LLM as a creative narrator while maintaining game truth through a structured backend architecture.

---

## Key Features

### Structured Storytelling

* LLM-generated fantasy RPG adventures
* Dynamic NPC interactions
* Interactive player choices
* Multi-turn gameplay sessions

### Persistent State Management

* Tracks player health, inventory, quests, and location
* Session persistence across turns
* Server-side state independent of LLM memory

### Validation Layer

The system validates every proposed state change before it becomes part of the game world.

Validation rules include:

* Health bounds enforcement
* Health change verification
* Inventory consistency checks
* Location transition validation
* Quest progression validation
* Output schema enforcement

### Memory Compression

To support long-running adventures:

* Summarizes gameplay every six turns
* Preserves key story events
* Maintains narrative coherence across extended sessions
* Reduces context-window growth

### Structured vs Baseline Comparison

The application includes two gameplay modes:

**Baseline Mode**

* Free-form LLM storytelling
* No state tracking
* No validation
* No memory compression

**Structured Mode**

* State Manager
* Validation Layer
* Memory Summarization
* Persistent world consistency

This allows direct comparison between a raw LLM experience and an augmented AI system.

---

## Architecture

Player Input

↓

Frontend (HTML / JavaScript)

↓

FastAPI Backend

↓

Groq LLM (Llama 3.3 70B)

↓

Validation Layer

↓

State Manager

↓

Persistent Session Storage

↓

Updated Game State + Narrative

The backend validates all LLM-generated state changes before they are applied, preventing common hallucination and consistency issues.

---

## Screenshots

### Home Screen (Structured System)

![Home Screen](screenshots/home1.png)

### Home Screen (Baseline Free-form)

![Structured Gameplay](screenshots/home2.png)

### State Tracking and Validation

![Gameplay](screenshots/play1.png)

![Gameplay](screenshots/play2.png)

### Extended Story Progression

![Gameplay](screenshots/play3.png)

---

## Technologies Used

### Backend

* Python
* FastAPI
* Pydantic
* Uvicorn

### AI

* Groq API
* Llama 3.3 70B
* Prompt Engineering
* Structured JSON Generation

### Frontend

* HTML
* CSS
* JavaScript

### Infrastructure

* Session Persistence
* Validation Logging
* Memory Summarization Pipeline

---

## Results

During evaluation:

* 66 gameplay turns completed
* 2 inconsistencies detected
* 3.0% validation violation rate
* Exceeded project target of under 5% inconsistency rate

The validation layer successfully detected and corrected invalid state transitions while preserving narrative flow.

---

## Running the Project

### Backend

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

### Frontend

```bash
cd frontend
open index.html
```

### Environment Variables

Create a `.env` file in the backend directory:

```env
GROQ_API_KEY=your_api_key
GROQ_MODEL=llama-3.3-70b-versatile
```

---

## Team

* Krish Adya — Frontend Development, UI/UX
* Harry Kakadiya — Backend Development, State Management
* Vansh Singh — Prompt Engineering, Evaluation

---

## Future Improvements

* LLM-as-Judge validation
* Retrieval-Augmented Generation (RAG)
* World knowledge database
* Multiplayer support
* Expanded RPG mechanics

---