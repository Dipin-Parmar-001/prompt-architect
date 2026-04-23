# 🏗️ Prompt Architect

Prompt Architect is a multi-agent AI pipeline that classifies, builds, evaluates, and optimizes prompts for Large Language Models (LLMs).

It is built using **LangGraph**, **FastAPI**, and **Mistral AI**, and leverages a Retrieval-Augmented Generation (RAG) system grounded in prompt engineering research papers to generate high-quality, production-ready prompts. The system includes a real-time frontend powered by Server-Sent Events (SSE).

---

## ✨ Features

### 🔹 Multi-Agent Architecture
- Specialized agents handle different stages:
  - **Classifier**
  - **Coder**
  - **Thinker**
  - **Imager**
  - **Auditor**
- Built using LangGraph for structured workflow orchestration

### 🔹 RAG-Powered Knowledge Base
- Uses **ChromaDB** as a local vector store
- Embeds prompt engineering research papers
- Ensures outputs are grounded in proven techniques

### 🔹 Real-Time Streaming (SSE)
- Streams agent execution and reasoning to the frontend
- Improves transparency and UX

### 🔹 Human-in-the-Loop
- Supports dynamic interruption in pipeline
- Collects user input via MCQ nodes before final generation

---

## 📂 Project Structure

```
prompt-architect/
│
├── agents.py               # Mistral AI agents + system prompts
├── create_api.py           # FastAPI backend (SSE + CORS)
├── index.html              # Frontend (HTML/CSS/JS)
├── new_pipline.py          # LangGraph pipeline + memory logic
├── nodes.py                # Graph nodes + execution logic
├── requirements.txt        # Dependencies
├── research_paper_1.pdf    # Prompt engineering paper
├── research_paper_2.pdf    # Advanced prompting paper
├── research_paper_rag.py   # PDF ingestion + embedding script
├── research_rag/           # ChromaDB vector store
└── test.py                 # Local testing script
```

---

## 🛠️ Tech Stack

### Backend
- Python
- FastAPI
- LangGraph
- LangChain

### AI & Embeddings
- Mistral AI (`magistral-small-2509`)
- MistralAIEmbeddings

### Database
- ChromaDB (Local Vector Store)

### Frontend
- HTML
- CSS
- JavaScript

---

## 🚀 Local Installation & Setup

### 1. Clone Repository
```bash
git clone https://github.com/Dipin-Parmar-001/prompt-architect.git
cd prompt-architect
```

### 2. Create Virtual Environment (Recommended)
```bash
python -m venv venv
```

Activate environment:
- **Windows**
```bash
venv\Scripts\activate
```
- **Mac/Linux**
```bash
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory:

```env
MISTRAL_API_KEY=your_mistral_api_key_here
```

> The `research_rag/` folder is already included with pre-embedded data.  
> You only need to run `research_paper_rag.py` if adding new PDFs.

---

### 5. Run Backend Server
```bash
uvicorn create_api:api --host 0.0.0.0 --port 8000 --reload
```

### 6. Launch Frontend
- Open `index.html` in your browser
- Set API base URL to:
```
http://localhost:8000
```

---

## ☁️ Deployment Architecture

### 🔹 Backend (Render / Railway / VPS)
- Build Command:
```bash
pip install -r requirements.txt
```
- Start Command:
```bash
uvicorn create_api:api --host 0.0.0.0 --port $PORT
```
- Add environment variable:
```
MISTRAL_API_KEY
```

### 🔹 Frontend (Netlify / Vercel)
- Deploy `index.html` as a static site
- Update API URL to production backend endpoint

---

## ⚙️ How It Works (High-Level Flow)

1. User submits prompt request  
2. Classifier agent determines task type  
3. Pipeline routes to specialized agents  
4. RAG retrieves relevant research context  
5. Prompt is constructed and optimized  
6. Auditor validates output quality  
7. Final prompt is streamed to UI  

---

## 👨‍💻 Author

**Dipin Parmar**  
- GitHub: https://github.com/Dipin-Parmar-001  
- Focus: AI Automation, Prompt Engineering, Multi-Agent Systems  

---

## 📌 Notes

- Designed for modular scalability  
- Easily extendable with new agents or tools  
- Suitable for research, production systems, and experimentation  

---

## ⭐ Future Improvements

- Web-based customer portal
- Prompt versioning system
- Multi-model support (OpenAI, Claude, etc.)
- Analytics dashboard for prompt performance

---
