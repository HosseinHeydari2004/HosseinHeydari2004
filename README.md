<div align="center">

# Hossein Heydari

### AI Engineer · LLM & RAG Systems · Agentic AI · Computer Vision

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=21&pause=1100&color=38BDF8&center=true&vCenter=true&width=760&height=42&lines=Building+grounded+LLM+applications;Designing+retrieval+and+agentic+systems;Turning+AI+research+into+reliable+software;Engineering+practical+computer+vision+systems" alt="Animated professional titles" />

<p>I build practical AI systems that connect models to useful data, reliable APIs, and real workflows.</p>
<p>
<a href="https://github.com/HosseinHeydari2004"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
<a href="https://www.linkedin.com/in/hossein-heydari2004"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://www.kaggle.com/mrhosseinheydari"><img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle" /></a>
<a href="mailto:hosseinheydari992020@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://t.me/Hossein_h830"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" /></a>
</p>
</div>

---

## About

I am a Computer Engineering student and AI Engineer focused on engineering useful AI software—not just experimenting with models. My work spans document ingestion, retrieval, grounded generation, agent orchestration, computer vision, APIs, testing, and containerized applications.

At **Vexonova**, I contribute to AI engineering and lead the LLM workstream, helping shape system architecture, retrieval workflows, implementation practices, and product delivery.

> **Build deeply. Measure honestly. Ship useful AI.**

## Current focus

- **RAG engineering:** retriever design, dense and sparse search, hybrid fusion, reranking, and retrieval evaluation.
- **AI agents:** tool interfaces, routing, stateful workflows, scoped permissions, and multi-agent coordination.
- **LLM applications:** grounded responses, structured outputs, provider integration, and dependable backend services.
- **Document intelligence:** multi-format ingestion, OCR, metadata, source attribution, and multilingual documents.
- **Applied computer vision:** image classification, segmentation, explainability, and model-serving workflows.

## Featured projects

### [SupportPilot](https://github.com/HosseinHeydari2004/SupportPilot) — RAG foundation for customer-support automation

<sub>🚧 Actively in development · Building the retrieval layer first</sub>

SupportPilot is an evolving AI customer-support project designed to help businesses answer questions from their own knowledge base. The current work is focused on building a reliable, testable RAG foundation before expanding into the complete support workflow.

**Implemented in the repository**
- Document ingestion for **PDF, DOCX, and TXT**, with source and document metadata.
- Recursive chunking with configurable chunk size and overlap, plus chunk IDs and ordering metadata.
- Local **BAAI/bge-m3** embeddings and a persistent **ChromaDB** vector store.
- A common retriever interface with **dense semantic retrieval**, **BM25 sparse retrieval**, and a **hybrid retriever**.
- Hybrid retrieval combines dense and sparse result lists using weighted **Reciprocal Rank Fusion (RRF)**.
- Sparse index refresh support and configurable retrieval limits/weights.
- Unit, integration, and real-loader test areas for the ingestion foundation.

**Current development stage:** the RAG ingestion and retriever foundation is being developed. Reranking, the end-to-end grounded answer flow, evaluation, and the broader customer-support features remain part of the ongoing roadmap; they are not presented here as completed capabilities.

**My work:** project author and implementation of the document ingestion, chunking, embedding, vector-store, and retrieval components.

**Stack:** Python · LangChain · BGE-M3 · ChromaDB · BM25 · RRF · Pytest

---

### [TeamDocs AI](https://github.com/HosseinHeydari2004/TeamDocs-AI) — Agentic engineering knowledge assistant

An engineering assistant that answers questions from team documents with traceable sources and can inspect GitHub repositories, issues, and pull requests through read-only tools.

- Hybrid retrieval combines dense embeddings and BM25 with weighted Reciprocal Rank Fusion.
- Ingests office documents, Markdown, source code, and approved web pages.
- A main agent routes requests to specialized RAG and GitHub agents.
- Includes citations, insufficient-evidence behavior, incremental indexing, provider fallback, and bounded agent execution.
- Security-minded controls include SSRF-safe URL ingestion, read-only GitHub access, and treating retrieved content as untrusted data.
- Includes pytest coverage, smoke tests, and DeepEval-based RAG evaluation artifacts.

**My work:** project author and engineering implementation across the RAG pipeline, agent workflows, GitHub integration, API, and evaluation.

**Stack:** Python · FastAPI · LangChain · ChromaDB · BM25 · Docker · pytest · DeepEval

---

### [ChemLib AI](https://github.com/Vexonova-ai/ChemLib-AI) — Multilingual chemistry-library assistant

A document-intelligence application for a university chemistry library. It answers Persian and English questions over library materials and provides book/page citations.

- Handles digital and scanned documents, using OCR for scanned pages.
- Uses local BGE-M3 embeddings and a persistent ChromaDB vector store.
- Supports source comparison, session-scoped private documents, and library-admin ingestion workflows.
- Uses grounded answer generation and can report when evidence is insufficient.
- Includes structured extraction, FastAPI, NiceGUI, pytest, and an evaluation workflow.

**My contribution:** LLM Team Lead; contributing to the LLM/RAG architecture, engineering workflow, structured outputs, and application integration as part of the team.

**Stack:** Python · LangChain · BGE-M3 · ChromaDB · OCR · FastAPI · Pydantic · NiceGUI · Docker

---

### [Kidney Stone Classification & Segmentation](https://github.com/HosseinHeydari2004/kidney-stone-classification-segmentation) — Explainable AI for renal CT

A research-oriented medical imaging workbench combining classification, segmentation, and visual interpretability for kidney CT images.

