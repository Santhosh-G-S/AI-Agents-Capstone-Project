# Interview Prep Concierge 🎓
### AI Agents Capstone Project

[![Kaggle Certification](https://img.shields.io/badge/Certified-AI_Agents_Capstone-blue?logo=kaggle&logoColor=white)](https://www.kaggle.com/certification/badges/santhoshgs642/105)


An intelligent, multi-agent system designed to help candidates prepare for specific job interviews. The system researches real-world interview questions for a specific company/role and conducts a mock interview with real-time feedback and long-term memory.

## Notebook Link
https://www.kaggle.com/code/santhoshgs642/interview-prep-capstone

## 🚀 Key Features
- **Sequential Multi-Agent System:**
    - **Agent A (Researcher):** Leverages Tavily Search API to scrape real-time, company-specific interview trends (2024-2025).
    - **Agent B (Interviewer):** Orchestrates the mock interview, manages short-term session state, and evaluates candidate responses.
- **Persistent Memory Service:** A custom implementation that tracks performance history and identifies recurring "weak areas" across multiple user sessions.
- **AI-Powered Feedback Loop:** Utilizes Gemini 1.5 Flash to provide high-fidelity scoring, constructive feedback, and "Ideal Answer" strategies.

## Tech Stack
- **Language:** Python
- **LLM:** Google Gemini (Generative AI SDK)
- **Search Tool:** Tavily Search API
- **Orchestration:** Custom Sequential Workflow

## Prerequisites
You will need API keys for:
1. **Google Gemini API** (via Google AI Studio)
2. **Tavily Search API**

