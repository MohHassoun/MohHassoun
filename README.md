<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Mohamed Hassouna, AI Engineer: LLMs, RAG and Deep Learning" src="assets/banner-light.svg" width="100%">
</picture>

<div align="center">

**I build AI systems whose answers can be traced back to evidence, and that refuse when they can't.**

<a href="https://www.linkedin.com/in/mohhassouna"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/btn-linkedin-dark.svg">
  <img alt="Connect on LinkedIn" src="assets/btn-linkedin-light.svg" height="48">
</picture></a>
<a href="mailto:mohamad.hassouna@outlook.com"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/btn-email-dark.svg">
  <img alt="Email me" src="assets/btn-email-light.svg" height="48">
</picture></a>
<a href="https://github.com/MohHassoun?tab=repositories"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/btn-repos-dark.svg">
  <img alt="Browse projects" src="assets/btn-repos-light.svg" height="48">
</picture></a>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <img alt="Highlights: 97.17% test accuracy on SentinelAI; 12,397 security records; 0.800 precision at 1 for ODOSIAN retrieval; 313 people taught" src="assets/stats-light.svg" width="100%">
</picture>

<table>
<tr>
<td width="50%" valign="top">

### 🧩 What I build

- **Grounded LLM systems**: retrieval, context building and output validation
- **Hybrid retrieval**: BM25 + knowledge graphs, measured with NDCG, MRR and P@k
- **Deep learning for vision**: CNN + Bi-LSTM video models, from training to alerts
- **Typed AI services**: FastAPI and Pydantic APIs that are easy to trust and test

</td>
<td width="50%" valign="top">

### 🎯 Where I'm heading

- Verifiable, trustworthy AI for **high-stakes fields** such as healthcare and security
- Evaluation-driven RAG: every claim traceable to its source
- Shipping AI to production with Docker and Kubernetes
- Teaching others to use AI well (TOT certified, 313 learners so far)

</td>
</tr>
</table>

## 🧠 AI engineering

<a href="https://github.com/MohHassoun/odosian-ai-engine"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/cover-odosian-dark.svg">
  <img alt="ODOSIAN Shield AI engine: 8-stage grounded pipeline. P@1 0.800, MRR 0.820, NDCG@10 0.649, grounded in 12,397 evidence records" src="assets/cover-odosian-light.svg" width="100%">
</picture></a>

**ODOSIAN Shield · the AI engine** · Graduation project, team of 4 · **I designed and built the AI engine end to end.**
A FastAPI microservice that **analyzes, enhances and generates SIEM detection rules**. Hybrid **GraphRAG** (BM25 + a knowledge graph) grounds the LLM in 12,397 records from MITRE ATT&CK, Sigma, Elastic, ECS and LOLBAS. A 9-section context package is checked *before* any model call, and six validation gates (structure, evidence, uncertainty, rule integrity, security, provenance) turn any unsupported answer into a typed refusal. Retrieval beat the BM25 baseline by **+0.257 P@1**, and the deterministic stages run in **27 ms**.

`Python` `FastAPI` `Pydantic` `Gemini · OpenAI · Anthropic` `SSE streaming` `pytest` `mypy --strict` `Docker` `Kubernetes`

<details>
<summary><b>How the engine works</b></summary>
<br>

```mermaid
flowchart LR
    R["Detection rule<br/>KQL · EQL · Sigma"] --> P["Parse + extract<br/>entities"]
    P --> M["Map to<br/>ATT&CK · ECS"]
    M --> H["Hybrid retrieval<br/>BM25 + knowledge graph"]
    K[("12,397 records<br/>ATT&CK · Sigma · Elastic · LOLBAS")] --> H
    H --> C["9-section<br/>context package"]
    C --> L["LLM reasoning<br/>Gemini · GPT · Claude"]
    L --> V{"6 validation<br/>gates"}
    V -->|verified| A["✅ Answer + evidence"]
    V -->|unsupported| X["⛔ Typed refusal"]
```

</details>


