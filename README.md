<h1 align="center">Hi, I'm Saransh Tripathi 👋</h1>
<p align="center">
  <b>AI/ML Engineer (entry-level) · Full-stack developer · Gurugram, India</b><br/>
  I build practical LLM features on top of solid backend engineering, and I write up what I learn.
</p>

<p align="center">
  <a href="https://linkedin.com/in/saransh-tripathi"><img src="https://img.shields.io/badge/LinkedIn-saransh--tripathi-0A66C2?logo=linkedin&logoColor=white"/></a>
  <a href="mailto:saranshtripathi27@gmail.com"><img src="https://img.shields.io/badge/Email-saranshtripathi27%40gmail.com-D14836?logo=gmail&logoColor=white"/></a>
</p>

---

## 🧭 About me

- 🎓 B.Sc. (Hons. with Research) in Information Technology, AKS University, Satna: **CGPA 9.07/10**
- 🤖 Python + LLM integration (Gemini API), structured JSON extraction, REST microservices
- 🧪 Published my undergraduate research on depression detection from text (IJRDET, June 2026)
- 🧑‍🏫 Taught Python and Intro-to-AI workshops to freshers and led them to **250+ Microsoft Learn certifications**
- 📚 Currently learning: **RAG** (chunking, embeddings, vector search, reranking) and **SQL agents** (text-to-SQL with tool-calling)

---

## 🛤️ My journey: from web developer to AI engineer

| Stage | What happened | What I took from it |
|---|---|---|
| **School** | Studied PCB (Physics, Chemistry, Biology), then switched to IT | Comfortable with experiments and evidence |
| **B.Sc. IT (2022–2026)** | Python, databases, web development; chose the Hons. with Research track | Learned to measure things, not just build them |
| **Web development** | React, Next.js, Node/Express, NestJS, MongoDB, PostgreSQL, JWT auth | A solid backend and API foundation, which is what AI features sit on |
| **First real AI integration** | Built a resume-parsing service: Python microservice calls the **Gemini API** and returns **structured JSON** that auto-fills an ATS builder | LLM output is only useful once it's constrained, validated and wired into a real system |
| **Serenity Space** | Built a mental-health app: breathing and grounding exercises, content cards, and a **Gemini-powered chat** whose responses recommend cards and exercises | Prompt design and product design are one problem |
| **Research** | Compared **Logistic Regression vs XGBoost** on 7,731 Reddit posts with TF-IDF features | Be honest about limits: subreddit-derived labels can flatter accuracy |
| **Now** | Closing the gap on RAG and agentic workflows | Build it, then write about it |

---

## 🧱 Things I've built

### 📄 AI resume parser (Insightful Technologies, 2024–2025)
React upload → Cloudinary storage → **Python microservice → Gemini API** → fixed-schema **JSON** → ATS resume builder (MongoDB-backed backend).
`Python` `Gemini API` `REST` `MongoDB` `React` `Postman`
<!-- add repo link here if public -->

### 🌿 Serenity Space: mental-health companion app
Breathing exercises for stress, grounding exercises for anxiety, and a Gemini chat whose output drives recommendations to in-app cards and exercises.
`Gemini API` `Prompt engineering`
<!-- add repo link and tech stack here -->

### 💰 Amanat: personal-finance app (FIA Technology Services, 2025)
React dashboard (budget, income, expense modules on live REST APIs) plus core Flutter screens, with multilingual support.
`React` `Flutter` `REST`

### 🏡 Homestay websites (volunteer)
Built and launched [maatilivingcommunity.com](https://maatilivingcommunity.com) and [thestoneheritage.in](https://thestoneheritage.in) for two homestays in Uttarakhand.

---

## 🔬 Research

**Comparative Analysis of Logistic Regression and XGBoost for Depression Detection from Reddit Posts**
*S. Tripathi, P. Singh, N. Tripathi, International Journal of Recent Development in Engineering and Technology (IJRDET), Vol. 15, Issue 06, June 2026.*

| Model | Accuracy | ROC-AUC | Precision (depressive) | Recall (depressive) | F1 |
|---|---|---|---|---|---|
| Logistic Regression | 94.44% | 0.986 | 0.97 | 0.91 | 0.94 |
| XGBoost | 94.70% | 0.981 | 0.99 | 0.91 | 0.94 |

- **Data:** 7,731 posts (3,831 depressive / 3,900 control); stratified 80:20 split, `random_state=42`
- **Pipeline:** URL/HTML/username cleaning → stopword removal (negations kept) → lemmatization → TF-IDF → classifiers
- **Takeaway:** a 0.26-point gap between models suggests the **feature representation mattered more than the algorithm**
- **Limits I state openly:** labels come from subreddit membership, not clinical diagnosis; sarcasm and single-platform bias are not handled

I also authored a review article on AI-based depression detection (classical ML, transformers, multimodal fusion, explainable AI, LLMs).

---

## 🛠️ Tech stack

**GenAI & ML:** ![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/-scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![XGBoost](https://img.shields.io/badge/-XGBoost-189AB4) ![Gemini](https://img.shields.io/badge/-Gemini_API-4285F4?logo=googlegemini&logoColor=white) ![pandas](https://img.shields.io/badge/-pandas-150458?logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/-NumPy-013243?logo=numpy&logoColor=white)

**Backend:** ![FastAPI](https://img.shields.io/badge/-FastAPI-009688?logo=fastapi&logoColor=white) ![Node.js](https://img.shields.io/badge/-Node.js-339933?logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/-Express-000000?logo=express&logoColor=white) ![NestJS](https://img.shields.io/badge/-NestJS-E0234E?logo=nestjs&logoColor=white)

**Frontend:** ![React](https://img.shields.io/badge/-React-61DAFB?logo=react&logoColor=black) ![Next.js](https://img.shields.io/badge/-Next.js-000000?logo=nextdotjs&logoColor=white) ![Flutter](https://img.shields.io/badge/-Flutter-02569B?logo=flutter&logoColor=white)

**Data & infra:** ![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/-MongoDB-47A248?logo=mongodb&logoColor=white) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/-Redis-DC382D?logo=redis&logoColor=white) ![Docker](https://img.shields.io/badge/-Docker-2496ED?logo=docker&logoColor=white) ![AWS](https://img.shields.io/badge/-AWS-232F3E?logo=amazonaws&logoColor=white)

---

## 🎯 Currently working on

- [ ] A **PDF RAG assistant**: chunking, embeddings, vector index, top-k retrieval, grounded answers
- [ ] A **text-to-SQL agent** over a sample Postgres database: schema-aware prompts, read-only role, query validation, retry on error
- [ ] Writing short notes on what worked and what didn't

---

## 🤝 Mentoring

I enjoy making hard things simple. I've run Python and Intro-to-AI workshops for freshers and helped them reach **250+ Microsoft Learn certifications**. If you're starting out in AI or web dev, feel free to reach out.

<p align="center"><i>Always happy to talk about LLM integration, backend design, or breaking into AI as a fresher.</i></p>
