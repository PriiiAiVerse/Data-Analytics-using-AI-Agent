# 🧠 Data Analytics AI Agent

> An AI-powered data analytics assistant that automates the entire data lifecycle — from ingestion to transformation, querying, visualization, and reporting.

Built with Python, FastAPI, Streamlit, and PostgreSQL, this agent serves as an end-to-end intelligent companion for data analysts, enabling seamless data management through automation and natural-language interaction.

---

## 🧩 Tech Stack

| Category | Tools |
|----------|-------|
| Languages | Python |
| Frameworks | FastAPI, Streamlit |
| Libraries | Pandas, NumPy, SQLAlchemy, LangChain |
| Database | PostgreSQL |
| Key Concepts | ETL Automation, NLP Querying, Data Validation, Visualization, Reporting |

---

## 🚀 Core Features

- **🧮 Multi-Source Data Input** — Supports CSV/XLSX uploads, API connections, and database linking.
- **🧹 Automated ETL Pipeline** — Cleans, validates, and transforms datasets to ensure data quality and schema consistency.
- **🧠 NLP-Based SQL Querying** — Query datasets in plain English, automatically converted into SQL.
- **📊 Dynamic Visualization** — Generate interactive charts and plots instantly.
- **📄 Automated Reporting** — Exports summarized insights as downloadable PDF/CSV reports.
- **🔐 Governed Workflows** — Modular backend design for secure and auditable data operations.

---

## 🏗️ System Architecture Overview

```

┌────────────────────────────────────────┐
│Frontend (UI)             │
│Streamlit Application          │
└────────────────────────────────────────┘
│
▼
┌────────────────────────────────────────┐
│Backend (API Layer)              │
│FastAPI – Handles data flow & NLP SQL  │
└────────────────────────────────────────┘
│
▼
┌────────────────────────────────────────┐
│Data Processing Engine           │
│ETL Pipeline • Validation • Reporting  │
└────────────────────────────────────────┘
│
▼
┌────────────────────────────────────────┐
│PostgreSQL Database             │
│Structured Storage & Query Execution    │
└────────────────────────────────────────┘

```

---

## 📂 Project Structure

```

Data-Analytics-AI-Agent/
├── app.py          #streamlit app
├── modules
    ├── ai_services.py
    ├── data_cleaning.py
    ├── data_ingestion.py
    ├── database_manager.py
    ├── profiling.py
    ├── version_control.py
    └── visualization.py
├── requirements.txt      #Project dependencies
└── utils
    └── helpers.py         
├── .venv
├── .gitignore
├── requirement.txt


```

---

## 🧠 How It Works

1. **Ingest** data from multiple sources (upload, API, or DB).
2. **Validate and Clean** via automated ETL pipelines.
3. **Query** using natural language → converted into SQL.
4. **Visualize** patterns and metrics instantly.
5. **Export Reports** in multiple formats (Interactive-Web-report/Cleaned-CSV-data-export).

---

## 📈 Future Enhancements

- ☁️ Streamlit Cloud / GCP Deployment for scalable access.
- 🧾 Role-Based Access Control (RBAC) for governed environments.
- ⏱ Automated Scheduling & Reporting Pipelines.
- 🗃 Integration with BigQuery or Hive for big-data scalability.

---

## 📜 License

MIT License © 2025 David S.  
Feel free to fork, contribute, or enhance this project.