> The engine is a standalone FastAPI service that I built. The ODOSIAN web platform (UI, rule management, MITRE matrix, Elastic integration) was built by my teammate [MohdAlkafaween](https://github.com/MohdAlkafaween) and calls this engine over HTTP.

[AI engine (my work) →](https://github.com/MohHassoun/odosian-ai-engine) · [Full ODOSIAN platform →](https://github.com/MohdAlkafaween/odosian) · [Deployment →](https://github.com/MohHassoun/odosian-stack)

<br>

<a href="https://github.com/MohHassoun/SentinelAI-Violence-Detection"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/cover-sentinel-dark.svg">
  <img alt="SentinelAI: 20-frame clips through EfficientNetB0 and a Bi-LSTM; alert above P 0.70. EfficientNetB0 97.17% vs MobileNetV2 95.17% and ResNet50 78.17%; F1 0.97 on 600 test videos" src="assets/cover-sentinel-light.svg" width="100%">
</picture></a>

**SentinelAI · violence detection in video** · Each 20-frame clip goes through **EfficientNetB0 + a Bi-LSTM**, picked after benchmarking ResNet50 (78.17%) and MobileNetV2 (95.17%). It reached **97.17% accuracy and 0.97 F1** on 600 held-out videos. A 42 GB dataset trained inside a 30 GB RAM limit thanks to lazy loading and mixed precision on 2× T4 GPUs, and a Flask dashboard sends **Telegram alerts** when P(violence) > 0.70.

`TensorFlow` `Keras` `OpenCV` `Flask` · [Repository →](https://github.com/MohHassoun/SentinelAI-Violence-Detection)

## 🌐 Web & APIs

<table>
<tr>
<td width="50%" valign="top">

<a href="https://le3bahwetqalbatjad.netlify.app/"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/cover-le3bah-dark.svg">
  <img alt="Game Turned Real: live Arabic awareness website, 378 teens in 12 locations" src="assets/cover-le3bah-light.svg" width="100%">
</picture></a>

**Game Turned Real · لعبة وقلبت جد** · A live Arabic website for a digital-safety initiative that reached **378 teens in 12 locations**.

`HTML` `CSS` `JavaScript` `Netlify` · [Visit the site →](https://le3bahwetqalbatjad.netlify.app/)

</td>
<td width="50%" valign="top">

<a href="https://github.com/MohHassoun/odosian-ai-engine"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/cover-engine-dark.svg">
  <img alt="ODOSIAN AI engine API streaming its eight stage events, then a validated result; uncited claims are refused with HTTP 422" src="assets/cover-engine-light.svg" width="100%">
</picture></a>

**ODOSIAN AI Engine · live API** · The engine I built runs as a **FastAPI** service. Every stage streams to the client over **Server-Sent Events**, and an answer with any uncited claim comes back as a typed **HTTP 422** refusal.

`FastAPI` `SSE` `Pydantic` `Docker` · [Repository →](https://github.com/MohHassoun/odosian-ai-engine)

</td>
</tr>
</table>

## 🧭 Journey

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/timeline-dark.svg">
  <img alt="Journey from 2023 to 2026: CS degree, volunteering, IEEE hackathon, SentinelAI, HTU certificates, ODOSIAN Shield, graduation, TOT" src="assets/timeline-light.svg" width="100%">
</picture>

## 🏆 Recognition

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/recognition-dark.svg">
  <img alt="Recognition: 3rd of 114 teams and best sentiment analysis solution at IEEE AI Model Hackathon 1.0; 64 sessions taught; 4 certifications" src="assets/recognition-light.svg" width="100%">
</picture>

## 🛠️ Toolbox

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/toolbox-dark.svg">
  <img alt="Languages: Python, TypeScript, JavaScript, SQL, PHP, C++. AI and ML: TensorFlow, Keras, scikit-learn, OpenCV, pandas, NumPy, Jupyter, Kaggle. LLMs and retrieval: OpenAI, Anthropic, Gemini, RAG, knowledge graphs, BM25, ranking metrics, prompts. Backend and web: FastAPI, Flask, Pydantic, pytest, Next.js, React, Tailwind, Postman. DevOps: Docker, Kubernetes, Helm, Elastic, Git, GitHub, Linux, Netlify" src="assets/toolbox-light.svg" width="100%">
</picture>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg">
  <img alt="Let's build AI you can trust. Open to AI engineering roles, remote or relocation." src="assets/footer-light.svg" width="100%">
</picture>

<div align="center">
<br>

<a href="https://www.linkedin.com/in/mohhassouna"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/btn-linkedin-dark.svg">
  <img alt="Connect on LinkedIn" src="assets/btn-linkedin-light.svg" height="48">
</picture></a>
<a href="mailto:mohamad.hassouna@outlook.com"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/btn-email-dark.svg">
  <img alt="Email me" src="assets/btn-email-light.svg" height="48">
</picture></a>
<a href="https://github.com/MohHassoun?tab=repositories"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/btn-repos-dark.svg">
  <img alt="Browse projects" src="assets/btn-repos-light.svg" height="48">
</picture></a>

<br><br>
<sub>🇯🇴 Arabic (native) · English (professional) · Tafila, Jordan</sub>

</div>
