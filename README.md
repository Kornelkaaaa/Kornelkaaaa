<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:6D28D9,50:7C3AED,100:4F46E5&height=200&section=header&text=Kornelia%20Buszka&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=AI%20Agents%20%C2%B7%20Data%20%C2%B7%20Automation%20for%20Real%20Teams&descAlignY=58&descSize=18" />

**MIS + Applied AI & Data Analytics @ West Virginia University · Graduating May 2027**

I build AI agents and data tools that people actually use at work, and I sit with those people while I build them.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/kornelia-buszka)
[![YouTube](https://img.shields.io/badge/YouTube-Watch-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@kornelia_buszka)
<img alt="Open to AI deployment, FDE and data roles in 2027" src="https://img.shields.io/badge/Open%20to-AI%20deployment%20%7C%20FDE%20%7C%20Data%20roles%202027-7C3AED?style=for-the-badge" />

</div>

---

## 🧠 About

- 🤖 Shipped a **production AI agent** (Copilot Studio + Power Automate) for a manufacturer: **83% less time** finding information during audits
- 📊 Build **data pipelines and dashboards** for real clients through **Data Driven WV** (Lewis Fellow)
- 🧪 Machine learning projects on **NASA solar data** and on **5 years of my own training data** as a former Division I swimmer
- 🔐 Minor in Business Cybersecurity · Cyber Resilience Fellow
- 🎓 Break Through Tech Fellow (Agentic AI, 2027) · Harvard WECode 2027 Tech Fellow · VP of WVU's MIS Association

---

## 🚀 Featured Projects

<details open>
<summary><b>☀️ Predicting Geomagnetic Storms from NASA Data (BUDA 460)</b></summary>

<br/>

Can public NASA data warn businesses **48 hours** before a geomagnetic storm? Only 6.3% of days come before a storm, so every model is judged on storms caught and PR-AUC, never accuracy.

| Aspect | Detail |
|---|---|
| **Data** | NASA DONKI solar events + ~12,000 NASA Helioviewer solar images |
| **Models** | Logistic regression · XGBoost · 1D-CNN · LSTM · image CNN (ResNet-18) · **CNN + LSTM fusion** |
| **Result** | Fusion model caught **91 of 149 storms** (PR-AUC 0.248 vs 0.104 random); adding images raised PR-AUC from 0.20 to 0.25 |
| **Business angle** | With example costs, **32% lower storm cost** than no warning |
| **Repository** | [View on GitHub →](https://github.com/Kornelkaaaa/BUDA460_NASA_project) |

</details>

<details open>
<summary><b>🏊 Does My Training Predict My Race Times? (BUDA 451)</b></summary>

<br/>

690 heart-rate-tracked workouts + 109 races from my own swimming career, compared with published taper studies of elite swimmers.

| Aspect | Detail |
|---|---|
| **Methods** | Bootstrap confidence intervals · K-means · decision trees · neural network (MLP) · leave-one-meet-out CV |
| **Finding** | My taper is worth **~2.4%** in race time, in line with the 1.7–2.2% published for elite swimmers |
| **Honest result** | Training features did **not** beat "is it a championship?", because every championship came after a taper |
| **Repository** | [View on GitHub →](https://github.com/Kornelkaaaa/BUDA451_Swim_Training_vs_Race_Performance) |

</details>

<details>
<summary><b>⚽ MatchLens · Microsoft "Inside the Game" Hackathon 2026</b></summary>

<br/>

Turns a live feed of football events into explainable match intelligence: live stats, key moments with the evidence for why they matter, broadcast-ready overlays and an automated recap, personalized per viewer.

| Aspect | Detail |
|---|---|
| **Stack** | Python · Microsoft Agent Framework · Microsoft Foundry |
| **AI approach** | Multi-agent pipeline (Analyst → Narrator → Personalizer) grounded in structured evidence, told never to invent facts |
| **Repository** | [View on GitHub →](https://github.com/Kornelkaaaa/matchlens) |

</details>

<details>
<summary><b>📬 MISA Opportunity Pipeline</b></summary>

<br/>

Scrapes jobs, internships, hackathons and conferences for WVU students, dedupes them across runs and generates a weekly branded newsletter.

| Aspect | Detail |
|---|---|
| **Stack** | Python · SQLite · Markdown/HTML generation |
| **Repository** | [View on GitHub →](https://github.com/Kornelkaaaa/scrape_job_postings_misa) |

</details>

<details>
<summary><b>🌸 WVU Course Recommender (live)</b></summary>

<br/>

Paste a job description, get WVU courses that build those skills: vector search over course descriptions, then GPT-4o ranks and explains the matches. Checks prerequisites and sections.

| Aspect | Detail |
|---|---|
| **Stack** | FastAPI · Streamlit · SQL Server · OpenAI · LangChain · Azure |
| **Live demo** | [Open the app →](https://mist460-ui-buszka.streamlit.app/) |
| **Repository** | [View on GitHub →](https://github.com/Kornelkaaaa/MIST460_CourseRecommender_Buszka) |

</details>

<details>
<summary><b>🎮 Game Recommender (MIST 460, team project)</b></summary>

<br/>

3-tier recommender combining classic SQL recommendations with semantic search: OpenAI embeddings, cosine-similarity search in SQL Server (VECTOR type), GPT-4o-mini as a ranking advisor, plus a developer analytics dashboard.

| Aspect | Detail |
|---|---|
| **Stack** | FastAPI · Streamlit · SQL Server (VECTOR) · OpenAI |
| **Repository** | [View on GitHub →](https://github.com/Kornelkaaaa/MIST460_GroupProject_Group1) |

</details>

---

## 💼 Client Work

<div align="center">

*Real projects for real clients. Code and data are under NDA, so these are summaries only.*

</div>

<details open>
<summary><b>🤖 AI Decision-Support Agent · Beverage Manufacturer</b></summary>

<br/>

Conversational agent that helps supervisors find the right company policy, with automated document generation.

| Aspect | Detail |
|---|---|
| **Stack** | Microsoft Copilot Studio · Power Automate · SharePoint · adaptive cards |
| **Responsible AI** | Aggregate-only analysis · automatic escalation of legally sensitive cases · human-in-the-loop |
| **Impact** | **83% less time** spent finding information during client audits |

</details>

<details>
<summary><b>🔌 Operations Data Integrations · Beverage Manufacturer</b></summary>

<br/>

API-based ETL bringing maintenance, logistics and workforce data into one reporting layer, plus a maintenance-planning dashboard showing who has which preventive maintenance coming up.

| Aspect | Detail |
|---|---|
| **Pipelines** | UpKeep API → Power BI (refreshed 3× daily) · Opendock API → Power Automate · ADP → Microsoft Fabric Lakehouse → Power BI |
| **Constraint** | Refreshes designed to stay reliable within limited Fabric capacity |

</details>

<details>
<summary><b>⚾ Biomechanics Reporting Pipeline · Division I Baseball (Data Driven WV)</b></summary>

<br/>

Merges three vendor data sources into one 13-page report per pitcher, generated by a single command.

| Aspect | Detail |
|---|---|
| **Data sources** | KinaTrax motion capture · NewtForce force plates · Trackman |
| **Hardest problem** | Aligning 600 Hz motion capture with 200 Hz force-plate data that share no timestamp |
| **Impact** | **~50% less time** to create reports across the roster |

</details>

<details>
<summary><b>📈 Lineup Optimizer · Division I Baseball (Data Driven WV)</b></summary>

<br/>

Game simulator + genetic algorithm that searches thousands of batting orders.

| Aspect | Detail |
|---|---|
| **Data** | 7.5 GB of Trackman data (1M+ pitches) |
| **Validation** | Backtested on all 51 games: **0.85 correlation** with actual runs |

</details>

---

## 🧰 Tech Stack

**Microsoft AI & automation**

![Copilot Studio](https://img.shields.io/badge/Copilot_Studio-0078D4?style=flat-square)
![Power Automate](https://img.shields.io/badge/Power_Automate-0066FF?style=flat-square&logo=powerautomate&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Microsoft Fabric](https://img.shields.io/badge/Microsoft_Fabric-117865?style=flat-square)
![SharePoint](https://img.shields.io/badge/SharePoint-0078D4?style=flat-square&logo=microsoftsharepoint&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0072C6?style=flat-square&logo=microsoftazure&logoColor=white)

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![T-SQL](https://img.shields.io/badge/T--SQL-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![C%23](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**AI, data & apps**

![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FE4B4B?style=flat-square&logo=streamlit&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

**Hardware**

![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-C51A4A?style=flat-square&logo=raspberrypi&logoColor=white)

---

## 🎯 Now

```yaml
building:
  - Room Sniffer: radar-based study-room occupancy sensor (ESP32, custom PCB), co-founder
  - A deployed AI agent with Break Through Tech (LangGraph, RAG, LangSmith evals) — Jan–May 2027
learning:
  - Agent evaluation and reliability (evals, tracing, human approval steps)
  - Microsoft Agent Framework
looking_for:
  - AI deployment / forward deployed / solutions engineering roles from June 2027 (US or EU)
```

---

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/kornelia-buszka)

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:4F46E5,50:7C3AED,100:6D28D9&height=120&section=footer" />

</div>