- ResNet-50 classifies images into cyst, normal, stone, and tumor categories.
- A Modified U-Net produces binary kidney-stone segmentation masks.
- Grad-CAM provides class-specific and segmentation-related visual explanations.
- Includes a React + TypeScript dashboard, FastAPI inference service, and Docker configurations.
- The repository reports 98.89% classification accuracy on its held-out test set and 97.816% pixel Dice on a dedicated 125-pair segmentation test set.

**My work:** repository author and implementation of the integrated classification, segmentation, explainability, API, and dashboard workflow. These are research results, not evidence of clinical validation; evaluation limitations are documented in the repository.

**Stack:** PyTorch · ResNet-50 · U-Net · Grad-CAM · FastAPI · React · TypeScript · Docker

---

### [SmartDocs-RAG](https://github.com/HosseinHeydari2004/SmartDocs-RAG) — Metadata-aware document search

A document RAG application combining semantic search with metadata filters so answers can be grounded in relevant passages.

- Supports PDF, Word, Markdown, and other document formats.
- OCR pipeline supports scanned Persian and English documents.
- Uses local Hugging Face embeddings and persistent ChromaDB storage.
- Exposes a FastAPI backend and Streamlit interface, with Docker deployment support.

**My work:** repository author and implementation of document ingestion, metadata-aware retrieval, API, and application integration.

**Stack:** Python · FastAPI · LangChain · ChromaDB · sentence-transformers · Tesseract · Streamlit · Docker

---

### [Brain MRI Tumor Analysis](https://github.com/HosseinHeydari2004/Brain-MRI-Tumor-Analysis) — MRI classification and segmentation

A two-stage MRI analysis pipeline using a ResNet34 classifier and a UNet3+-style segmentation model. When a tumor is detected, the application produces a mask and visual localization artifacts such as bounding boxes, contours, and overlays.

- Four classes: glioma, meningioma, pituitary, and no tumor.
- Segmentation, probability maps, and downloadable visual reports.
- Streamlit interface, FastAPI endpoints, and Docker support.

**My work:** repository author and implementation of the model-inference and application workflow.

**Stack:** PyTorch · ResNet34 · UNet3+ · OpenCV · FastAPI · Streamlit · Docker

---

### Learning repositories

| Repository | Focus |
|---|---|
| [RAG: From Zero to Advanced](https://github.com/HosseinHeydari2004/RAG-Tutorial-From-Zero-to-Advanced) | Hands-on RAG curriculum: ingestion, parsing, chunking, embeddings, vector search, evaluation, and retrieval optimization. |
| [AI Agents: From Zero to Advanced](https://github.com/HosseinHeydari2004/AI-Agents-From-Zero-to-Advanced) | Project-based path from tool-calling agents to stateful orchestration, multi-agent patterns, safety, and production engineering. |

## Technical expertise

**LLM & RAG engineering**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F00?style=flat)
![BM25](https://img.shields.io/badge/BM25-Hybrid_Search-64748B?style=flat)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat&logo=pydantic&logoColor=white)

**AI agents & orchestration**

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-475569?style=flat)
![DeepEval](https://img.shields.io/badge/DeepEval-Evaluation-2563EB?style=flat)

**Backend & software delivery**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)

**Machine learning & computer vision**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![scikit--learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![MONAI](https://img.shields.io/badge/MONAI-0054A6?style=flat)

## Engineering principles

1. **Evidence before generation.** Retrieve relevant context and expose sources; do not disguise missing evidence as certainty.
2. **Measure retrieval independently.** Evaluate recall and ranking before attributing answer quality to the language model.
3. **Prefer explicit contracts.** Validate inputs and outputs, use typed schemas, and keep service boundaries understandable.
4. **Treat external content as untrusted.** Documents, web pages, and tool responses must never silently become privileged instructions.
5. **Constrain agent capabilities.** Apply least privilege, timeouts, bounded execution, and human approval for consequential actions.
6. **Design for inspection.** Logs, traces, evaluation datasets, and reproducible tests make failures diagnosable.
7. **Earn production readiness.** Reliability, security, deployment, and maintainability are engineering requirements—not README adjectives.

## GitHub statistics

<div align="center">
<img height="165" src="https://github-readme-stats.vercel.app/api?username=HosseinHeydari2004&show_icons=true&hide_border=true&rank_icon=github&theme=tokyonight" alt="GitHub account statistics" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=HosseinHeydari2004&layout=compact&hide_border=true&theme=tokyonight" alt="Most used programming languages on GitHub" />
</div>

<div align="center">
<img src="https://github-readme-activity-graph.vercel.app/graph?username=HosseinHeydari2004&theme=tokyo-night&hide_border=true" alt="GitHub contribution activity graph" width="100%" />
</div>

## Contribution animation

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HosseinHeydari2004/HosseinHeydari2004/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/HosseinHeydari2004/HosseinHeydari2004/output/github-contribution-grid-snake.svg" />
    <img alt="Animated snake traversing the GitHub contribution graph" src="https://raw.githubusercontent.com/HosseinHeydari2004/HosseinHeydari2004/output/github-contribution-grid-snake.svg" width="100%" />
  </picture>
</div>

## Contact

- **LinkedIn:** [Hossein Heydari](https://www.linkedin.com/in/hossein-heydari2004)
- **Kaggle:** [@mrhosseinheydari](https://www.kaggle.com/mrhosseinheydari)
- **Email:** [hosseinheydari992020@gmail.com](mailto:hosseinheydari992020@gmail.com)
- **Telegram:** [@Hossein_h830](https://t.me/Hossein_h830)
- **GitHub:** [@HosseinHeydari2004](https://github.com/HosseinHeydari2004)

<div align="center">

---

*Engineering AI systems that are grounded, measurable, and built to be used.*

</div>
