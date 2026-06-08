# Agentic AI Applications with LangGraph

## Overview

This repository showcases a collection of Agentic AI applications built using LangGraph, LangChain, OpenAI models, Streamlit, SQLite, and Retrieval-Augmented Generation (RAG) architectures.

The project demonstrates how autonomous AI agents can reason, make decisions, interact with tools, manage memory, retrieve external knowledge, and collaborate through complex workflows. It covers both foundational and advanced Agentic AI concepts, including Human-in-the-Loop systems, Model Context Protocol (MCP), Corrective RAG (CRAG), Self-RAG, and observability using LangSmith.

---

## Key Features

### Agentic Workflows

* Sequential Workflows
* Parallel Workflows
* Conditional Workflows
* Iterative Workflows
* Multi-Step Reasoning Agents

### Conversational AI

* Stateful Chatbots
* Streaming Responses
* Context-Aware Conversations
* Resume Chat Assistant
* Database-Integrated Chatbot

### Memory Management

* Short-Term Memory
* Long-Term Memory
* Conversation Persistence
* Session Management
* Time Travel Capabilities

### Retrieval-Augmented Generation (RAG)

* Document Retrieval
* Semantic Search
* Context Enrichment
* Knowledge-Aware Question Answering

### Advanced RAG Techniques

* Corrective RAG (CRAG)
* Self-RAG
* Retrieval Validation
* Hallucination Reduction
* Self-Evaluation Mechanisms

### Human-in-the-Loop (HITL)

* Approval Workflows
* Human Feedback Integration
* Decision Checkpoints
* Agent Supervision

### MCP Integration

* MCP Client Implementation
* Tool Discovery
* Tool Invocation
* External System Integration

### Observability & Monitoring

* LangSmith Integration
* Agent Tracing
* Workflow Monitoring
* Performance Analysis
* Debugging Agent Execution

---

## Tech Stack

| Category             | Technologies                 |
| -------------------- | ---------------------------- |
| Programming Language | Python                       |
| Agent Framework      | LangGraph                    |
| LLM Framework        | LangChain                    |
| LLM Provider         | OpenAI                       |
| Frontend             | Streamlit                    |
| Database             | SQLite                       |
| Observability        | LangSmith                    |
| Vector Storage       | ChromaDB / Pinecone          |
| Retrieval            | RAG, CRAG, Self-RAG          |
| Protocols            | MCP (Model Context Protocol) |

---

## Project Architecture

User Query
↓
LangGraph Agent
↓
State Management
↓
Memory Layer
↓
Tool Execution / MCP
↓
RAG Retrieval
↓
LLM Reasoning
↓
Human Review (Optional)
↓
Final Response

---

## Implemented Projects

### 1. LangGraph Chatbot

A conversational AI assistant with persistent memory and state management.

### 2. Streamlit Chatbot UI

Interactive chatbot interface with real-time streaming responses.

### 3. Resume Chat Assistant

Chat with a resume using Retrieval-Augmented Generation and semantic search.

### 4. SQLite-Powered Chatbot

Stores conversations and user interactions for long-term context retention.

### 5. MCP Client Agent

Demonstrates communication between AI agents and external tools using the Model Context Protocol.

### 6. RAG Application

Knowledge retrieval system capable of answering questions from custom documents.

### 7. Human-in-the-Loop Agent

Agent workflow with human approval and intervention checkpoints.

### 8. Autonomous Blog Writer

AI agent capable of planning, researching, and generating blog content automatically.

### 9. Corrective RAG (CRAG)

Improves retrieval quality by validating and correcting retrieved information.

### 10. Self-RAG

Enables agents to self-evaluate and verify generated responses before returning them.

---

## Learning Outcomes

Through this project, I gained hands-on experience in:

* Building Agentic AI systems using LangGraph
* Designing graph-based workflows
* Implementing memory-enabled AI agents
* Developing advanced RAG architectures
* Integrating external tools using MCP
* Monitoring agent performance using LangSmith
* Building production-style AI applications
* Creating scalable conversational AI solutions

---

## Future Enhancements

* Multi-Agent Collaboration
* Agent-to-Agent Communication
* Azure OpenAI Integration
* FastAPI Deployment
* Docker Containerization
* Kubernetes Deployment
* Advanced Evaluation Frameworks
* Production Monitoring Dashboards

---

## Author

**Shilpa Abbugari**

MSc Data Science | AI Engineer | Agentic AI Enthusiast

### Skills

Python • LangGraph • LangChain • OpenAI • RAG • CRAG • Self-RAG • MCP • Streamlit • SQLite • LangSmith • Vector Databases • AI Automation

---

## License

This project is released under the MIT License.
