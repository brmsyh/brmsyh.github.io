# Yunido Baheramsyah — Data Analyst Portfolio

**Live site: [brmsyh.github.io](https://brmsyh.github.io)**

Data Analyst at AMR Partnership, an intellectual property law firm in Jakarta, with 10+ years of commercial property marketing and sales experience before moving into data. I build data pipelines, SQL analyses, BI dashboards, machine learning models and LLM/RAG applications, from messy raw extracts to deployed apps and executive reports.

![Portfolio preview](images/global-litigation-outcome-analytics.jpg)

## Featured projects

| Project | What it does | Stack | Links |
|---|---|---|---|
| Pasalytics: RAG knowledge assistant | Answers questions over an IP firm's SOPs and Indonesian IP regulations with source citations; hybrid search reached Hit@1 0.951 | Python, Google Gemini, BM25, Streamlit | [App](https://pasalytics.streamlit.app) · [Code](https://github.com/brmsyh/pasalytics) |
| Procurement spend cube (Oil & Gas) | Classified 855K PO lines (USD 6.2B spend), raising category coverage from 46.9% to 92.8% | Python, scikit-learn, HTML dashboard | [Code](https://github.com/brmsyh/og-procurement-spend-cube) |
| Litigation case outcome analytics | Star schema and dashboard for 9,553 matters across 10 offices: win rates, duration, billing realization | Python, pandas, SciPy, HTML/JS | [Code](https://github.com/brmsyh/global-litigation-outcome-analytics) |
| Online purchase intent | Gradient boosting model (ROC-AUC 0.91); top 20% of sessions captures 72% of buyers | Python, scikit-learn, Streamlit | [App](https://online-purchase-intent.streamlit.app) · [Code](https://github.com/brmsyh/online-purchase-intent) |
| Commercial property leasing analytics | PostgreSQL pipeline (819K rows) and Tableau dashboards tracing vacancy and EUR 1.4M rent at risk | PostgreSQL, SQL, Tableau | [Code](https://github.com/brmsyh/bg-commercial-property-leasing-analytics) |
| AI operations audit (3PL logistics) | Ranked automation opportunities, sizing 17,287 hours/year freed and a 3.3-month payback | Python, scikit-learn, Streamlit | [Code](https://github.com/brmsyh/jp-3pl-ai-ops-audit) |
| Trademark logo similarity search | CLIP + triplet loss + FAISS on 9,000 logos; mAP raised from 0.690 to 0.967 | PyTorch, CLIP, FAISS, Streamlit | [Code](https://github.com/brmsyh/trademark-logo-similarity) |
| Trademark filing analytics | SQL analysis of 13.5K filings: demand trends, bottlenecks, agent performance, similar-mark risk | SQL (SQLite), Python | [Code](https://github.com/brmsyh/trademark-filing-analytics) |
| Marketing data pipeline (3NF) | Messy 110K-line POS export normalized into a PostgreSQL 3NF warehouse | Python, pandas, PostgreSQL | [Code](https://github.com/brmsyh/marketing-data-pipeline-for-consumer-behavior-in-PostgreSQL) |
| Social listening baseline: UK heat pumps | Repeatable study with a 250-term keyword library and barrier/enabler codebook | Python, Boolean queries, Excel | [Code](https://github.com/brmsyh/uk-heat-pump-social-listening-baseline) |
| Customer review sentiment analysis | TF-IDF + logistic regression on 6,130 reviews (macro F1 0.859) with a Streamlit app | Python, scikit-learn, Streamlit | [Code](https://github.com/brmsyh/review-sentiment-analysis) |
| Hotel booking demand analysis | Power BI dashboard on 119K bookings and a 37% cancellation rate | Power BI, DAX | [Code](https://github.com/brmsyh/hotel-booking-demand-analysis-with-power-bi) |
| Premier League season forecast | Poisson ratings and 20,000 Monte Carlo simulations, backtested on 5 seasons | Python, NumPy, SciPy | [Code](https://github.com/brmsyh/premier-league-season-forecast) |
| Premier League player scouting | Finds statistically similar replacement players with age and budget filters | Python, pandas, Streamlit | [Code](https://github.com/brmsyh/premier-league-player-scouting) |

## Toolkit

- **Analysis:** Python, pandas, NumPy, SciPy, SQL, Excel
- **Databases:** PostgreSQL, MySQL, SQLite, MongoDB, Neon
- **BI and visualization:** Power BI (DAX), Tableau, Looker, Streamlit, HTML/SVG dashboards
- **Machine learning and AI:** scikit-learn, PyTorch, TensorFlow/Keras, CLIP, FAISS, NLP, RAG, Google Gemini API
- **Data engineering and deployment:** ETL pipelines, star schema and 3NF modelling, Docker, GitHub Pages, Streamlit Cloud

## Contact

- Email: [yunido.baheramsyah@gmail.com](mailto:yunido.baheramsyah@gmail.com)
- LinkedIn: [linkedin.com/in/yunido-baheramsyah-920212253](https://www.linkedin.com/in/yunido-baheramsyah-920212253/)
- Upwork: [Yunido B.](https://www.upwork.com/freelancers/~015e13785025762c64)
- CV: [cv.pdf](cv.pdf)

## About this repository

A static single-page site served by GitHub Pages, with no build step.

```
index.html   the whole site (HTML, CSS and JavaScript in one file)
images/      project preview images used on the project cards
cv.pdf       latest CV, linked from the Download CV button
```

To update a project or contact details, edit the `PROFILE` and `PROJECTS` blocks near the bottom of `index.html` and commit; the site refreshes within a couple of minutes.
