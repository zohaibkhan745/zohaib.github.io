---
layout: archive
title: "Curriculum Vitae"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
  - /resume/
---

{% include base_path %}

<div style="margin-bottom: 25px; background: #f8f9fa; padding: 15px; border-radius: 8px; border-left: 5px solid #2b6cb0;">
  <h3 style="margin-top: 0;">Download Formal Research Resume</h3>
  <p>You can view or download the complete PDF version of my Curriculum Vitae:</p>
  <a href="/files/Zohaib_Malik_CV.pdf" target="_blank" class="btn btn--primary" style="font-weight: bold; padding: 8px 18px; text-decoration: none;">Download Zohaib_Malik_CV.pdf</a>
</div>

Education
======
* **Ghulam Ishaq Khan Institute of Engineering Sciences and Technology (GIKI)** — *Topi, Pakistan*
  * **BS in Software Engineering** | **CGPA: 3.34 / 4.00** | *Sep 2023 – Jun 2027*
  * **Relevant Coursework**: Introduction to Artificial Intelligence, Data Structures & Algorithms, Design & Analysis of Algorithms, Database Management Systems, Probability & Statistics.

Research Experience
======
* **The Composability Trilemma: A Systematic and Critical Survey of Royalty and Provenance Smart Contracts for LoRA Marketplaces** | *Sep 2026 – Present*
  * **Survey Paper** *(Supervisor: Dr. Muhammad Salman)* | *Manuscript in preparation*
  * Writing a systematic survey on the trade-off between runtime adapter composability, verifiable provenance, and trustless on-chain royalty enforcement in LoRA marketplaces.
  * Designed a three-stage methodology (collection, screening, snowballing) across five databases, narrowing 369 records to 9 core papers, extended by 23 more via citation snowballing and reversed search.

* **AI Research Assistant** | *AI Research Lab, GIKI* *(Supervised by Dr. Khurram Jadoon)* | *Jun 2026 – Aug 2026*
  * **Low-Resource Pashto LLM Fine-Tuning**: Curated Afghan Pashto corpora from six news sources (*Bakhtar*, *Khaama*, *RTA*, *Shamshad*, *Watan HD*, *Ariana*) using custom Python scrapers with bot evasion and deduplication, followed by instruction-formatting for Supervised Fine-Tuning (SFT).
  * **Qehwa LLM Fine-Tuning**: Fine-tuned Qehwa LLM (built on `Qwen2.5-7B`) on ~74,966 Afghan-dialect instruction pairs using **QLoRA**, **LoRA**, **Unsloth**, and **PyTorch**, developing dialect-mixing mitigation strategies under limited GPU resources.
  * **ICET Publication**: Co-authored and submitted an ICET conference paper describing the Pashto LLM fine-tuning methodology and experimental results.

* **Personalized Adaptive Learning via LLMs** | *Supervised Research Project under Dr. Khurram Jadoon* | *Jul 2026 – Aug 2026*
  * Fine-tuned `Llama-3-8B-Instruct` with QLoRA for math tutoring; fixed catastrophic forgetting via attention-only LoRA and built a SymPy-graded benchmark.
  * Built an adaptive tutoring web app (React, FastAPI, Gemini API) that switches teaching style per student based on quiz performance.

* **Orion — Agentic RAG Platform** | *Independent Project*
  * Built an agentic RAG system (hybrid vector+BM25 retrieval, knowledge graph, cross-encoder reranking, LangGraph routing, MCP) with a reproducible evaluation harness and guardrail pipeline (prompt-injection defense, PII redaction) gated in CI.

* **Transformer Language Model from Scratch** | *Independent Project — PyTorch*
  * Implemented a decoder-only Transformer from scratch in PyTorch (multi-head attention, positional embeddings) with a full training pipeline for autoregressive text generation.

Publications & Preprints
======
* **Pashto LLM: Fine-Tuning Methodology and Experimental Results for Low-Resource Dialect Adaptation**  
  *Zohaib Malik*, Dr. Khurram Jadoon, et al.  
  *Submitted to ICET Conference (2026).*

* **The Composability Trilemma: A Systematic and Critical Survey of Royalty and Provenance Smart Contracts for LoRA Marketplaces**  
  *Zohaib Malik*, Dr. Muhammad Salman.  
  *Survey Paper | Manuscript in preparation (2026).*

Honors & Awards
======
* **ICPC Asia Regional (2025)**: Ranked **4th in Pakistan** in the nation's premier competitive programming contest — solved complex algorithmic problems under strict time constraints.
* **GIKI Merit Scholarship (2023–Present)**: Fully funded scholarship (**PKR 4M+**) awarded on entrance merit; maintained through academic excellence.
* **Dean’s Honor List (Fall 2024, Spring 2026)**: Recognized for top-tier academic performance.
* **1st Place, Intra-Faculty Chess Competition (2025)**: Champion out of 200+ participants.
* **ML Summer School 2026 — Cohere Labs**
* **Google DeepMind: AI Research Foundation**

Technical Skills
======
* **ML & Research**: PyTorch, QLoRA, LoRA, Unsloth, Scikit-Learn, SHAP, Fine-Tuning & SFT Pipelines, Transformers, HuggingFace, RAG, LangGraph, Knowledge Graphs, OpenAI API, Claude API, Gemini API
* **Programming Languages**: Python, C/C++, JavaScript/TypeScript, SQL, HTML, CSS
* **Frameworks & Databases**: FastAPI, NestJS, React, Next.js, Node.js, Prisma, REST APIs, GraphQL, PostgreSQL, MongoDB, SQLite, Qdrant, Docker
* **Tools & Platforms**: Hopsworks, Streamlit, GitHub Actions, Langfuse, MCP (Model Context Protocol)

Engineering Experience & Projects
======
* **Data Science Intern, 10Pearls** | *Aug 2026*
  * Built AQI Predictor & Dashboard, a serverless ML pipeline (GitHub Actions, Hopsworks) forecasting Air Quality Index up to 72 hours ahead, with a FastAPI service and Streamlit dashboard using SHAP explainability.

* **The BookClub (GIKI Student Initiative)** | *Founder & Lead Software Engineer* | *Nov 2025 – Present*
  * Architected and deployed a full-stack P2P textbook exchange platform (FastAPI, React, PostgreSQL) serving 500+ GIKI students.

* **Campus Hub — GIKI** *(Supervised by Dr. Muhammad Waqas)*
  * Built a full-stack, multi-role event platform (NestJS/Prisma, React/TypeScript) connecting students, societies, faculty advisors, and the Directorate of Student Affairs through a 4-stage approval pipeline.

* **STEM Educator** | *Internship* | *May 2026 – Aug 2026*
  * Shipped a new feature on The STEM Educators platform used by hundreds of students and resolved critical bugs.

* **Flood Detection & Prediction System** *(Python, Scikit-Learn)*
  * Regional flood-risk prediction with Random Forest/Logistic Regression.

* **AI Fit & Try — Virtual Try-On System** *(Python, PyTorch, OpenCV)*
  * Deep learning pipeline for virtual garment try-on using body segmentation and mask-based post-processing.
