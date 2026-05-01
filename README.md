# Multi-Agent-Academic-Polisher2
# 📝 Multi-Agent Academic Polisher (MAAP)

![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Status](https://img.shields.io/badge/status-Active_Development-orange.svg)

## 📌 Overview
**Multi-Agent Academic Polisher (MAAP)** is an advanced, LLM-driven orchestration framework designed to elevate raw academic drafts into publication-ready manuscripts. 

Unlike standard grammar checkers, MAAP leverages a **Multi-Agent Collaboration Architecture** to address deep stylistic rewriting, logical coherence, and domain-specific terminology enhancement without altering the researcher's original core hypotheses.

## ⚙️ Core Architecture (Agent Workflow)

The system is built upon a deterministic state graph, routing text through three highly specialized AI agents:

1. **🕵️‍♂️ Evaluator Agent (`agent_eval`)**
   - **Role:** The diagnostician.
   - **Function:** Parses the raw input text, analyzes structural coherence across paragraphs, evaluates vocabulary richness, and generates a structured JSON report detailing stylistic weaknesses (e.g., informal transitions, repetitive phrasing).

2. **✍️ Polisher Agent (`agent_polish`)**
   - **Role:** The academic writer.
   - **Function:** Ingests the `eval_report` and the original text. Performs deep stylistic enhancement by replacing basic phrasing with advanced academic vocabulary and restructuring sentences for optimal scholarly tone.

3. **🔍 Reviewer Agent (`agent_review`)**
   - **Role:** The gatekeeper.
   - **Function:** Conducts a semantic cross-check between the original input and the polished output. It utilizes RAG (Retrieval-Augmented Generation) against a local vector database of academic corpus to ensure terminology accuracy and strictly detect/eliminate any AI-generated hallucinations.

## 🚀 Key Features
- **Stateful Memory:** Utilizes local SQLite databases to maintain version history and track user-specific terminology preferences over time.
- **Asynchronous Processing:** Asynchronous API calls to foundation models to significantly reduce latency during the multi-stage pipeline.
- **Hallucination Mitigation:** Strict constraint prompting and similarity variance checks (alpha=0.05) ensure the scientific integrity of the text remains intact.

## 🛠️ Tech Stack
- **Core Framework:** Python 3.10+, LangChain / LangGraph (for state management)
- **Vector Database:** FAISS (for terminology retrieval)
- **Foundation Models:** GPT-4-Turbo (Reviewer), Claude-3-Opus (Polisher), DeepSeek-Chat (Evaluator)
- **State Management:** SQLite / SQLAlchemy

## 🚧 Quick Start (WIP)
*Note: The core orchestration engine is currently being refactored for open-source release. The full installation guide and API keys configuration will be updated shortly.*
```bash
# Clone the repository
git clone [https://github.com/your-username/Multi-Agent-Academic-Polisher.git](https://github.com/your-username/Multi-Agent-Academic-Polisher.git)

# Install dependencies (requirements.txt pending update)
pip install -r requirements.txt

# Run the local pipeline test
python core/orchestrator.py --input raw_draft.md --output polished_final.md
