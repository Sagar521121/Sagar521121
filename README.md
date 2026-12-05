<h1 align="center">Hi, I'm Sagar Mangal 👋</h1>

<h3 align="center">AI / ML Engineering · Backend Development · Applied Data Science</h3>

<p align="center">
  I build practical software systems across machine learning, retrieval-augmented generation,
  databases, and cloud-native backend engineering.
</p>

<p align="center">
  <a href="https://github.com/Sagar521121"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="https://www.linkedin.com/in/sagar-mangal-1a8735281/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

---

## 👨‍💻 About Me

- 🎓 B.Tech Computer Science student specializing in **Data Science**.
- 🤖 Focused on **AI Engineering, Machine Learning, and LLM-powered applications**.
- 🧩 Interested in building end-to-end systems, from data processing and model logic to APIs and deployment.
- 🔬 I value experimentation, evaluation, and honest reporting of system limitations.
- 🌱 Currently strengthening my foundations in backend engineering, model evaluation, and scalable AI applications.

---

## 🚀 Featured Projects

### 1. Multi-PDF Research Assistant | RAG & Grounded Generation

<p>
  <a href="https://github.com/Sagar521121/Rag_multipdf_chat"><img src="https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source code"></a>
  <a href="https://ragmultipdfchat-gr2krdsjazsyt7wx2umjaq.streamlit.app/"><img src="https://img.shields.io/badge/Live_Demo-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Live demo"></a>
</p>

A Streamlit research assistant for asking questions across multiple PDF documents and inspecting the evidence used to generate answers.

**Key engineering work**
- Built a multi-PDF ingestion pipeline with Unstructured extraction and a PyPDF fallback.
- Preserved source and page metadata through page-aware document processing and chunking.
- Generated normalized embeddings with **BAAI/bge-base-en-v1.5** and stored them in a persistent **ChromaDB** collection.
- Implemented semantic retrieval, relevance checks, and context construction before generation.
- Integrated the **Google Gemini API** for answers grounded in retrieved passages.
- Added source/page evidence inspection and a refusal path for questions without sufficiently relevant evidence.
- Supported document-level replacement and deletion in the vector store.

**Stack:** `Python` · `Streamlit` · `LangChain Core` · `LangChain Text Splitters` · `Sentence Transformers` · `BGE` · `ChromaDB` · `Google Gemini API` · `Unstructured` · `PyPDF`

---

### 2. ML-Based PostgreSQL Query Performance & Index Advisor

<a href="https://github.com/Sagar521121/ML-PostgreSQL-Index-Advisor"><img src="https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source code"></a>

An experimental system investigating whether machine learning can improve the ranking of candidate database indexes using PostgreSQL query-planner information.

**Key engineering work**
- Parsed read-only SQL queries and generated candidate indexes from `WHERE` and `JOIN` predicates using SQLGlot.
- Used **HypoPG** to evaluate hypothetical indexes without physically creating every candidate.
- Extracted **74 planner-derived features** from baseline and hypothetical execution plans.
- Built a frozen **XGBoost** model to predict candidate index benefit and re-rank candidates.
- Compared ML ranking against HypoPG planner-cost ranking and random ranking.
- Added optional physical validation using real query execution measurements.
- Built a test suite for query validation, feature extraction, candidate generation, model inference, and validation safeguards.

**Benchmark and evaluation**
- Workload: Join Order Benchmark (JOB) on the IMDb dataset.
- Final accepted observations: **599**; frozen holdout: **228 observations across 33 queries**.
- Holdout NDCG@3: **0.6185 (XGBoost)**, **0.6701 (HypoPG)**, and **0.5282 (random)**.
- Repository documents **155 passing tests**.

**Research takeaway:** XGBoost learned a useful ranking signal and outperformed random ranking, but did not outperform HypoPG on this workload. Generalization to other database workloads has not yet been established.

**Stack:** `Python` · `PostgreSQL` · `HypoPG` · `XGBoost` · `NumPy` · `Pandas` · `SQLGlot` · `Psycopg` · `Pydantic` · `Streamlit` · `pytest`

---

### 3. AWS Serverless Order Processing System

<a href="https://github.com/Sagar521121/Aws-Serverless-Order-Processing"><img src="https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source code"></a>

An asynchronous, event-driven backend demonstrating reliable order intake and background processing with AWS serverless services.

**Key engineering work**
- Decoupled order intake from background processing using API Gateway, Lambda, and SQS.
- Used DynamoDB for order persistence and conditional state transitions.
- Implemented idempotent request handling with canonical payload hashing.
- Added time-bounded worker leases to reduce duplicate concurrent processing.
- Implemented retry handling and a dead-letter queue for repeatedly failing messages.
- Applied payload validation, precise decimal handling, and least-privilege IAM permissions.
- Added AWS SAM / CloudFormation templates and GitHub Actions CI checks.

