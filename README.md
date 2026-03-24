# ContextGraph-AI
AI-powered context graph system that transforms relational business data into an interactive graph with natural language querying using LLMs.

Overview
In traditional systems, business data is spread across multiple tables such as orders, deliveries, invoices, and payments, making it difficult to trace relationships.

This project solves that problem by:
Converting relational data into a graph structure
Providing an interactive visualization UI
Enabling natural language queries using LLMs
Returning data-backed insights dynamically

Architecture
Frontend: React.js + Graph Visualization Library
Backend: Node.js / Express
Database: PostgreSQL / Graph DB (Neo4j optional)
LLM Integration: (e.g., Groq / Gemini / OpenRouter)
Query Engine: Natural Language → SQL / Graph Queries

Features
📊 Graph-based data modeling (Nodes & Relationships)
🖥️ Interactive graph visualization
💬 Chat-based query interface (LLM-powered)
🔍 Natural language → structured query conversion
✅ Data-backed responses (no hallucination)
🚫 Guardrails for irrelevant queries

Example Queries
Which products have the highest number of billing documents?
Trace the full lifecycle of a sales order
Identify incomplete or broken flows in transactions

Guardrails
The system strictly limits responses to dataset-related queries.

Tech Stack
React.js
Node.js
PostgreSQL / Prisma
LLM APIs (Groq)
Graph Visualization Library (React Flow)
