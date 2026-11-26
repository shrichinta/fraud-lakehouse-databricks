<p align="center">
  <img src="docs/images/banner.svg" alt="Card Fraud Lakehouse on Databricks" width="100%">
</p>

<p align="center">
  <img alt="Databricks" src="https://img.shields.io/badge/Databricks-Lakehouse-16324F?style=for-the-badge&logo=databricks&logoColor=white">
  <img alt="Apache Spark" src="https://img.shields.io/badge/PySpark-Delta_Lake-1F7A8C?style=for-the-badge&logo=apachespark&logoColor=white">
  <img alt="MLflow" src="https://img.shields.io/badge/MLflow-Model_Serving-1F7A8C?style=for-the-badge&logo=mlflow&logoColor=white">
  <img alt="Unity Catalog" src="https://img.shields.io/badge/Unity_Catalog-Governance-16324F?style=for-the-badge">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2F7D4F?style=for-the-badge&logo=githubactions&logoColor=white">
</p>

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/status-active_development-C9821B?style=flat-square">
  <img alt="Python" src="https://img.shields.io/badge/python-3.11-16324F?style=flat-square&logo=python&logoColor=white">
  <img alt="Tests" src="https://img.shields.io/badge/unit_tests-8_passing-2F7D4F?style=flat-square">
  <img alt="Data" src="https://img.shields.io/badge/data-100%25_synthetic-1F7A8C?style=flat-square">
  <img alt="Source" src="https://img.shields.io/badge/source_code-on_request-C9821B?style=flat-square">
  <img alt="License" src="https://img.shields.io/badge/license-All_rights_reserved-16324F?style=flat-square">
</p>

<h3 align="center">End-to-end fraud detection on the Databricks Data Intelligence Platform</h3>

<p align="center">
  From raw card transactions to a governed, served fraud model and an AI assistant for analysts.<br>
  <sub>Built by <a href="https://www.linkedin.com/in/shridhar-c-14aa3b11"><b>Shridhar Ch</b></a> · banking risk &amp; fraud analytics → data &amp; AI engineering</sub>
</p>

<p align="center">
  <a href="#-business-problem"><b>Problem</b></a> ·
  <a href="#%EF%B8%8F-how-it-works"><b>How it works</b></a> ·
  <a href="#-architecture"><b>Architecture</b></a> ·
  <a href="#-whats-inside"><b>What's inside</b></a> ·
  <a href="#access-to-the-code"><b>Access to the code</b></a> ·
  <a href="docs/RESULTS.md"><b>Results</b></a> ·
  <a href="#-roadmap"><b>Roadmap</b></a>
</p>

<br>

> 🔒 **This repository is a read-only showcase.** The full source code is kept private. **[Request access by email](mailto:shridhar.ch86@gmail.com?subject=Code%20access%20request%3A%20Fraud%20Lakehouse%20(Databricks)&body=Name%3A%0ACompany%20and%20role%3A%0AGitHub%20username%3A%0AWhat%20you%20would%20like%20to%20review%20(code%20%2F%20demo%20%2F%20documents)%3A%0APurpose%3A%0A)** and you will receive access once approved.

## 🎯 Business problem

> Card issuers lose money to fraud, and they lose good customers when genuine transactions are declined.
> Every decision must also stand up to auditors and regulators.

<table>
  <tr>
    <th width="33%">Catch more fraud</th>
    <th width="33%">Annoy fewer customers</th>
    <th width="33%">Stay audit-ready</th>
  </tr>
  <tr>
    <td align="center">Fraud caught per 1,000 alerts</td>
    <td align="center">False-positive rate</td>
    <td align="center">Every decision traceable to its data</td>
  </tr>
</table>

## ⚙️ How it works

<p align="center">
  <img src="docs/images/pipeline-flow.svg" alt="Six steps: generate synthetic transactions, ingest with Auto Loader, validate into Silver, engineer features in Gold, train and serve the model with MLflow, and assist analysts with an AI assistant" width="100%">
</p>

## 🏗 Architecture

<p align="center">
  <img src="docs/images/architecture.svg" alt="Card transactions and policy documents flow through Bronze, Silver and Gold Delta tables into an MLflow model and an AI assistant, governed by Unity Catalog and deployed with CI/CD" width="100%">
