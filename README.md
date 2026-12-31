<div align="center">

# Hemanth Kumar S

### AI Engineer · Agentic AI · RAG · Voice Agents · Scientific ML

B.Tech AI & Data Science @ SIMATS Engineering, Chennai · CGPA 9.60/10 (top of cohort)

I build AI systems that are **measured, not just demoed**: agents whose decisions are made by
tested rules, retrieval pipelines with ablations, and models that recover equations you can check by hand.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hemanth-kumar-s-b02561228/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:venki009512@gmail.com)
![Open to internships](https://img.shields.io/badge/Open_to-AI%2FML%20%26%20Data%20internships-2ea44f?style=for-the-badge)

</div>

---

## 🚀 Featured work

### 📞 [VisitSure](https://github.com/HemanthKumar9512/VisitSure): voice AI agent for repair-visit confirmation

[![Live demo](https://img.shields.io/badge/Live_demo-visitsure--q9od.onrender.com-46E3B7?style=flat-square&logo=render&logoColor=white)](https://visitsure-q9od.onrender.com)

<img align="right" width="300" src="https://github.com/HemanthKumar9512/VisitSure/raw/main/docs/images/laptop.png" alt="VisitSure control room after a simulated day"/>

Calls tomorrow's customers in **English, Hindi and Hinglish**, confirms who will be home,
refills cancelled slots from a waiting list, and hands safety risks to a person.

- **The model understands, rules decide, the database enforces:** a LangGraph flow of calling, detail and decision agents; Gemini only extracts JSON, and plain Python policy picks every action
- **Zero double bookings by design:** a PostgreSQL partial unique index rejects a second booking for the same technician and slot, even under simultaneous requests
- **Measured:** 8 of 8 required scenarios pass with the real model, **93 automated tests**, 39 of 40 replies extracted with every field right, 3 of 3 danger reports caught
- **Full simulated day:** 14 calls, 9 confirmed, 3 cancelled slots refilled, 0 double bookings

`LangGraph` `Gemini` `FastAPI` `React` `PostgreSQL` `MongoDB` `RAG` `Docker`

<br clear="right"/>

### ⚖️ [TaxMitra](https://github.com/HemanthKumar9512/TaxMitra): agentic RAG for Indian GST & income tax

[![Live demo](https://img.shields.io/badge/Live_demo-taxmitra.streamlit.app-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://taxmitra.streamlit.app/)

An assistant that answers only from **31 official government PDFs (1,405 chunks)**, cites the
document and page for every claim, and refuses when the documents don't hold the answer.

- **Hybrid retrieval:** bge-small dense + BM25, fused with RRF, reranked by a bge cross-encoder
- **Measured gain:** reranking raised **Hit@5 from 82.9% (vector only) to 94.3%**, and MRR@5 from 0.655 to 0.784, on a hand-verified 40-question eval set
- **Agent guardrails:** LangGraph loop with a hard tool budget; invented citations are stripped automatically; safe AST calculator (no `eval`)
- **Production habits:** FastAPI + Streamlit, Docker Compose, structured logs, 52 offline tests, CI

`LangGraph` `Qdrant` `sentence-transformers` `FastAPI` `Gemini / Groq` `Docker` `pytest`

<br/>

### ⚛️ [PhysLaws](https://github.com/HemanthKumar9512/PhysLaws): discovering physical laws from raw video

[![Live demo](https://img.shields.io/badge/Live_demo-physlaws.onrender.com-46E3B7?style=flat-square&logo=render&logoColor=white)](https://physlaws.onrender.com)

<img align="right" width="230" src="https://github.com/HemanthKumar9512/PhysLaws/raw/main/precomputed/pendulum/rollout.gif" alt="PhysLaws pendulum rollout"/>

Give it a video of a moving object. It tracks the object, learns the dynamics with a neural ODE,
and outputs the **governing equation in physical units**, with no labels.

- Recovered the **exact terms of the true law in 7 of 7 benchmark systems** (pendulum, spring, damped spring, Kepler orbits, two-body gravity)
- Coefficient error from **0.06%** (inverse-square orbit) to **3.1%** (two bodies); pendulum: `θ̈ = −9.80 sin θ` (0.10%)
- Symmetry-constrained sparse regression, a differentiable RK4 integrator, bootstrap confidence intervals and held-out forecasting

`PyTorch` `Neural ODE` `SINDy` `OpenCV` `FastAPI`

<br clear="right"/>

### 🎓 [EduVerse AI](https://github.com/HemanthKumar9512/Eduverse-Application): multi-agent LLM learning platform

[![Live demo](https://img.shields.io/badge/Live_demo-eduverse--application.vercel.app-000000?style=flat-square&logo=vercel&logoColor=white)](https://eduverse-application.vercel.app)

A learning platform where one FastAPI backend routes each request to the right specialist agent.

- **10 specialised Gemini agents:** RAG tutor, document Q&A, career matcher, research-gap analyser and more
- **RAG over your own PDFs:** upload, chunk, embed and search, with a TF-IDF fallback that fits a 512 MB free-tier server
- **Production basics:** SSE streaming to a Next.js UI, JWT auth, SQLite/PostgreSQL switching, Render + Vercel deploys

`FastAPI` `Gemini` `RAG` `JWT` `Next.js`

<br/>

### 👁️ [OMNIVIS](https://github.com/HemanthKumar9512/OMNIVIS-App): real-time computer vision service

[![Live demo](https://img.shields.io/badge/Live_demo-omnivis.onrender.com-46E3B7?style=flat-square&logo=render&logoColor=white)](https://omnivis.onrender.com)

Point a camera at a scene and watch detections update live in the browser.

- **Real-time pipeline:** camera frames stream over WebSockets to a FastAPI backend running YOLOv8 detection and tracking
- **Live dashboard:** results render on a React canvas with FPS, latency and detection charts
- **Ops-ready:** Docker Compose stack with NGINX and Prometheus metrics

`YOLOv8` `OpenCV` `WebSockets` `Docker` `Prometheus`

---

## 💼 Experience

**Machine Learning Intern · Istudio Technologies** (Remote, Feb–Apr 2026)
Raised classification accuracy by ~15% across 3 production datasets by rebuilding feature-engineering pipelines, and deployed 2 models to GCP and Oracle Cloud as REST APIs.

## 🏆 Highlights

- 🥉 3rd place (₹10,000), Tech Devarena 24-hour national hackathon (200+ teams)
- 🌏 14th of 70 shortlisted teams (500+ applicants), International Protothon, DSU Bengaluru
- 📜 Oracle Cloud Infrastructure Generative AI Professional · NPTEL Deep Learning (IIT Ropar)

---

## 🧰 Tech stack

<p align="left">
  <img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,sklearn,opencv,fastapi,react,postgres,mongodb,docker,gcp,git,github,linux,ts,cpp&perline=16" alt="Tech stack icons"/>
</p>

| Area | Tools |
|---|---|
| **LLMs & agents** | LangGraph, LangChain, RAG (hybrid search, reranking), Gemini, Groq, structured output, human-in-the-loop handoff, LLM-as-judge evaluation |
| **ML / DL** | PyTorch, TensorFlow, scikit-learn, neural ODEs, sparse regression (SINDy), YOLOv8, OpenCV |
| **Data & retrieval** | PostgreSQL, MongoDB, Qdrant, sentence-transformers, BM25, cross-encoders |
| **Engineering** | FastAPI, React, Docker, GitHub Actions, pytest, Render, GCP, Oracle Cloud |
