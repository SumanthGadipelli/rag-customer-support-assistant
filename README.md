🚀 RAG-Based Customer Support Assistant (LangGraph + HITL)

A scalable AI-powered customer support assistant built using Retrieval-Augmented Generation (RAG).
This system retrieves information from a PDF knowledge base, generates contextual responses using an LLM, and intelligently escalates complex queries using Human-in-the-Loop (HITL).

🧠 Overview

Traditional chatbots rely only on pre-trained knowledge, which can lead to inaccurate responses.
This project solves that by combining:

📄 External knowledge (PDF documents)
🔍 Semantic retrieval (vector search)
🤖 LLM-based response generation
🔄 Graph-based workflow orchestration
👤 Human fallback for reliability
🏗️ System Architecture

Flow:

PDF → Chunking → Embeddings → ChromaDB → Retrieval → LLM → Response / HITL
Key Components:
Document Ingestion Pipeline
Embedding System
Vector Database (ChromaDB)
Retrieval Layer
LLM Processing Layer
Workflow Engine (LangGraph)
Human-in-the-Loop Module
⚙️ Technologies & Frameworks Used
🔹 Core Technologies
Python
OpenAI GPT (or open-source LLMs)
🔹 RAG Pipeline
LangChain
ChromaDB
🔹 Workflow Orchestration
LangGraph
🔹 Backend (Optional)
FastAPI
🔹 Others
Embedding Models (OpenAI / Sentence Transformers)
dotenv (.env)
Git & GitHub
🧠 Concepts Used
🔹 Retrieval-Augmented Generation (RAG)

Enhances LLM responses by retrieving relevant context from a knowledge base.

🔹 Chunking Strategy

Splits documents into smaller parts to improve retrieval accuracy and fit LLM context limits.

🔹 Embeddings & Vector Search

Converts text into vectors and retrieves relevant chunks using semantic similarity.

🔹 Semantic Retrieval

Finds contextually relevant data instead of keyword matching.

🔹 Graph-Based Workflow (LangGraph)

Defines execution as a graph with nodes and conditional edges.

🔹 Conditional Routing

Routes queries based on intent and confidence.

🔹 Human-in-the-Loop (HITL)

Escalates complex or low-confidence queries to a human.
📂 Project Structure
RAG_CHATBOT-main/
│
├── docs/                           # Project documentation
│   ├── HLD.md                      # High-Level Design
│   ├── LLD.md                      # Low-Level Design
│   └── Technical_Documentation.md  # Detailed system explanation
│
├── src/                            # Core implementation
│   ├── __init__.py
│   ├── document_loader.py          # Load and parse PDF documents
│   ├── chunking.py                 # Split documents into chunks
│   ├── embeddings.py               # Generate embeddings
│   ├── vector_store.py             # ChromaDB integration
│   ├── router.py                   # Intent detection & routing logic
│   └── langgraph_orchestrator.py   # LangGraph workflow orchestration
│
├── static/                         # Frontend (basic UI)
│   ├── index.html
│   ├── index.css
│   └── script.js
│
├── main.py                         # Entry point of the application
├── test_pipeline.py                # Testing the RAG pipeline
├── requirements.txt                # Dependencies
├── .gitignore


🔹 Modular Design

Separates system into independent, scalable components.
