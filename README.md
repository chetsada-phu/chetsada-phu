<p align="center">
  <img src="assets/header.svg" alt="Chetsada Phummee: Data Science, Machine Learning Engineering and Applied AI" width="100%">
</p>

<p align="center">
  <a href="https://chetsada-phu.github.io/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-chetsada--phu.github.io-5140be?style=for-the-badge&logo=githubpages&logoColor=white"></a>
  <a href="https://linkedin.com/in/chetsada-phummee"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-242236?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="mailto:Chetsada.Phummee@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-Say%20hi-7d6cd0?style=for-the-badge&logo=gmail&logoColor=white"></a>
</p>

### Hi, I'm Jayda 👋

I'm an Economics student working across Data Science, Machine Learning and Applied AI. I like working with data, whether it's numbers, images or sound, and building models that help people make practical decisions. I study at Chulalongkorn University (GPA 3.49, graduating November 2027). Right now I'm looking for a **Data Science internship** in forecasting, risk modeling or applied ML.

- 💼 AI/ML Engineer Intern at **KBTG**, May to July 2026, building agentic workflows on Databricks
- 🏆 First place in three team hackathons (DOH, PTT Spark Hack and CUNEX), and 6th of 102 at Aihack Thailand 2026
- 📈 Most of my projects pit a model against a simple baseline on time-ordered splits. I also write down what the numbers don't prove.

---

### 🏆 Hackathons

| | Project | What I worked on | Result |
|:-:|---|---|---|
| 🏅 | **HaiChatGenMa**<br><sub>Aihack Thailand 2026 · Dec 2026</sub> | Led a five-person team predicting 24-month loan default | **6th of 102**, 0.7665 private AUC, Top 10 AUC prize |
| 🥇 | **CMISSION**<br><sub>DOH Hackathon 2026 · Jul 2026</sub> | YOLO11n black-smoke detection for vehicle emissions | **0.763** test mAP@0.5 on 3,173 images |
| 🥇 | **CatMium**<br><sub>PTT Spark Hack 2025 · Jan 2026</sub> | YOLO-based engine-sound classification from spectrograms | **93.29%** accuracy, 1,500+ samples |
| 🥇 | **C-Canteen**<br><sub>CUNEX Hackathon (Chula × KBTG) · Apr 2025</sub> | YOLOv8x-seg seat-occupancy detection from canteen CCTV | **0.92** mask mAP@0.5 (fine-tuned YOLOv8s-seg), 31-table pilot |

<details>
<summary><b>Project notes and limits</b> (click to open)</summary>
<br>

- **CMISSION:** 3,173 images, 122 FPS on an NVIDIA T4 in the documented setup. The CCTV, microphone-array and edge-hardware screening system was a proposal. It was not deployed.
- **CatMium:** engine audio came from field research with Toyota K. Motors. I used peak detection, RMS windows and Librosa to cut five-second spectrogram samples. The 93.29% comes from a source-recording split in a quiet service-bay proof of concept, so it isn't a validated production diagnostic. A later Audio Spectrogram Transformer detected 86% of induced faults with 8% false alarms on 111 screenings from unseen cars. That is a different model and test, so the two numbers can't be compared.
- **C-Canteen:** YOLOv8x-seg with focus-point logic estimated which of 31 tables were free, using 3 CCTV cameras. I fine-tuned YOLOv8s-seg with a time-based split, raising mask mAP@0.5 from 0.71 to 0.92 (headcount MAE 2.4 people per image on 14 held-out images).

</details>

---

### 🧪 Featured projects

<table>
<tr>
<td colspan="2" valign="top">

#### 🎬 [Dooeek Movie Recommender](https://dooeek.vercel.app)
<a href="https://dooeek.vercel.app"><img alt="Open the live site" src="https://img.shields.io/badge/Open%20the%20live%20site-%E2%86%97-5140be?style=for-the-badge"></a>

Name a movie you like and get ten more, built on MovieLens 32M and served with FastAPI. A weighted hybrid scored best (test NDCG@10 **0.123**, against **0.094** for most popular), but it put The Shawshank Redemption in 95% of its lists. For MovieLens films the live site uses item-item cosine instead. Its lists cover 5,370 different movies against the hybrid's 1,626, but it scores 0.084, below most popular. Thai and other added films get content-based lists that these scores do not cover.

