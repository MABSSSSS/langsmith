#  LangSmith Masterclass: Production-Grade Observability

> **A comprehensive laboratory for mastering LLM monitoring, debugging, and evaluation using LangSmith.**
> Transitioning from "black box" development to transparent, production-ready AI systems.

---

##  Project Overview

This repository is a masterclass in **LLM Observability**. It demonstrates how to integrate **LangSmith** across the entire development lifecycle—from basic LLM prompts to complex autonomous agents and stateful graphs. The goal is to move beyond trial-and-error by capturing granular traces, identifying bottlenecks, and ensuring data integrity.

### Strategic Learning Path

#### **1. Foundational Tracing**
- **1_simple_llm_call.py**: Introduction to basic trace capture and the LangSmith dashboard.
- **2_sequential_chain.py**: Visualizing multi-step reasoning chains and data flow between components.

#### **2. RAG Evolution & Optimization**
A 4-stage evolution of Retrieval-Augmented Generation (RAG) focusing on monitoring:
- **3_rag_v1 & v2**: Basic retrieval monitoring and source attribution.
- **3_rag_v4 (The Gold Standard)**: 
    - **@traceable Implementation**: Granular monitoring of PDF loading, text splitting, and index building.
    - **Smart Caching**: Implementation of SHA-256 fingerprinting for documents and indices to avoid redundant processing while keeping traces clean.
    - **Metadata Tagging**: Capturing hyperparameters (chunk size, overlap, model name) directly in LangSmith for comparative analysis.

#### **3. Advanced Orchestration Monitoring**
- **4_agent.py**: Debugging autonomous agent reasoning loops, tool selection, and execution results.
- **5_langgraph.py**: Full observability for stateful, cyclic graphs—monitoring state transitions and persistent memory.

---

##  Key Techniques Demonstrated

- **Explicit Traceability**: Utilizing the `@traceable` decorator to wrap functional components into nested spans.
- **Hash-Based Caching**: Designing a metadata-aware indexing system (`_index_key`) to optimize performance and trace cleanliness.
- **LCEL Instrumentation**: Using `RunnableParallel` and `RunnableLambda` to create transparent, monitor-friendly pipelines.
- **Production Tagging**: Implementing dynamic tags and project metadata to organize traces in large-scale environments.

---

##  Setup & Execution

### 1. Configure LangSmith Environment
Add your credentials to the `.env` file:
```env
LANGCHAIN_TRACING_V2=true
LANGCHAIN_ENDPOINT="https://api.smith.langchain.com"
LANGCHAIN_API_KEY="your_api_key"
LANGCHAIN_PROJECT="masterclass-observability"
OPENAI_API_KEY="your_openai_key"
```

### 2. Install Dependencies
```bash
cd langsmith-masterclass
python -m venv myenv
source myenv/Scripts/activate  # Windows
pip install -r requirements.txt
```

### 3. Run and Monitor
Execute any script and watch the live traces on your [LangSmith Dashboard](https://smith.langchain.com):
```bash
python 3_rag_v4.py
```

---

## 📊 Why LangSmith?
In production AI, **Observability is not optional**. LangSmith enables:
1.  **Forensic Debugging**: Identifying exactly why an agent failed or where a RAG pipeline lost context.
2.  **Cost Monitoring**: Tracking token usage across nested runs and complex chains.
3.  **Iterative Refinement**: Comparing different chunking strategies or prompts based on actual performance data.

---

> "Stop guessing, start tracing: Architecting for transparency with LangSmith."
