---
permalink: /
title: "About"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

Final-year Software Engineering student at [Ghulam Ishaq Khan Institute (GIKI)](https://www.giki.edu.pk/) working on low-resource NLP and LLM fine-tuning (Pashto, QLoRA/LoRA), with deployed full-stack AI products. Seeking graduate research opportunities in NLP and large language models.

Supervised by **Dr. Khurram Khan Jadoon** at the **GIKI AI Research Lab**, my recent work includes developing **NoorGPT**, a dual-dialect instruction-tuning framework for Afghan and Peshawari Pashto on Gemma 2 9B Instruct, and conducting systematic review research on LoRA adapter marketplaces under **Dr. Muhammad Salman**.

I was ranked **4th nationally in Pakistan at ICPC Asia Regional 2025** and have strong quantitative and algorithmic fundamentals. I am proficient with **PyTorch**, **QLoRA/LoRA**, **Unsloth**, and empirical evaluation frameworks.

---

## Research Experience

* **The Composability Trilemma: A Systematic Review of LoRA Adapter Markets** <span style="float:right;">*Sep 2026 – Present*</span>  
  *Researcher (Supervisor: Dr. Muhammad Salman) | GIKI | Manuscript in preparation*
  * Conducting a systematic review of LoRA adapter marketplaces, examining adapter composability, verifiable provenance, contribution valuation, and royalty enforcement.
  * Screened 3,543 records and identified 204 eligible studies; 372 sought reports could not be retrieved and were not assessed. Of the included studies, 117 directly examined LoRA or related parameter-efficient adapters.
  * Synthesized evidence on adapter merging and routing, model attribution, watermark robustness, collaborative contribution valuation, and blockchain-based royalty mechanisms.
  * Developed the composability trilemma as an analytical framework connecting adapter composability, verifiable provenance, and enforceable royalties. Identified research gaps in merge-robust fingerprinting and end-to-end marketplace evaluation.

* **NoorGPT: Dual-Dialect Pashto Language Modelling** <span style="float:right;">*Jun 2026 – Sep 2026*</span>  
  *Researcher (Supervisor: Dr. Khurram Khan Jadoon) | AI Research Lab, GIKI | Manuscript under submission*
  * Developed a dual-dialect instruction-tuning framework for Afghan and Peshawari Pashto, investigating dialectal variation, cross-dialect interference, and language-model behaviour in low-resource settings.
  * Prepared a balanced multi-stream instruction corpus of approximately 75,000 instruction–response pairs, with 2,000 held-out evaluation examples and zero reported train–test overlap under the applied deduplication checks.
  * Fine-tuned **Gemma 2 9B Instruct** using 4-bit QLoRA and response-only loss masking on a single NVIDIA RTX 4090, completing training in 14.3 hours with 20.5 GB peak VRAM.
  * Evaluated reading comprehension, generation quality, dialect-specific perplexity, and cross-dialect behaviour. Reported an improvement in Belebele accuracy from 52.7% to 67.2% (+14.5 percentage points) and macro chrF++ from 21.9 to 50.9 (+29.0 points).
  * Investigated catastrophic forgetting and dialect retention through anchor-replay and single-dialect adaptation experiments.

* **Personalized Adaptive Learning via LLMs** <span style="float:right;">*Jul 2026 – Aug 2026*</span>  
  *Researcher (Supervisor: Dr. Khurram Jadoon) | GIKI | Fine-tuning repository | Application repository | Live demo*
  * Prepared mathematical instruction data with multiple explanation and solution styles; fine-tuned **Meta-Llama-3-8B Instruct** with QLoRA for tutoring tasks.
  * Investigated degradation and catastrophic forgetting during task-specific adaptation; developed an attention-focused LoRA approach and a SymPy-based deterministic benchmark for mathematical correctness.
  * Built a separate adaptive tutoring web application (React/TypeScript, FastAPI, Gemini API) that selects explanation styles and worked examples based on student quiz performance.

* **Orion — Agentic RAG Platform** | *Independent Project*
  * Built an agentic RAG system (hybrid vector+BM25 retrieval, knowledge graph, cross-encoder reranking, LangGraph routing, MCP) with a reproducible evaluation harness and guardrail pipeline (prompt-injection defense, PII redaction) gated in CI.

* **Transformer Language Model from Scratch** | *Independent Project — PyTorch*
  * Implemented a decoder-only Transformer from scratch in PyTorch (multi-head attention, positional embeddings) with a full training pipeline for autoregressive text generation.

---

## Publications & Preprints

* **NoorGPT: Dual-Dialect Pashto Language Modelling**  
  *Zohaib Malik*, Dr. Khurram Khan Jadoon, et al.  
  *Manuscript under submission (2026).*

* **The Composability Trilemma: A Systematic Review of LoRA Adapter Markets**  
  *Zohaib Malik*, Dr. Muhammad Salman.  
  *Survey Paper | Manuscript in preparation (2026).*

---

## Honors & Awards

* **ICPC Asia Regional (2025)**: Ranked **4th in Pakistan** in the nation's premier competitive programming contest — solved complex algorithmic problems under strict time constraints.
* **GIKI Merit Scholarship (2023–Present)**: Fully funded scholarship (**PKR 4M+**), awarded on entrance merit and maintained through academic excellence.
* **Dean’s Honor List (Fall 2024, Spring 2026)**: Recognized for top-tier academic performance.
* **1st Place, Intra-Faculty Chess Competition (2025)**: Champion out of 200+ participants.
* **ML Summer School 2026 — Cohere Labs**
* **Google DeepMind: AI Research Foundation**

---

## Technical Skills

* **ML & Research**: PyTorch, QLoRA, LoRA, Unsloth, Scikit-Learn, SHAP, Fine-Tuning & SFT Pipelines, Transformers, HuggingFace, RAG, LangGraph, Knowledge Graphs, OpenAI API, Claude API, Gemini API
* **Programming Languages**: Python, C/C++, JavaScript/TypeScript, SQL, HTML, CSS
* **Frameworks & Databases**: FastAPI, NestJS, React, Next.js, Node.js, Prisma, REST APIs, GraphQL, PostgreSQL, MongoDB, SQLite, Qdrant, Docker
* **Tools & Platforms**: Hopsworks, Streamlit, GitHub Actions, Langfuse, MCP (Model Context Protocol)

---

## Engineering Experience & Projects

* **Data Science Intern, 10Pearls** <span style="float:right;">*Aug 2026*</span>
  * Built AQI Predictor & Dashboard, a serverless ML pipeline (GitHub Actions, Hopsworks) forecasting Air Quality Index up to 72 hours ahead, with a FastAPI service and Streamlit dashboard using SHAP explainability.

* **The BookClub (GIKI Student Initiative)** | *Founder & Lead Software Engineer* <span style="float:right;">*Nov 2025 – Present*</span>
  * Architected and deployed a full-stack P2P textbook exchange platform (FastAPI, React, PostgreSQL) serving 500+ GIKI students.

* **Campus Hub — GIKI** *(Supervised by Dr. Muhammad Waqas)*
  * Built a full-stack, multi-role event platform (NestJS/Prisma, React/TypeScript) connecting students, societies, faculty advisors, and the Directorate of Student Affairs through a 4-stage approval pipeline.

* **STEM Educator (Internship)** <span style="float:right;">*May 2026 – Aug 2026*</span>
  * Shipped a new feature on The STEM Educators platform used by hundreds of students and resolved critical bugs.

* **Flood Detection & Prediction System** *(Python, Scikit-Learn)*
  * Regional flood-risk prediction with Random Forest/Logistic Regression.

* **AI Fit & Try — Virtual Try-On System** *(Python, PyTorch, OpenCV)*
  * Virtual garment try-on using body segmentation and mask-based post-processing.

---

## Education

* **Ghulam Ishaq Khan Institute of Engineering Sciences and Technology (GIKI)** — *Topi, Pakistan*
  * **BS in Software Engineering** | **CGPA: 3.34 / 4.00** | *Sep 2023 – Jun 2027*
  * *Relevant Coursework*: Introduction to Artificial Intelligence, Data Structures & Algorithms, Design & Analysis of Algorithms, Database Management Systems, Probability & Statistics.