<sub>Python · FastAPI · Recommender systems</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🛡️ [Payment Fraud Risk Modeling](https://github.com/chetsada-phu/payment-fraud-decisioning)
A fraud decisioning pipeline on IEEE-CIS card-not-present payments, served with FastAPI as approve, review or decline with reason codes. The served LightGBM model reached test PR-AUC **0.215** (95% CI 0.193 to 0.240), against **0.034** for random ranking. A research-only model reached 0.512, but it uses vendor columns whose timing cannot be verified. Costs are simulated, and this is not production-ready.

<sub>Python · LightGBM · scikit-learn · FastAPI</sub>

</td>
<td width="50%" valign="top">

#### 🏦 [Retail Credit Risk Scoring](https://github.com/chetsada-phu/retail-credit-scoring)
A default risk scorecard and a LightGBM challenger on Kaggle's Home Credit data, with an out-of-time split, one frozen test and a fairness audit. On the test window LightGBM reached Gini **0.642** against **0.571** for the scorecard. Some features may carry information recorded after the loan decision. Costs are simulated, and nothing is deployed.

<sub>Python · LightGBM · WoE scorecard</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🏪 [Store Sales Forecasting](https://github.com/chetsada-phu/store-sales-time-series-forecasting)
A 16-day forecast for 1,782 store-product series (54 stores × 33 families, about 3 million rows) from the Kaggle Favorita competition. I tested on three rolling 2017 origins and kept a fourth as a hold-out scored once. Recursive LightGBM scored RMSLE **0.3806** on that hold-out, against **0.4281** for a seasonal-naive baseline. A blend with 30% Chronos-2 scored **0.3845** on the public leaderboard, against 0.39653 for LightGBM alone.

<sub>Python · LightGBM · Chronos-2 · scikit-learn</sub>

</td>
<td width="50%" valign="top">

#### 📉 [USD/THB Forecasting](https://github.com/chetsada-phu/usd-thb-forecasting)
I tested whether statistical, machine learning and neural models can forecast the rate 1, 5 and 20 trading days ahead better than assuming no change. All 21 model and horizon comparisons had a higher RMSE than Random Walk on 438 holdout days.

<sub>Python · PyTorch · XGBoost · statsmodels</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🛒 [Retail Sales Forecasting](https://github.com/chetsada-phu/retail-sales-forecasting)
Six approaches, eight expanding-window validation periods, 913,000 sales records. A LightGBM + seasonal blend reached **5.939** mean validation MAE: 45.6% below weekly naive and 3.46% below LightGBM alone.

<sub>Python · pandas · scikit-learn · LightGBM</sub>

</td>
<td width="50%" valign="top">

#### 💬 [Text-to-SQL Data Assistant](https://github.com/chetsada-phu/text-to-sql-chatbot)
Ask questions about a CSV in plain language. It loads the file into SQLite, pulls in the relevant schema, writes the SQL and runs it read-only, with query validation and automatic repair.

<sub>Python · Streamlit · SQLite · LLMs</sub>

</td>
</tr>
</table>

---

### 🧰 Toolkit

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-5140be?style=flat-square&logo=python&logoColor=white">
  <img alt="SQL" src="https://img.shields.io/badge/SQL-5140be?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="R" src="https://img.shields.io/badge/R-5140be?style=flat-square&logo=r&logoColor=white">
  <img alt="pandas" src="https://img.shields.io/badge/pandas-7d6cd0?style=flat-square&logo=pandas&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-7d6cd0?style=flat-square&logo=scikitlearn&logoColor=white">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-7d6cd0?style=flat-square&logo=pytorch&logoColor=white">
  <img alt="TensorFlow" src="https://img.shields.io/badge/TensorFlow-7d6cd0?style=flat-square&logo=tensorflow&logoColor=white">
  <img alt="YOLO" src="https://img.shields.io/badge/YOLO%20%2F%20computer%20vision-7d6cd0?style=flat-square">
  <img alt="Librosa" src="https://img.shields.io/badge/Librosa%20%2F%20audio%20ML-7d6cd0?style=flat-square">
  <img alt="XGBoost" src="https://img.shields.io/badge/XGBoost-7d6cd0?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiPjxwYXRoIGQ9Ik0xMiA2djRNMTIgMTBMNiAxNk0xMiAxMGw2IDYiLz48Y2lyY2xlIGN4PSIxMiIgY3k9IjQiIHI9IjIuMiIgZmlsbD0id2hpdGUiLz48Y2lyY2xlIGN4PSI2IiBjeT0iMTgiIHI9IjIuMiIgZmlsbD0id2hpdGUiLz48Y2lyY2xlIGN4PSIxOCIgY3k9IjE4IiByPSIyLjIiIGZpbGw9IndoaXRlIi8%2BPC9zdmc%2B">
  <img alt="LightGBM" src="https://img.shields.io/badge/LightGBM-7d6cd0?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik01IDE5QzUgMTAgMTEgNSAyMCA0YzAgOS01IDE1LTE0IDE1eiIgZmlsbD0id2hpdGUiIGZpbGwtb3BhY2l0eT0iMC4zNSIvPjxwYXRoIGQ9Ik01IDE5bDktOSIvPjwvc3ZnPg%3D%3D">
  <img alt="Tabular foundation models" src="https://img.shields.io/badge/Tabular%20foundation%20models-7d6cd0?style=flat-square">
  <img alt="Databricks" src="https://img.shields.io/badge/Databricks-242236?style=flat-square&logo=databricks&logoColor=white">
  <img alt="MLflow" src="https://img.shields.io/badge/MLflow-242236?style=flat-square&logo=mlflow&logoColor=white">
  <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-242236?style=flat-square&logo=langchain&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-242236?style=flat-square&logo=fastapi&logoColor=white">
  <img alt="GCP" src="https://img.shields.io/badge/GCP-242236?style=flat-square&logo=googlecloud&logoColor=white">
  <img alt="Power BI" src="https://img.shields.io/badge/Power%20BI-242236?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxyZWN0IHg9IjMiIHk9IjEyIiB3aWR0aD0iNC41IiBoZWlnaHQ9IjkiIHJ4PSIxLjIiLz48cmVjdCB4PSI5Ljc1IiB5PSI3IiB3aWR0aD0iNC41IiBoZWlnaHQ9IjE0IiByeD0iMS4yIi8%2BPHJlY3QgeD0iMTYuNSIgeT0iMyIgd2lkdGg9IjQuNSIgaGVpZ2h0PSIxOCIgcng9IjEuMiIvPjwvc3ZnPg%3D%3D">
  <img alt="Git" src="https://img.shields.io/badge/Git-242236?style=flat-square&logo=git&logoColor=white">
</p>
