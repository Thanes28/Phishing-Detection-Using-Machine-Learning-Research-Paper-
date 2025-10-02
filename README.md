<p align="center">
  <img src="https://media4.giphy.com/media/v1.Y2lkPTc5MGI3NjExNmxweXc4eGNraXdwaXB4OHBzaWwxd290dm04eGxkZzZqYjFqdW5sayZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/B8TuiIwErdaxVFTXnd/giphy.gif" alt="Typing banner" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB" />
  <img src="https://img.shields.io/badge/scikit--learn-ready-F7931E" />
  <img src="https://img.shields.io/badge/Notebooks-Jupyter-blue" />
  <img src="https://img.shields.io/badge/Explainability-SHAP%2FLIME-informational" />
  <img src="https://img.shields.io/badge/Imbalanced-PR%20AUC%20%7C%20F1-success" />
  <img src="https://img.shields.io/badge/License-MIT-lightgrey" />
</p>

---

## 🔎 Executive summary

A research-backed, end‑to‑end pipeline for **phishing detection in the banking sector**. It combines **supervised machine learning** (Decision Tree, Logistic Regression, SVM) with **dynamic threat‑intelligence updates** to stay effective against evolving, real‑time campaigns. Outputs include metrics, confusion matrices, and analyst‑ready artifacts.

> TL;DR: Ingest URLs/emails → extract features → enrich with threat‑intel → score with supervised models → alert + report → continuously retrain.

---

## 🧠 Why this project

Static, pattern‑only detectors struggle with **zero‑day** tricks and polished spoof pages. This repo operationalizes a **dynamic alternative**: supervised models augmented by live indicators from reputable feeds and operational feedback loops. The goal is **higher precision/recall**, fewer junk alerts, and faster analyst response.

---

## 📌 Contributions

* **Dynamic threat‑intel integration**: turn blacklist and reputation signals into features, with freshness windows.
* **Banking‑relevant features**: URL lexical, domain/WHOIS, DNS TTL/ASN, email header auth, HTML content cues.
* **Supervised baselines**: Logistic Regression, Decision Tree, SVM, with class weighting and calibrated probabilities.
* **Imbalanced‑aware evaluation**: PR‑AUC, precision@k, cost‑sensitive Fβ, threshold tuning.
* **Analyst workflow hooks**: JSON alert payloads, narrative snippets, and optional pop‑up handlers for demo flows.

---

## 🗂 Repository structure

```
.
├─ README.md
├─ requirements.txt
├─ src/
│  ├─ features/
│  │   ├─ url.py            # lexical & host features
│  │   ├─ html.py           # content features
│  │   └─ headers.py        # SPF/DKIM/DMARC + routing metadata
│  ├─ models/
│  │   ├─ baselines.py      # LR, DT, SVM
│  │   └─ ensembles.py      # optional extensions (RF/XGB)
│  ├─ utils/
│  │   ├─ metrics.py        # PR‑AUC, precision@k, Fβ, ROC
│  │   └─ io.py             # load/save, caching, hashing
│  └─ train.py              # CLI entrypoint
├─ notebooks/
│  ├─ 01_EDA.ipynb
│  ├─ 02_Features_Demo.ipynb
│  ├─ 03_Modeling.ipynb
│  └─ 04_Explainability.ipynb
├─ configs/
│  ├─ default.yaml
│  └─ experiments/
│      ├─ baseline.yaml
│      └─ ensemble.yaml
├─ data/
│  ├─ raw/                  # input CSV/JSON (gitignored)
│  └─ processed/            # cached features (gitignored)
├─ reports/
│  ├─ figures/
│  └─ runs/
└─ docs/
   ├─ paper_part1.pdf       # exported paper (optional)
   └─ paper_part2.pdf
```

> Tip: keep `data/raw` and `data/processed` out of git. Push scripts, small samples, and generated figures only.

---

## ⚙️ Quickstart

**1) Environment**

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

**2) Data schema (minimum)**

