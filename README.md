<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Mohamed Hassouna, AI Engineer: LLMs, RAG and Deep Learning" src="assets/banner-light.svg" width="100%">
</picture>

<div align="center">

I build AI systems whose answers can be traced back to evidence, and that refuse when they can't.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-mohhassouna-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohhassouna)
[![Email](https://img.shields.io/badge/Email-mohamad.hassouna%40outlook.com-0078D4?logo=microsoftoutlook&logoColor=white)](mailto:mohamad.hassouna@outlook.com)

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <img alt="Highlights: 97.17% test accuracy on SentinelAI; 12,397 security records; 3rd of 114 teams at IEEE AI Model Hackathon 1.0; 313 people taught" src="assets/stats-light.svg" width="100%">
</picture>

---

## About me

- 🎓 B.Sc. Computer Science, Artificial Intelligence & Data Science, Tafila Technical University (2026)
- 🧠 I work with LLMs, NLP and deep learning in Python: retrieval, grounding and output validation
- 🛡️ My graduation project was the AI engine of a SIEM detection-engineering platform
- 🏥 I want to bring verifiable, trustworthy AI to high-stakes fields such as healthcare and security
- 🧑‍🏫 I've taught IT, data and AI to more than 300 young people as a volunteer

---

## Featured projects

### 🛡️ [ODOSIAN Shield, AI Engine](https://github.com/MohHassoun/odosian-ai-engine)
An AI reasoning engine for detection engineering. It analyzes, enhances and generates SIEM detection rules, and refuses any answer it cannot trace back to evidence.

- Hybrid retrieval (BM25 + knowledge-graph traversal) over **12,397 security records** from MITRE ATT&CK, Sigma, Elastic rules, ECS and LOLBAS
- **NDCG@10 0.649 · MRR 0.820 · P@1 0.800**, a **+0.257 P@1** gain over the BM25 baseline
- A verification layer of **six deterministic checkers**: no fabricated security identifier across 66 verified claims
- FastAPI microservice with typed Pydantic contracts; deterministic stages run in **27 ms**

```mermaid
flowchart LR
    R["Detection rule<br/>Elastic · Sigma"] --> H["Hybrid retrieval<br/>BM25 + knowledge graph"]
    K[("12,397 records<br/>ATT&CK · Sigma · ECS · LOLBAS")] --> H
    H --> C["Context package"]
    C --> L["LLM<br/>analyze · enhance · generate"]
    L --> V{"6 deterministic<br/>checkers"}
    V -->|verified| A["✅ Answer + evidence"]
    V -->|not verified| X["⛔ Refuse"]
```

`Python` `FastAPI` `Pydantic` `GraphRAG` `Gemini / OpenAI / Anthropic APIs`
Related: [odosian](https://github.com/MohHassoun/odosian) (web app) · [odosian-stack](https://github.com/MohHassoun/odosian-stack) (Kubernetes + Elastic SIEM deployment) · [kubevision](https://github.com/MohHassoun/kubevision) (live cluster viewer)

<table>
<tr>
<td width="50%" valign="top">

### 🎥 [SentinelAI](https://github.com/MohHassoun/SentinelAI-Violence-Detection)
**Violence detection in video**

EfficientNetB0 reads each frame; a Bidirectional LSTM reads how it moves. Picked after benchmarking ResNet50 (78%) and MobileNetV2 (95%).

- **97.17% test accuracy** · 0.97 F1 on 600 held-out videos
- Half the training memory via mixed precision and lazy loading
- Flask dashboard with instant **Telegram alerts**

`TensorFlow` `Keras` `OpenCV` `Flask`

</td>
<td width="50%" valign="top">

### 🌐 [Ruwwad Al-Tanmia Websites](https://github.com/MohHassoun/ruwwad-tafila)
**Two bilingual Arabic (RTL) production sites, built solo**

Designed, built and deployed end to end, then handed over to non-technical staff who update them without touching code.

- Next.js + TypeScript, deployed on Netlify
- Google Apps Script pipeline that collects form responses with no manual data entry

`Next.js` `TypeScript` `Tailwind CSS` `Netlify`

</td>
</tr>
</table>

---

## Tech stack

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=mysql&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)

**AI, ML & LLMs**
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-1f6feb)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)

**Backend & Web**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?logo=pydantic&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

**Tools & Platforms**
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?logo=kaggle&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?logo=netlify&logoColor=white)

---

## Achievements

- 🥉 **3rd place overall**, IEEE AI Model Hackathon 1.0, among 114 teams and 470 participants from 25 Jordanian universities (Team Data Storm)
- 🏆 **Best solution in the Sentiment Analysis Challenge** at the same hackathon

## Experience

- **Digital Fluency Volunteer**, Ruwwad Al-Tanmia, Tafila (Oct 2024 – Sep 2026)
  64 sessions on IT, data and AI for 313 participants, plus an Arduino and robotics course for ages 12–17
- **Intern, Computer & IT Center**, Tafila Technical University (Feb 2026 – Jul 2026)

## Certifications

- Data Analytics & Business Intelligence Technology: Data Analyst and Business Analyst tracks, Al Hussein Technical University (Dec 2025)
- Train-the-Trainer (TOT), M3aarf (Oct 2026)

---

<div align="center">

🇯🇴 Arabic (native) · English (professional working proficiency)

</div>
