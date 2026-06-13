# AgentFlight AI 

## Multi-Agent Flight Research System using AutoGen (AG2), Ollama, Serper Search and Tool Calling

### Overview

AgentFlight AI is an experimental multi-agent AI system built using AutoGen (AG2), Ollama-hosted Qwen2.5:7B, and external tool integrations.

The project demonstrates how autonomous AI agents can collaborate, use external tools, access internet resources, generate files, and evaluate each other's outputs. The implementation focuses on practical agentic AI concepts including tool calling, multi-agent communication, internet search, file generation, and reviewer-based workflows.

The entire implementation is available in the Jupyter Notebook (`langchain.ipynb`), which contains the complete development and experimentation process.

---

## Project Objectives

This project was created to explore and implement:

* Agentic AI Workflows
* Tool Calling in AutoGen AG2
* Multi-Agent Collaboration
* Internet Search Integration
* File Generation Automation
* Local LLM Deployment using Ollama
* Evaluator-Reviewer Agent Pattern
* GroupChat Communication

---

## Technologies Used

### AI Framework

* AutoGen (AG2 v0.9.7)

### Large Language Model

* Ollama
* Qwen2.5:7B

### Search Tool

* Google Serper API

### Development Environment

* Python 3.9
* Jupyter Notebook

### AutoGen Components

* AssistantAgent
* UserProxyAgent
* GroupChat
* GroupChatManager
* register_function()

---

## Features Implemented

### 1. Tool Calling

Custom tools were created and registered using AutoGen's `register_function()` mechanism.

Implemented tools include:

* Internet Search Tool
* File Writing Tool
* Custom Utility Functions

This allows agents to perform actions beyond text generation.

---

### 2. Internet Search Agent

The assistant agent can perform live internet searches using the Google Serper API.

Workflow:

User Query
→ Assistant Agent
→ Internet Search Tool
→ Search Results
→ Agent Response

---

### 3. File Generation

The project includes automated file creation through a custom file-writing tool.

Example:

* Search flight information
* Save results to `flights.md`
* Return summarized recommendations

---

### 4. Flight Recommendation Workflow

The system can:

1. Search flight information online
2. Extract relevant options
3. Save results into a markdown file
4. Select the best flight recommendation
5. Return a final answer

Generated file:

```text
flights.md
```

---

### 5. Multi-Agent Architecture

Two independent AI agents were created:

#### Primary Agent

Responsible for:

* Research
* Analysis
* Recommendation Generation

#### Evaluator Agent

Responsible for:

* Reviewing responses
* Providing feedback
* Approving final recommendations

---

### 6. GroupChat Collaboration

The project implements AutoGen's GroupChat framework.

Communication Flow:

Primary Agent
↓
Evaluator Agent
↓
Primary Agent
↓
Evaluator Agent

This enables collaborative reasoning and review workflows.

---

### 7. Round Robin Speaker Selection

The GroupChat system uses:

```python
speaker_selection_method="round_robin"
```

This ensures agents communicate in a fixed sequence and prevents one agent from dominating the conversation.

---

## Repository Structure

```text
.
├── langchain.ipynb
├── flights.md
└── README.md
```

### Files Description

#### langchain.ipynb

Contains:

* AutoGen AG2 implementation
* Tool registration examples
* Internet search integration
* File generation workflows
* Multi-agent experiments
* GroupChat implementation
* Evaluator workflow

#### flights.md

Generated output file containing flight search results and recommendations.

---

## Key Concepts Demonstrated

* Agentic AI
* Function Calling
* Tool Calling
* Multi-Agent Systems
* GroupChat Coordination
* Round Robin Scheduling
* External API Integration
* Local LLM Deployment
* Automated File Generation
* Reviewer Agent Pattern

---

## Learning Outcomes

Through this project, the following practical concepts were explored:

* Building AI agents with AutoGen
* Integrating external tools into LLM workflows
* Using local language models with Ollama
* Creating collaborative multi-agent systems
* Designing evaluation and approval workflows
* Automating research and reporting tasks

---

## Future Improvements

Potential future enhancements include:

* Real-time flight APIs
* Retrieval-Augmented Generation (RAG)
* Persistent Agent Memory
* Hotel Recommendation Agents
* Travel Planning Agents
* MCP Server Integration
* Streamlit Web Interface
* End-to-End Travel Assistant

---

## Conclusion

AgentFlight AI demonstrates how modern AI agents can move beyond simple question-answering and perform autonomous workflows involving internet search, tool execution, file creation, and collaborative decision-making.

The project serves as a hands-on implementation of AutoGen AG2, Ollama-based local LLMs, and multi-agent orchestration techniques used in modern Agentic AI systems.