* `label` in {0,1} (1 = phishing)
* `url` and/or `html` and/or `headers_json`
* optional: `timestamp`, `source`, `user_id` (for dedupe and analysis; scrub PII!)

**3) Train & evaluate**

```bash
python -m src.train --config configs/default.yaml \
  --train data/raw/train.csv --test data/raw/test.csv \
  --out reports/runs/run_001
```

Artifacts: `metrics.json`, `confusion_matrix.txt`, `pr_curve.png`, `top_features.csv`.

---

## 🧩 Feature engineering

* **URL lexical**: length, entropy, digits ratio, separators, subdomain depth, presence of IP host, suspicious tokens.
* **Domain/WHOIS**: age days, registrar rarity, update frequency.
* **DNS/Network**: TTL, ASN flags, sinkhole hints.
* **Email headers**: SPF/DKIM/DMARC pass, From vs Reply‑To mismatch, Received hops.
* **HTML/content**: TF‑IDF on visible text, form actions, external resources, script density.

---

## 🧪 Models

* **Logistic Regression** with class weights and probability calibration.
* **Decision Tree** for interpretable, rule‑like boundaries.
* **SVM** (linear or RBF) with probability calibration for ranking.
* Optional ensembles (Random Forest/XGBoost) when available.

Hyperparameters live in `configs/*.yaml`. Add sweeps via CLI flags.

---

## 📐 Evaluation & thresholds

For imbalanced data, focus on:

* **PR‑AUC** and **Precision@k** (alerts humans actually see)
* **Recall** at business‑approved precision targets
* **Fβ** for cost‑tilted scoring (recall‑heavy when missing a phish is expensive)
* **ROC‑AUC**, confusion matrix, and **threshold tuning** utilities

---

## 🧭 System flow (from paper)

1. **Input**: URL, email, or message.
2. **Preprocess & extract features** (URL/WHOIS/DNS/headers/content).
3. **Enrich** with threat‑intel signals.
4. **Score** with supervised models.
5. **Decide**: legitimate vs phishing.
6. **Act**: alert user (demo pop‑up), notify SOC, block, and log for retraining.

> Include a diagram in `reports/figures/flowchart.png` if you export one from the paper.

---

## 📝 Research framing

* **Aim**: modernize ML‑based phishing detection with real‑time intel and stronger baselines.
* **Research Questions**: limitations of static detectors, handling zero‑day URLs/model drift, and suitability of supervised models in regulated contexts.
* **Objectives**: catalog PWA‑style and mobile banking vectors, integrate live feeds, and validate precision/recall improvements.

Add your final PDFs under `docs/` and reference them here.

---

## 🏢 Banking relevance

* **Protect customers** by reducing credential theft and session hijack risk.
* **Cut false alarms** so analysts focus on high‑confidence cases.
* **Operational fit** with SOC workflows: JSON alerts, case IDs, evidence bundles.

---

## 🔐 Ethics & compliance

* Scrub PII and secrets before ingestion.
* Log data lineage and transformations for audit.
* Provide an error‑budget narrative (false positives vs false negatives) in `reports/`.

---

## ⚠️ Limitations

* Blacklist freshness is critical; stale feeds reduce recall.
* Content‑only pages or heavy obfuscation may require headless rendering.
* Mobile app deep‑links and PWA flows can hide redirections; capture them in features.

---

## 🗺 Roadmap

* [ ] Add streaming inference and rate‑limit aware caching for threat‑intel
* [ ] Headless rendering for dynamic pages (playwright)
* [ ] URL reputation feature store with decay
* [ ] CI pipeline and unit tests for feature parity
* [ ] FastAPI inference microservice with idempotent alerts

---

## 📚 References

See `docs/paper_part1.pdf` and `docs/paper_part2.pdf` for the full literature review and citations.

---

## 📝 License

MIT. See `LICENSE`.

<p align="center"><sub>If this helps your research or SOC, a ⭐ makes it easier for others to find.</sub></p>
