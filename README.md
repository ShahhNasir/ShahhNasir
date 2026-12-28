<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Nasir Hussain, AI engineer. I build ML and LLM systems, then measure whether they work. 41.1% forecast error, down from a 46.8% baseline. 87% churn precision at 22% recall. 17,000 API requests per minute, load-tested locally with 0% failures.">
</picture>

<br>

**[Email](mailto:nasir.hussain.aiml@gmail.com)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/nasir-hussain-8b74673a0)** &nbsp;·&nbsp; India

I work mostly in Python, on forecasting, retrieval-augmented generation, and the APIs that serve them. Each project below reports its results along with their limits.

## Retail demand forecasting

Weekly sales forecasts for **30,490 product-store combinations** in the M5 Walmart dataset, served through FastAPI and Docker.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/forecast-dark.svg">
  <img src="assets/forecast-light.svg" width="100%" alt="Forecast error (WAPE, lower is better): same week last year 64.2%, last available week 46.8%, XGBoost v2 41.4%, XGBoost v3 41.1%.">
</picture>

- **No peeking at the future:** sales and price features use only data at least four weeks old.
- **Checked data:** 65,695,409 units sold, with daily and weekly totals matching exactly.
- **Known limit:** I had looked at the evaluation weeks during earlier experiments, so they aren't a pristine test set.

**[Code](https://github.com/ShahhNasir/retail-demand-forcasting)** &nbsp;·&nbsp; **[Model evaluation](https://github.com/ShahhNasir/retail-demand-forcasting/blob/main/docs/model_evaluation.md)** &nbsp;·&nbsp; **[Architecture](https://github.com/ShahhNasir/retail-demand-forcasting/blob/main/docs/architecture.md)**

## Customer retention platform

Predicts which customers will leave, then uses an LLM to recommend what to do about it, based on each customer's own history.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/guardrails-dark.svg">
  <img src="assets/guardrails-light.svg" width="100%" alt="Three checks before a recommendation is shown: structure, dollar amounts found in the history, and an LLM fact check. In testing they caught an invented 20% discount.">
</picture>

- **Private by design:** each search covers one customer's records, out of 406,883 indexed interactions.
- **A deliberate trade-off:** 87% precision at 22% recall, to avoid spending a limited retention budget on false alarms.
- **Known limit:** the 200,000 customer records are synthetic, because I found no public churn dataset that large.

**[Code and results](https://github.com/ShahhNasir/Customer-Intelligence-Retention-Platform)**

## RAG, built twice

A document question-answering app for PDF, Word, text and notebook files. I wrote the chunking, embedding, retrieval and generation steps by hand first, then rebuilt the pipeline in LangChain to see what the framework does for you.

**[Code](https://github.com/ShahhNasir/RAG)**

## Tools I've used in these projects

| Area | Tools |
|---|---|
| **Machine learning** | XGBoost, scikit-learn, pandas, NumPy |
| **LLMs and retrieval** | LangChain, FAISS, ChromaDB, Sentence Transformers, Groq |
| **Backend and data** | FastAPI, Pydantic, PostgreSQL, SQLAlchemy |
| **Running and testing** | Docker, pytest, Locust |

## What's next

- **KAVRO:** my next flagship, meant to be an autonomous software engineer that plans, writes, tests and verifies its own changes. It's at the design stage, with no code yet.
- **[TenderLens](https://github.com/ShahhNasir/TenderLens):** helps Indian IT companies find government tenders and check whether they qualify. The foundation is in progress.

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ShahhNasir/ShahhNasir/output/snake-dark.svg">
  <img src="https://raw.githubusercontent.com/ShahhNasir/ShahhNasir/output/snake.svg" width="100%" alt="Animated snake moving across my GitHub contribution graph">
</picture>
