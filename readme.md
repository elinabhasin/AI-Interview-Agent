**Project Overview**

This project is an **AI-powered interview assistant** that can conduct adaptive technical and behavioral interviews. It is designed to evaluate candidate answers using a combination of:

**FAISS-based** retrieval of domain-specific knowledge

**OpenAI LLM evaluation** for scoring, strengths/weaknesses, and improvement suggestions

Currently, due to **API quota limitations**, the project uses a **dummy evaluation** to simulate LLM feedback.

**Project Structure**
ai-interview-agent/
│
├─ app.py                # Main FastAPI application
├─ knowledge_base.py     # Contains curated domain knowledge
├─ questions.py          # List of interview questions
├─ build_faiss_index.py  # Builds FAISS index from knowledge base
├─ faiss_index.index     # Pre-built FAISS index for retrieval
├─ requirements.txt      # Python dependencies
└─ venv/                 # Virtual environment (excluded from GitHub)

**Key Concepts**
**1. Question**

The interview question posed to the candidate.
Example: "What is machine learning?"

**2. Candidate Answer**

The response given by the candidate.
Example: "Learns from data."

**3. FAISS / Knowledge Retrieval**

FAISS retrieves the most relevant knowledge snippets from the knowledge base for a given question.

Example retrieved context for "What is machine learning?":
- Supervised learning is a machine learning approach where models are trained using labeled data.
- A neural network is a model inspired by the human brain that learns complex patterns.

**Role:** **FAISS is the reference lookup** :it finds the knowledge the candidate answer will be evaluated against.

**4. OpenAI (Optional LLM Evaluation)**

OpenAI reads the candidate answer + retrieved context and generates:
Score (0–10)
Strengths
Weaknesses
Suggestions for improvement

**Role**: **OpenAI** **is the intelligent grader and explainer**, deciding how good the answer is and giving feedback.

**Interview flow:**
Candidate sees question
          ↓
Candidate types answer
          ↓
FAISS retrieves relevant knowledge from KB
          ↓
OpenAI (LLM) evaluates answer using retrieved knowledge
          ↓
Returns score, strengths, weaknesses, suggestions

**Notes:**

FAISS = deterministic, reliable retrieval

OpenAI = probabilistic, intelligent evaluation

Currently, dummy evaluation is used in place of OpenAI due to API quota limits

**Components Overview**
Candidate:	Provides answers to interview questions.
Question:	Interview prompt displayed to candidate.
Knowledge Base:	Curated domain-specific knowledge (questions, explanations, examples).
FAISS:	Retrieves the most relevant knowledge snippets based on the question or candidate answer.
Evaluation Layer:	Assesses candidate answer using retrieved context. Can be OpenAI LLM or dummy evaluation.
FastAPI Server:	Handles requests, runs retrieval & evaluation, and returns structured feedback.

**Architecture:**
                +----------------+
                |   Candidate    |
                +--------+-------+
                         |
                         v
                +--------+-------+
                |    Question    |
                +--------+-------+
                         |
                         v
                +--------+-------+
                |      FAISS     |
                | (Knowledge     |
                |  Retrieval)    |
                +--------+-------+
                         |
                         v
       +-----------------+-----------------+
       |                                   |
       v                                   v
+----------------+                +----------------+
| Dummy Eval     |                | OpenAI LLM     |
| (Optional)     |                | Evaluation     |
+----------------+                +----------------+
       |                                   |
       +---------------+-------------------+
                       |
                       v
                 +-----+-------+
                 |   Feedback  |
                 |  (Score,    |
                 |  Strengths, |
                 |  Weaknesses,|
                 |  Tips)      |
                 +-------------+
