# Pulse_Health_AI
Autonomous agent framework for healthcare workflow automation using Azure OpenAI.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Azure](https://img.shields.io/badge/Cloud-Azure-blue)](https://azure.microsoft.com)
[![Status](https://img.shields.io/badge/Status-Prototype-green)]()

🚀 Overview
**PulseHealth AI** is a headless, autonomous agent designed to solve the "interoperability crisis" in healthcare administration. Built on the **OpenClaw** orchestration engine, it utilizes Large Language Models (LLMs) to autonomously navigate legacy hospital interfaces, handle patient scheduling, and process unstructured medical data 24/7.

Unlike traditional chatbots, PulseHealth AI is an **Action-Oriented Agent** capable of executing multi-step workflows without human supervision.

🏗️ Architecture & Tech Stack

The system is designed as a distributed microservices architecture hosted on **Microsoft Azure**.

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **Orchestration Core** | Node.js / Python | Manages agent lifecycle and tool execution. |
| **Agent Framework** | OpenClaw | Handles reasoning loops and tool calling. |
| **LLM Inference** | Azure OpenAI (GPT-4o) | High-intelligence reasoning for complex queries. |
| **Vector Memory** | PostgreSQL (pgvector) | Long-term memory for patient context. |
| **Infrastructure** | Azure VM (B-Series) | 24/7 host for the agent runtime. |
| **Containerization** | Docker | Ensures consistent deployment across environments. |

⚡ Key Capabilities (In Development)

- [ ] **Autonomous Scheduling:** Interacts with calendar APIs (Google/Outlook) to book and modify patient appointments based on natural language requests.
- [ ] **Document Parsing:** Uses OCR and LLMs to extract JSON data from PDF insurance forms.
- [ ] **EHR Integration:** Connects with mock FHIR servers to push/pull patient vitals.
- [ ] **Self-Correction:** Implements a "Reflexion" loop to retry failed tasks (e.g., if an API is down).

📅 Roadmap

### Phase 1: Core Infrastructure (Current)
- [x] Set up Azure environment.
- [x] Configure OpenClaw agent baseline.
- [ ] Implement basic memory persistence (PostgreSQL).

Phase 2: Tool Integration
- [ ] Build custom tools for email parsing.
- [ ] Integrate Azure AI Search for retrieval augmented generation (RAG).

Phase 3: Pilot
- [ ] Deploy alpha version for testing with synthetic patient data.

---
🤝 Contributing
This project is currently in the **prototyping phase**. Access is limited to the core development team.

*Developed by Shashank Chaudhary as part of the Microsoft for Startups program.*