</p>

## 📦 What's inside

| | Stage | Implementation | Code (private) |
| :-: | :--- | :--- | :--- |
| 🧪 | **Data** | Synthetic transactions with fraud bursts, a skewed "hot" merchant and injected bad records | `synthetic_data.py` |
| 📥 | **Ingestion** | Auto Loader into Bronze; Lakeflow Declarative Pipeline | `fraud_pipeline.py` |
| ✅ | **Quality** | Expectations drop bad amounts and missing cards; warn on currency | `fraud_pipeline.py` |
| 🔐 | **Governance** | Unity Catalog schemas, volume, card-ID column mask, lineage | `00_setup` · `02_mask` |
| ⚡ | **Performance** | Reproduce data skew; fix with AQE and key salting | `03_skew_demo` |
| 🤖 | **ML** | Gradient boosting · MLflow tracking · UC registry · `@champion` alias | `04_train` |
| 🚀 | **Deployment** | Databricks Asset Bundle · GitHub Actions | `databricks.yml` |
| 💬 | **AI assistant** | Vector Search over policy documents + Databricks App | *next milestone* |

## Access to the code
This public repository shows the design, architecture and results. The working code is in a private repository and is shared on request:

| Available on approval | What it includes |
|---|---|
| Source code | Synthetic data generator, Lakeflow pipeline, Unity Catalog SQL, skew demo, MLflow training |
| Tests | Unit tests for the data generator |
| Deployment | Databricks Asset Bundle and CI/CD |
| Walkthrough | A guided demo on Databricks on request |

**How to request:** [email me](mailto:shridhar.ch86@gmail.com?subject=Code%20access%20request%3A%20Fraud%20Lakehouse%20(Databricks)&body=Name%3A%0ACompany%20and%20role%3A%0AGitHub%20username%3A%0AWhat%20you%20would%20like%20to%20review%20(code%20%2F%20demo%20%2F%20documents)%3A%0APurpose%3A%0A) with your name, company, GitHub username and purpose. Once approved, you are added as a read-only collaborator.

## 📊 Results

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>📈 Measured outcomes</h4>
      Data quality, skew-fix timings and model metrics from my own runs.<br><br>
      <a href="docs/RESULTS.md"><b>Open results →</b></a>
    </td>
    <td width="50%" valign="top">
      <h4>🖼 Workspace evidence</h4>
      Pipeline graph, lineage, Spark UI, MLflow and CI/CD screenshots.<br><br>
      <a href="docs/screenshots/README.md"><b>Open gallery →</b></a>
    </td>
  </tr>
</table>

## 🧭 Design decisions

| Decision | Why it matters |
| :--- | :--- |
| **Medallion layers** | Bronze stays replayable, quality is enforced once in Silver, consumers read Gold |
| **Drop vs warn** | Invalid amounts and missing cards are dropped; currency mismatches only warn, so nothing is lost silently |
| **Average precision** | Fraud is rare, so accuracy looks high even for a useless model |
| **Rules decide, model scores, AI explains** | Lending and fraud decisions must stay explainable and auditable |
| **Roles, not keys** | Access through Unity Catalog and cloud roles; no credentials in code |

## 🗺 Roadmap

| Milestone | Status |
| :--- | :-: |
| Synthetic data generator with unit tests | ✅ Done |
| Medallion pipeline run on Databricks, quality results recorded | 🔄 In progress |
| Governance, skew fix and model training recorded in results | ⏳ Planned |
| Model Serving endpoint with `@champion` alias | ⏳ Planned |
| Lakehouse Monitoring for drift | ⏳ Planned |
| AI assistant: Vector Search + Databricks App | ⏳ Planned |
| CI/CD with GitHub Actions | ⏳ Planned |

<br>

<p align="center">
  <img alt="Shridhar Ch, Bengaluru" src="https://img.shields.io/badge/Shridhar_Ch-Bengaluru-16324F?style=flat-square">
  <a href="https://www.linkedin.com/in/shridhar-c-14aa3b11"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-1F7A8C?style=flat-square&logo=linkedin&logoColor=white"></a>
</p>

<sub>© 2026 Shridhar Ch · All rights reserved. Viewing this repository is permitted; copying, modifying, redistributing or using any part of it requires written permission from the author.</sub>