**Validation and scope**
- Repository documents **160 offline unit and integration tests passing**.
- CI includes tests, CloudFormation linting, tracked-path checks, and Lambda ZIP verification.
- Fulfillment currently uses a deterministic local simulation. It does not process real payments or allocate physical inventory.
- AWS deployment is manual; automated continuous deployment is not configured.

**Stack:** `Python 3.12` · `AWS Lambda` · `Amazon API Gateway` · `Amazon SQS` · `Amazon DynamoDB` · `AWS IAM` · `AWS SAM` · `CloudFormation` · `GitHub Actions` · `unittest` · `cfn-lint`

---

### 4. E-Commerce Churn Intelligence System

<a href="https://github.com/Sagar521121/Ecommerce-Churn-intelligence"><img src="https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source code"></a>

A machine-learning application designed to predict customer churn and make predictions easier to inspect.

**Documented capabilities**
- Customer churn prediction using a trained machine-learning model.
- Explainable model outputs using **SHAP**.
- **FastAPI** service for prediction requests.
- **Streamlit** dashboard for interactive use.
- Docker and Docker Compose setup for the API and dashboard services.

**Stack:** `Python` · `Pandas` · `NumPy` · `Scikit-learn` · `SHAP` · `FastAPI` · `Uvicorn` · `Streamlit` · `Docker` · `Docker Compose`

---

### 5. AKHAYA | Full-Stack E-Commerce Application

<p>
  <a href="https://github.com/Sagar521121/AKHAYA_UI"><img src="https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source code"></a>
  <a href="https://youtu.be/PaNt5ow4yIs"><img src="https://img.shields.io/badge/Video_Demo-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Video demo"></a>
</p>

A full-stack storefront focused on discovering and purchasing Indian handicrafts and traditional products.

**Documented capabilities**
- Product catalogue, category browsing, filtering, and product details.
- Signup, sign-in, and token-based authenticated operations.
- Cart management, checkout, order creation, and order history.
- REST-style backend endpoints implemented with Supabase Edge Functions and Hono.

**Stack:** `React` · `TypeScript` · `Vite` · `Tailwind CSS` · `Material UI` · `Radix UI` · `React Router` · `React Hook Form` · `Supabase Auth` · `Supabase Edge Functions` · `Hono`

---

## 🧰 Technical Skills

*Project-oriented technology snapshot. Tools are listed where they are represented in my projects; this is not a claim of equal proficiency across every item.*

**Programming languages**

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
</p>

**AI, machine learning & data**

<p>
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/XGBoost-EC6B23?style=flat-square" alt="XGBoost">
  <img src="https://img.shields.io/badge/SHAP-7A3E9D?style=flat-square" alt="SHAP">
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square" alt="Matplotlib">
</p>

**Generative AI & retrieval**

<p>
  <img src="https://img.shields.io/badge/RAG-4455AA?style=flat-square" alt="RAG">
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain">
  <img src="https://img.shields.io/badge/ChromaDB-FF6F61?style=flat-square" alt="ChromaDB">
  <img src="https://img.shields.io/badge/Sentence_Transformers-2A2A2A?style=flat-square" alt="Sentence Transformers">
  <img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Google Gemini">
  <img src="https://img.shields.io/badge/BGE-315E48?style=flat-square" alt="BGE embeddings">
</p>

**Backend, frontend & databases**

<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/DynamoDB-4053D6?style=flat-square&logo=amazondynamodb&logoColor=white" alt="DynamoDB">
  <img src="https://img.shields.io/badge/Hono-E36002?style=flat-square" alt="Hono">
</p>

**Cloud, DevOps & analytics**

<p>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/HypoPG-336791?style=flat-square" alt="HypoPG">
  <img src="https://img.shields.io/badge/SQLGlot-333333?style=flat-square" alt="SQLGlot">
</p>

---

## 📈 GitHub Overview

<p align="center">
  <img height="165" src="https://github-stats-extended.vercel.app/api?username=Sagar521121&show_icons=true&hide_border=true&rank_icon=github" alt="GitHub statistics">
  <img height="165" src="https://github-stats-extended.vercel.app/api/top-langs/?username=Sagar521121&layout=compact&hide_border=true&langs_count=8" alt="Most used languages">
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Sagar521121&hide_border=true" alt="GitHub contribution streak">
</p>

---

## 🤝 Connect

I'm interested in AI engineering, applied machine learning, backend systems, and building useful products.

- **LinkedIn:** [Sagar Mangal](https://www.linkedin.com/in/sagar-mangal-1a8735281/)
- **GitHub:** [@Sagar521121](https://github.com/Sagar521121)

<p align="center"><i>Build thoughtfully. Measure honestly. Keep improving.</i></p>
