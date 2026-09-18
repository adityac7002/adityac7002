<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=soft&color=0:1a1a1a,100:2d2d2d&height=200&section=header&text=Aditya%20Chauhan&fontSize=58&fontColor=f5f5f5&fontAlignY=38&desc=B.Tech%20Chemical%20Engineering%2C%20IIT%20Guwahati%20%C2%B7%20Building%20AI-driven%20systems&descAlignY=58&descSize=18&descColor=cfcfcf" alt="Aditya Chauhan" />

[![Email](https://img.shields.io/badge/Email-adityac7002%40iitg.ac.in-1a1a1a?style=flat-square&logo=gmail&logoColor=white)](mailto:adityac7002@iitg.ac.in)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-thisisadityachauhan-1a1a1a?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/thisisadityachauhan)
[![Portfolio](https://img.shields.io/badge/Portfolio-adityac7002.github.io-1a1a1a?style=flat-square&logo=googlechrome&logoColor=white)](https://adityac7002.github.io/Portfolio)

</div>

---

## About

I'm a Chemical Engineering undergrad at IIT Guwahati who spends most of his time on the other side of the stack — building the AI and data systems my degree doesn't teach. That pull started with hackathons: turning satellite imagery, transaction graphs, and behavioral data into working products in 36–72 hour sprints, and it stuck because I like the specific kind of problem these systems pose — noisy data, shifting labels, and models that have to actually work under a demo clock.

More recently I've been working in the GenAI and agentic space — LangChain and LangGraph for multi-step LLM pipelines, retrieval-augmented generation, and orchestrating models from Groq, Gemini, and local Llama runs through Ollama — moving past single-prompt chatbots toward systems that plan, retrieve, and act.

---

## Projects

### [TRINETRA — Assume-Breach Banking Fraud Defense](https://github.com/adityac7002/SBIFINNOVATION)
![Finalist](https://img.shields.io/badge/PSB_Finnovation_%28SBI%29-National_Finalist-1a1a1a?style=flat-square)
built with a 2-person team

A security companion for SBI YONO users, built on one premise: assume the device is already compromised, and verify continuously instead of trusting once. A dual-trigger pipeline (filesystem watcher + OS install broadcast) catches sideloaded fake-banking APKs the moment they land — local certificate and permission checks fire in milliseconds, then a 5-engine cloud pipeline (YARA, Androguard, APKiD, a trained classifier, MITRE-mapped capability detection) confirms the verdict. A separate on-device layer reasons from accelerometer and gyroscope noise to tell a human hand from a remote-control session, entirely offline. Around that core sit multilingual (English/Hindi/Hinglish) SMS-fraud detection, live Certificate Transparency log lookups for phishing links, a RAG-based support assistant grounded in the project's own docs, and Twilio-powered voice/WhatsApp channels for reaching someone with no app installed — all fronted by a FastAPI service mesh and backed by 23 backend and 6 mobile test files.

`Flutter` `Kotlin` `FastAPI` `PostgreSQL` `Supabase` `RAG` `Groq API`

### [AGROW — Multimodal Crop Health Platform](https://github.com/adityac7002/AGROW_SIH)
![Winner](https://img.shields.io/badge/SIH_2025-Winner-1a1a1a?style=flat-square)
built with a 6-person team · Aug–Dec 2025

An early-warning system for crop stress, built for the national hackathon final. Fuses Sentinel-1 SAR and Sentinel-2 optical imagery with live sensor telemetry into 10m-resolution analysis patches, forecasts 90-day risk with a 3-tier N-HITS engine (~50x faster to train), and classifies ground-level stress severity with a 3D CNN + BiLSTM model. A 4-stage LLM pipeline (Groq, Gemini) turns the raw output into plain-language advisories delivered over live telemetry.

`Python` `PyTorch` `FastAPI` `Groq API` `Gemini API` `Sentinel-1/2` `N-HITS`

### [Project Aurora — Self-Learning Notification Orchestrator](https://github.com/adityac7002/Speakx_Aurora)
Built for Kriti 2026, IIT Guwahati's AI/ML competition · Feb–Mar 2026

A notification engine that plans its own strategy and then learns from what happens. A Python/Pandas pipeline segments users into 14 behavioral cohorts and scores churn per segment; a Llama 3.2 model, run locally via Ollama and grounded in a knowledge base of Octalysis gamification principles, drafts bilingual, localized message templates. A deterministic scheduler caps sends at 3–9 messages/day with guardrails against runaway automation, and a feedback loop ingests click-through data to keep refining campaigns.

`Python` `Pandas` `Llama 3.2` `Ollama` `RAG` `CLI`

### [FundLens — AML Fund Flow Tracker](https://github.com/adityac7002/Union_Bank) · [Live demo](https://union-bank-chi.vercel.app/)
![Finalist](https://img.shields.io/badge/iDEA_2.0_%28Union_Bank%29-National_Finalist-1a1a1a?style=flat-square)
built with a 4-person team · Mar–May 2026

An anti-money-laundering investigation platform that turns 5M+ raw transactions into a 512K-node graph and hunts for five FATF-aligned laundering typologies — structuring, layering, round-tripping, dormant reactivation, and mule networks — through an O(n log n) graph engine. A hybrid XGBoost + GraphSAGE model, trained on SMOTE-balanced data across 25+ engineered features, scores accounts at 0.88+ AUC and 87%+ recall, with SHAP explanations attached to every alert. The FastAPI + PostgreSQL backend and AI copilot cut alert fatigue by 98.4% and can auto-draft suspicious transaction reports.

`Python` `NetworkX` `XGBoost` `GraphSAGE` `SHAP` `FastAPI` `PostgreSQL`

### [GradeOps](https://github.com/adityac7002/GradeOps)
Work-in-progress experiment in OCR-based exam grading — FastAPI, React, Docker.

---

## Achievements

| | |
|---|---|
| **Smart India Hackathon 2025** | Winner — top team among 6,500+ institutions, 68,000+ teams nationwide |
| **PSB Finnovation, SBI** | National Finalist — Top 12 of 500+ teams |
| **iDEA Hackathon, Union Bank of India** | National Finalist — advanced from Top 100 of 1,500+ teams |
| **Codeforces** | Max rating 1389 ([@artoonicpp](https://codeforces.com/profile/artoonicpp)) |

---

## Tech Stack

**Languages**

<picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cpp,py,c,kotlin&theme=dark"><img src="https://skillicons.dev/icons?i=cpp,py,c,kotlin&theme=light" alt="C++, Python, C, Kotlin" /></picture>
&nbsp;`SQL`

**Machine Learning & Data**

<picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=pytorch,sklearn&theme=dark"><img src="https://skillicons.dev/icons?i=pytorch,sklearn&theme=light" alt="PyTorch, Scikit-learn" /></picture>
&nbsp;`XGBoost` `Pandas` `NumPy` `SHAP` `NetworkX` `GraphSAGE`

**GenAI & Agentic Systems** &nbsp; `LangChain` `LangGraph` `RAG` `Groq API` `Gemini API` `Ollama` `Prompt Engineering`

**Mobile & Backend**

<picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=flutter,fastapi,postgres,docker,git&theme=dark"><img src="https://skillicons.dev/icons?i=flutter,fastapi,postgres,docker,git&theme=light" alt="Flutter, FastAPI, PostgreSQL, Docker, Git" /></picture>
&nbsp;`Supabase` `Hugging Face Spaces`

---

## GitHub Activity

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=adityac7002&layout=compact&hide_border=true&langs_count=6&bg_color=00000000&title_color=f5f5f5&text_color=cfcfcf">
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=adityac7002&layout=compact&hide_border=true&langs_count=6&bg_color=ffffff00&title_color=1a1a1a&text_color=333333" alt="Most-used languages across my repositories" width="360" />
</picture>

---

<div align="center">

Open to conversations about AI systems, hackathons, or how a Chemical Engineer ended up here.

<img width="100%" src="https://capsule-render.vercel.app/api?type=soft&color=0:2d2d2d,100:1a1a1a&height=100&section=footer" alt="" />

</div>
