<div align="center">

<a href="#projects"><img src="https://raw.githubusercontent.com/Nourrafaki/Nourrafaki/main/assets/hero.svg" width="846" alt="Nour Charif Rafaki, Big Data and AI engineering student at EMSI Casablanca, looking for an internship in data, AI or software"></a>

<a href="mailto:nourrafaki572@gmail.com"><img src="https://raw.githubusercontent.com/Nourrafaki/Nourrafaki/main/assets/email.svg" width="130" alt="Email me"></a> <a href="https://github.com/Nourrafaki?tab=repositories"><img src="https://raw.githubusercontent.com/Nourrafaki/Nourrafaki/main/assets/repos.svg" width="222" alt="Browse all repositories"></a>

[Projects](#projects) · [How they work](#how-they-work) · [Skills by role](#skills-by-role) · [More projects](#more-projects)

</div>

I am a fifth-year computer engineering student (Big Data and AI) at EMSI Casablanca, with a diploma in computer networks. I build the whole path from raw data to an interface people can use, in Python and TypeScript. I am looking for an internship in Morocco or abroad.

## Projects

Click a card to open the code.

<div align="center">

<a href="https://github.com/Nourrafaki/news-data-platform"><img src="https://raw.githubusercontent.com/Nourrafaki/Nourrafaki/main/assets/news.svg" width="412" alt="News data platform: Arabic and English news, scraped, cleaned and charted"></a>
<a href="https://github.com/Nourrafaki/agent-ia-prediction-gasoil"><img src="https://raw.githubusercontent.com/Nourrafaki/Nourrafaki/main/assets/oil.svg" width="412" alt="Oil price forecasting: 4-week forecast tested against a naive baseline"></a>
<a href="https://github.com/Nourrafaki/medical-multi-agent"><img src="https://raw.githubusercontent.com/Nourrafaki/Nourrafaki/main/assets/medical.svg" width="412" alt="Multi-agent medical assistant: pauses until a physician gives an opinion"></a>
<a href="https://github.com/Nourrafaki/-projet-deep-learning"><img src="https://raw.githubusercontent.com/Nourrafaki/Nourrafaki/main/assets/deep.svg" width="412" alt="Deep learning in PyTorch: LeNet-5 at 99.09% on MNIST"></a>
<a href="https://github.com/Nourrafaki/data-analysis-scikit-learn"><img src="https://raw.githubusercontent.com/Nourrafaki/Nourrafaki/main/assets/analysis.svg" width="412" alt="Data analysis with scikit-learn: tabular data and text"></a>
<a href="#more-projects"><img src="https://raw.githubusercontent.com/Nourrafaki/Nourrafaki/main/assets/more.svg" width="412" alt="More projects, not public, summarised below"></a>

</div>

## How they work

Open a project to see its architecture and what it really achieves.

<details>
<summary><b>News data platform: from websites to a dashboard</b></summary>
<br>

```mermaid
flowchart LR
    A[4 news sites<br/>Arabic and English] --> B[Batch scraper]
    A --> C[Kafka producer]
    B --> D[(Bronze<br/>raw JSON, MinIO)]
    C --> D
    D --> E[(Silver<br/>clean, deduplicated)]
    E --> F[(Gold<br/>aggregates, trends)]
    F --> G[(DuckDB or<br/>PostgreSQL)]
    G --> H[Streamlit dashboard]
```

Airflow orchestrates the steps and Docker Compose starts every service.

[Open the repository](https://github.com/Nourrafaki/news-data-platform)

</details>

<details>
<summary><b>Oil price forecasting: does the model beat doing nothing?</b></summary>
<br>

```mermaid
flowchart LR
    A[Weekly prices] --> B[13 features]
    B --> C[4 models]
    C --> D[Best model]
    D --> E[FastAPI]
    E --> F[React dashboard]
    G[Weekly schedule] --> A
```

| Model | RMSE ($) | R² |
|---|---|---|
| **Linear regression** | **6.74** | **0.489** |
| Naive baseline, price stays the same | 6.76 | 0.486 |
| Gradient boosting | 8.74 | 0.140 |
| XGBoost | 8.82 | 0.124 |
| Random forest | 9.58 | -0.035 |

Barely. The best model is only marginally better than the naive baseline, so this is a demonstration of an end-to-end ML system, not a trading tool.

[Open the repository](https://github.com/Nourrafaki/agent-ia-prediction-gasoil)

</details>

<details>
<summary><b>Multi-agent medical assistant: a physician stays in the loop</b></summary>
<br>

```mermaid
flowchart LR
    P[Patient case] --> S[Supervisor]
    S --> D[Diagnostic agent<br/>5 questions]
    D --> M[MCP server<br/>red flag lookup]
    S --> H[Physician review]
    H --> R[Report agent]
```

LangGraph pauses the workflow for each patient answer, then again for the physician's opinion. Educational project only, not a medical device.

[Open the repository](https://github.com/Nourrafaki/medical-multi-agent)

</details>

<details>
<summary><b>Deep learning in PyTorch: rebuilt by hand to understand it</b></summary>
<br>

| Part | Result |
|---|---|
| LeNet-5 on MNIST | 99.09% test accuracy with 44,774 parameters |
| Convolution written by hand | Matches PyTorch to within 0.000001 |
| RNN, LSTM and GRU | LSTM and GRU converge faster than a simple RNN, on synthetic reviews |
| Seq2Seq, French to English | Beam search and BLEU written from scratch, teaching demo |

[Open the repository](https://github.com/Nourrafaki/-projet-deep-learning)

</details>

<details>
<summary><b>Data analysis with scikit-learn: the simplest model can win</b></summary>
<br>

| Dataset | Best pipeline | Accuracy | F1 |
|---|---|---|---|
| Titanic, 179 test passengers | Random forest, age not binned | 0.810 | 0.734 |
| 20 Newsgroups, 2,265 test documents | Word counts + Naive Bayes | 0.821 | 0.815 (macro) |

On text, word counts with Naive Bayes did as well as TF-IDF with logistic regression, within one point.

[Open the repository](https://github.com/Nourrafaki/data-analysis-scikit-learn)

</details>

## Skills by role

Pick the role you are hiring for. Every tool listed was used in a project.

<details>
<summary><b>Data engineering</b></summary>
<br>

| Tools | Where I used them |
|---|---|
| Kafka, Airflow, MinIO, DuckDB, PostgreSQL, Docker | [News data platform](https://github.com/Nourrafaki/news-data-platform) |
| pandas, scheduled retraining with APScheduler | [Oil price forecasting](https://github.com/Nourrafaki/agent-ia-prediction-gasoil) |

</details>

<details>
<summary><b>Machine learning and AI</b></summary>
<br>

| Tools | Where I used them |
|---|---|
| PyTorch | [Deep learning in PyTorch](https://github.com/Nourrafaki/-projet-deep-learning) |
| LangGraph, LangChain, MCP | [Multi-agent medical assistant](https://github.com/Nourrafaki/medical-multi-agent) |
| scikit-learn, XGBoost | [Oil price forecasting](https://github.com/Nourrafaki/agent-ia-prediction-gasoil), [Data analysis](https://github.com/Nourrafaki/data-analysis-scikit-learn) |
| YOLOv8 | Fertilizer recognition |

</details>

<details>
<summary><b>Full stack development</b></summary>
<br>

| Tools | Where I used them |
|---|---|
| FastAPI, React, TypeScript | [Oil price forecasting](https://github.com/Nourrafaki/agent-ia-prediction-gasoil) |
| FastAPI, React, Tailwind CSS | [Multi-agent medical assistant](https://github.com/Nourrafaki/medical-multi-agent) |
| Django, Next.js, PostgreSQL | POS equipment store |
| Electron, React, SQLite | Thunder, point of sale |

</details>

## More projects

The code of these projects is not public. I can walk you through them in an interview.

| Project | What it does | Built with |
|---|---|---|
| Fertilizer recognition | Detects 6 NPK fertilizer classes from a photo and keeps a history | YOLOv8, FastAPI, React |
| Thunder, point of sale | Desktop till that works offline, in French and Arabic, with encrypted backups | Electron, React, SQLite |
| POS equipment store | Catalogue, stock, quote requests and orders | Django, Next.js, PostgreSQL |
| Nour Web | Web agency site with live demos and a quote form | Next.js, React, Tailwind CSS |

<div align="center">

<a href="mailto:nourrafaki572@gmail.com"><img src="https://raw.githubusercontent.com/Nourrafaki/Nourrafaki/main/assets/email.svg" width="130" alt="Email me"></a> <a href="https://github.com/Nourrafaki?tab=repositories"><img src="https://raw.githubusercontent.com/Nourrafaki/Nourrafaki/main/assets/repos.svg" width="222" alt="Browse all repositories"></a>

</div>
