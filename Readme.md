<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=230&section=header&text=Nimisha%20Wargantiwar&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=Full-Stack%20Developer%20%7C%20AI%20Application%20Developer&descSize=18&descAlignY=60" width="100%" alt="Nimisha Wargantiwar Header" />

</div>

<p align="center">
  <a href="https://portfolio-nimisha9.vercel.app/">
    <img src="https://img.shields.io/badge/PORTFOLIO-7C3AED?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/nimisha-wargantiwar-573119291/">
    <img src="https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:wnimisha20@gmail.com">
    <img src="https://img.shields.io/badge/EMAIL-4F46E5?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://github.com/nimishaWargantiwar">
    <img src="https://img.shields.io/badge/GITHUB-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1800&color=A855F7&center=true&vCenter=true&width=750&lines=Full-Stack+Developer;Java+%26+Python+Developer;Building+AI+%26+RAG+Applications;Spring+Boot+%26+React.js;LLM+Integration+%26+Backend+Engineering;B.E.+IT+at+PICT+%7C+9.62+CGPA" alt="Typing Animation" />
</p>

---

## 👋 About Me

Hi, I'm **Nimisha Wargantiwar**, a final-year B.E. Information Technology student at **Pune Institute of Computer Technology (PICT)** with a **9.62 CGPA**.

I build full-stack and AI-integrated applications using **Java, Python, Spring Boot, React.js** and modern AI technologies. My work focuses on secure backend systems, REST APIs, database architecture, practical LLM integration and reliable software delivery.

My recent projects include **PharmaTrack**, an AI-integrated pharmaceutical Manufacturing Execution System, and **DocuMind AI**, a hybrid Retrieval-Augmented Generation system for intelligent document analysis.

I enjoy understanding how complete software systems work — from architecture and implementation to testing, debugging and cloud deployment.

```text
Build → Debug → Understand → Improve → Repeat
```

---

# 🚀 Featured Projects

## 01. PharmaTrack — AI-Powered Pharmaceutical MES & eBR

> **AI-Integrated Manufacturing Execution System & Electronic Batch Records**
> *Java 17 · Spring Boot · React.js · TiDB Cloud · LLM Integration · Docker · Cloudflare Pages · Render*

Developed an AI-integrated Pharmaceutical Manufacturing Execution System (MES) with Electronic Batch Records (eBR), featuring an LLM-powered Manufacturing Copilot and automated 12-section Batch Analysis reports. The application combines secure manufacturing workflows, quality management, inventory control and end-to-end batch traceability with context-grounded AI capabilities.

### 🤖 Applied AI Capabilities

* **AI Manufacturing Copilot (Read-Only):** Authenticated, read-only conversational assistant providing context-grounded insights into manufacturing orders, batch execution status, and production records, grounded strictly in live application data (`<<<VERIFIED_PHARMATRACK_DATA>>>`). Includes persistent multi-turn thread management and record citations.
* **AI Batch Analysis (12-Section Reports & Focused Modes):** Automated batch investigation workspace generating structured AI analysis reports (supporting full 12-section reports and focused analysis modes). Combines deterministic Java manufacturing calculations (yield percentages, variances, execution step counts, QC checks) with LLM analytical synthesis.
* **Human-in-the-Loop Quality Governance:** Strict advisory boundary ensuring AI insights remain non-executing decision-support tools; all quality release gates, deviation dispositions and batch sign-offs remain strictly reserved for authorized human QA reviewers.

### ⚙️ Core Engineering & System Features

* **Sequential Electronic Batch Records (eBR):** Operator-attributed sequential execution with verified step sign-offs.
* **Quality Release Gates:** Multi-parameter QC analytical testing (Assay, Dissolution, Impurities) gating QA batch disposition.
* **Deviation & CAPA Lifecycle:** Formal 5-stage deviation tracking with root-cause categorization and corrective action management.
* **Raw Material Lot Tracking:** Warehouse inventory management with lot-level genealogy, expiration tracking and quarantine controls.
* **Batch Traceability & Digital Dossiers:** QR-based batch dossier access enabling rapid mobile record verification.
* **Security & Governance:** Stateless HS256 JWT, five-role RBAC (`ADMIN`, `PRODUCTION_SUPERVISOR`, `OPERATOR`, `QC_ANALYST`, `QA_REVIEWER`), audit trail logging, and fail-closed production startup verification.
* **Multi-Layered Automated Testing:** Comprehensive automated unit and integration regression test suites covering business rules, state transitions, security authorization, AI grounding, and UI components.

### 📐 System Architecture

**Core Application Architecture:**
```text
React Frontend (Cloudflare Pages)
       ↓
Spring Boot REST APIs (Render / Docker)
       ↓
TiDB Cloud (Distributed SQL)
```

**AI Context & Insight Flow:**
```text
Verified Application Data
       ↓
Context Builder + Deterministic Java KPIs
       ↓
LLM Integration
       ↓
Response Validation & Guardrails
       ↓
Grounded AI Insights
```

🔗 **[Source Code Repository](https://github.com/nimishaWargantiwar/Pharma-Track)** &nbsp;•&nbsp; 🌐 **[Live Application](https://pharma-track.pages.dev)** &nbsp;•&nbsp; 🩺 **[Backend API Health](https://pharmatrack-backend-92pf.onrender.com/api/health)**
> *Note: Hosted on free-tier cloud infrastructure; backend may experience an initial 30–50s spin-up cold start.*

---

## 02. DocuMind AI — RAG-Based Document Intelligence System

> **Intelligent Document Analysis & Context-Grounded Question Answering**
> *Python · Streamlit · LangChain · Groq API · FAISS · BM25 · HuggingFace · PyPDF2*

Developed an end-to-end Retrieval-Augmented Generation (RAG) application using Python for intelligent multi-document analysis and context-grounded question answering. Implemented hybrid retrieval combining FAISS vector similarity search and BM25 keyword matching, intelligent reranking, history-aware query reformulation and LLM inference through the Groq API, with page-level citations and hallucination guardrails.

### 🤖 Key AI & Retrieval Architecture

* **Multi-PDF Processing & Ingestion:** Concurrent document upload, text extraction, and semantic chunking with metadata preservation (file source, page numbers, chunk IDs).
* **Hybrid Retrieval (Dense + Lexical):** Combines 384-dimensional dense vector embeddings (`sentence-transformers/all-MiniLM-L6-v2` in FAISS) with BM25 lexical keyword retrieval for precise keyword and technical term matching.
* **Intelligent Reranking:** Post-retrieval reranking pipeline prioritizing the most relevant passages before context window assembly.
* **History-Aware Query Reformulation:** Reformulates follow-up queries based on conversational context to maintain multi-turn continuity.
* **Grounded LLM Inference:** Orchestrates Groq API inference with context grounding and hallucination guardrails enforcing document-grounded responses.
* **Source Attribution & Evidence Preview:** Provides page-level source citations and preview excerpts for generated answers.
* **Out-of-Scope Guardrails:** Deterministic handling refusing queries unsupported by the ingested documents.
* **Quantitative RAG Evaluation:** Integrated evaluation dashboard tracking retrieval precision, answer relevance, and groundedness metrics.

### 📐 Ingestion & Query Pipelines

**Document Ingestion Pipeline:**
```text
PDF Documents
       ↓
Text Extraction & Chunking
       ↓
Embeddings & Indexing
```

**Query & Retrieval Pipeline:**
```text
User Question
       ↓
History-Aware Query Reformulation
       ↓
FAISS + BM25 Hybrid Retrieval
       ↓
Reranking & Context Assembly
       ↓
Groq LLM
       ↓
Grounded Answer with Page Citations
```

🔗 **[Source Code Repository](https://github.com/nimishaWargantiwar/DocuMind-Ai)**

---

## 03. VaultX — Secure Document Management Platform

> **Full-Stack Document Management & Access Control Engine**
> *Java · Spring Boot · React.js · PostgreSQL · MinIO / S3 · Spring Security · REST APIs*

Developed a full-stack document management platform featuring secure document storage, role-based access control, content search, duplicate detection, PDF operations and expiring shareable links.

* **Role-Based Access Control:** Fine-grained authorization securing document access, upload privileges, and administration.
* **Document Content Search:** Full-text indexing and metadata-based document retrieval.
* **Duplicate Detection:** Content-hash verification preventing redundant document storage.
* **PDF Operations:** In-application PDF merge, split, and transformation workflows.
* **Expiring Share Links:** Time-limited, token-verified access links with configurable download limits.
* **Cloud Object Storage:** Decoupled binary asset storage utilizing MinIO / Amazon S3-compatible APIs.

🔗 **[Source Code Repository](https://github.com/nimishaWargantiwar/VaulX)**

---

## 04. PICT Smart CIE Evaluation Platform

> **Academic Internal Evaluation & Assessment Automation Platform**
> *React.js · Tailwind CSS · Node.js · Express.js · MongoDB · Docker*

Contributed to a full-stack platform designed to digitize Continuous Internal Evaluation (CIE) workflows for academic institutions, featuring role-based authentication, rubric-based grading, assessment management and automated reporting.

* **Role-Based Workflows:** Built authentication and distinct portal interfaces for faculty and administrative evaluators.
* **Rubric-Based Grading:** Structured evaluation matrices supporting multi-criteria academic assessment.
* **Automated Reporting:** Background generation of structured Excel and PDF evaluation reports.
* **Containerized Deployment:** Dockerized multi-service architecture for reproducible local and server execution.

🔗 **[Source Code Repository](https://github.com/nimishaWargantiwar/CIE-platform)**

---

# 📦 Additional Projects

### StockPulse — Intelligent Pricing System
*Java · Spring Boot · REST APIs · Object-Oriented Design · Strategy Pattern*

A backend-focused service designed around modular pricing strategies and business triggers. Applies the **Strategy design pattern** to decouple rule-based pricing algorithms, promotional conditions, and margin adjustments from core business transactions, keeping pricing logic extensible and maintainable.

🔗 **[Source Code Repository](https://github.com/nimishaWargantiwar/StockPulse)**

---

# 🧠 Artificial Intelligence & LLM Engineering

A summary of my hands-on implementation experience across applied AI, retrieval architectures, and system reliability:

| Capability Area | Practical Engineering Focus | Applied Projects |
| :--- | :--- | :--- |
| **LLM Application Development** | Context-aware conversational assistants, multi-turn thread state management, prompt engineering, structured JSON report synthesis, and advisory-only operational guardrails. | **PharmaTrack**, **DocuMind AI** |
| **Retrieval-Augmented Generation (RAG)** | Document preprocessing, semantic chunking, dense vector embeddings (`all-MiniLM-L6-v2`), FAISS vector indexing, BM25 lexical search, hybrid retrieval, and intelligent reranking. | **DocuMind AI** |
| **AI Reliability & Defenses** | Authoritative context snapshot assembly, context grounding and hallucination guardrails, out-of-scope refusals, record-level citation pills, and quantitative retrieval evaluation metrics. | **PharmaTrack**, **DocuMind AI** |
| **Frameworks, APIs & Runtimes** | LangChain, Groq API, OpenAI-compatible APIs, HuggingFace Sentence-Transformers, PyPDF2, and Streamlit. | **DocuMind AI**, **PharmaTrack** |

---

## 🛠️ Technical Skills

### Programming Languages
<p align="left">
  <img src="https://skillicons.dev/icons?i=java,python,js,cpp,c&perline=8" alt="Programming Languages" />
</p>

`Java (17 LTS)` · `Python (3.10+)` · `JavaScript (ES6+)` · `C++` · `C` · `SQL`

### Artificial Intelligence & LLM Integration
`Large Language Models (LLMs)` · `Retrieval-Augmented Generation (RAG)` · `Hybrid Retrieval (FAISS + BM25)` · `Intelligent Reranking` · `Semantic Search & Embeddings` · `LangChain` · `Groq API` · `HuggingFace Sentence-Transformers` · `Prompt Engineering` · `Context Grounding & Guardrails` · `RAG Evaluation Metrics`

### Backend Development
<p align="left">
  <img src="https://skillicons.dev/icons?i=spring,nodejs,express&perline=8" alt="Backend Technologies" />
</p>

`Spring Boot (3.x)` · `Spring Security` · `Spring Data JPA` · `Hibernate` · `Node.js` · `Express.js` · `RESTful APIs` · `Role-Based Access Control (RBAC)` · `Stateless JWT Authentication`

### Frontend Engineering
<p align="left">
  <img src="https://skillicons.dev/icons?i=react,tailwind,html,css&perline=8" alt="Frontend Technologies" />
</p>

`React.js (18)` · `Tailwind CSS` · `HTML5` · `CSS3` · `Responsive UI Design` · `Vite`

### Databases & Storage
<p align="left">
  <img src="https://skillicons.dev/icons?i=mysql,postgres,mongodb&perline=8" alt="Databases" />
</p>

`TiDB Cloud (Distributed SQL)` · `PostgreSQL` · `MySQL` · `MongoDB` · `MinIO / S3 Object Storage`

### Developer Tools, DevOps & Deployment
<p align="left">
  <img src="https://skillicons.dev/icons?i=git,github,docker&perline=8" alt="Developer Tools" />
</p>

`Git` · `GitHub` · `Docker` · `Flyway Database Migrations` · `Render` · `Cloudflare Pages` · `Vercel` · `Automated Unit & Integration Testing`

### AI-Assisted Development Tools
`Antigravity` · *Applied for AI-assisted software development, iterative architectural refactoring, and automated test scaffolding.*

---

## 💼 Professional Experience

### In-House Full Stack Developer Intern — PICT
**February 2026 – April 2026 · Pune, India**

* Collaborated on the **Smart CIE Evaluation Platform**, translating academic assessment requirements into digital evaluation workflows.
* Implemented role-based authentication and navigation workflows for faculty and administrative evaluators.
* Built continuous internal evaluation grading interfaces and automated Excel/PDF reporting services.
* Worked across a full-stack MERN architecture with Dockerized container deployments.

### Web Developer Intern — Nebula Technology
**June 2023 – August 2023 · Pune, India**

* Developed responsive web pages for a **Tour & Travels website** using HTML5, CSS3, and JavaScript.
* Implemented client-side navigation, interactive booking forms, and input validation.
* Ensured cross-browser compatibility and optimized mobile presentation.

---

## 🎓 Education

| Degree / Certificate | Institution | Duration | Academic Performance |
| :--- | :--- | :---: | :---: |
| **B.E. Information Technology** | Pune Institute of Computer Technology (PICT) | 2024 – Present | **9.62 CGPA** *(Final Year)* |
| **Diploma in Computer Engineering** | Pimpri Chinchwad Polytechnic, Pune | 2021 – 2024 | **94.57%** |
| **ICSE Class X** | Vidya Pratishthan's Magarpatta City Public School | 2021 | **94.40%** |

---

## 🏛️ Core Computer Science & Engineering Approach

### Academic & Technical Fundamentals
| Discipline | Practical Application Areas |
| :--- | :--- |
| **Data Structures & Algorithms** | Arrays, Linked Lists, Trees, Graphs, Sorting, Searching, Hash Tables, Computational Complexity |
| **Object-Oriented Programming** | Encapsulation, Polymorphism, Inheritance, Abstraction, Strategy Pattern, SOLID Principles |
| **Database Management Systems** | Relational Modeling, Indexing, Normalization, ACID Transactions, Concurrency Control |
| **Operating Systems & Networks** | Process Management, Multi-threading, Memory Allocation, TCP/IP, HTTP/REST Protocols, TLS/SSL |
| **System Design Principles** | Tiered Architecture, Stateless Services, API Gateway Patterns, Storage Isolation, Error Boundaries |

<br />

**System Engineering Workflow:**
`Problem Analysis` ➔ `Requirements Engineering` ➔ `Architecture & Schema Design` ➔ `API Contracts` ➔ `Implementation` ➔ `Automated Testing` ➔ `Cloud Deployment`

---

## 🌟 Leadership & Community

* **External Affairs Head — Game Dev Utopia (Jul 2025 – Jul 2026):** Managed external communications, coordinated inter-college technical partnerships, and organized collaborative student technical events.
* **Organizer & Speaker — Special Interest Groups (Apr 2025):** Conducted an intensive **3-Day Web Development Bootcamp** covering HTML, CSS, and JavaScript fundamentals for **100+ student attendees**.
* **President — Rotary Club, Pimpri Chinchwad Polytechnic (Oct 2021 – Sep 2022):** Led community service initiatives, youth awareness programs, and student leadership activities.

---

## 📊 GitHub Activity & Statistics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=nimishaWargantiwar&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub Profile Statistics" />
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=nimishaWargantiwar&layout=compact&theme=tokyonight&hide_border=true" alt="Most Used Languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=nimishaWargantiwar&theme=tokyonight&hide_border=true" alt="GitHub Contribution Streak" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=nimishaWargantiwar&theme=tokyo-night&hide_border=true" width="95%" alt="GitHub Contribution Activity Graph" />
</p>

---

## 🎯 Current Focus

* **Full-Stack & Applied AI Engineering:** Designing robust software systems that pair secure enterprise backends with practical, context-grounded AI capabilities.
* **Backend Architecture & System Design:** Deepening expertise in Java enterprise ecosystems, Spring Boot microservice patterns, distributed databases, and high-concurrency workflows.
* **Reliable LLM Systems:** Exploring hybrid retrieval architectures, deterministic guardrails, and systematic evaluation of RAG pipelines.
* **Software Engineering Fundamentals:** Continuously strengthening problem-solving, test-driven methodologies, and clean code practices.

---

<div align="center">

### Let's Connect & Build Together

I am open to full-stack, backend, and AI application engineering opportunities, technical collaborations, and software projects.

[![Portfolio](https://img.shields.io/badge/Visit_Portfolio-7C3AED?style=for-the-badge&logo=googlechrome&logoColor=white)](https://portfolio-nimisha9.vercel.app/)
&nbsp;
[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nimisha-wargantiwar-573119291/)
&nbsp;
[![Email](https://img.shields.io/badge/Send_an_Email-4F46E5?style=for-the-badge&logo=gmail&logoColor=white)](mailto:wnimisha20@gmail.com)

<br />

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=120&section=footer" width="100%" alt="Footer Wave" />

</div>
