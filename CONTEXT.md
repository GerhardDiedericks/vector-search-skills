# CONTEXT.md — vector-search-skills

> This file is for coding agents picking up this project. It summarises the purpose, current state, key decisions, and what to do next.

---

## Project Purpose

A self-contained, hands-on learning project for a **people analytics professional** who wants to understand semantic similarity search using vector databases — applied to HR skills data. The goal is deep conceptual understanding plus working code, not production deployment.

**Target learner:** Comfortable with pandas and Jupyter. No ML or vector DB background assumed.

---

## Tech Stack

| Component | Library | Notes |
|-----------|---------|-------|
| Embeddings | `sentence-transformers` | Model: `all-MiniLM-L6-v2` (90 MB, local, no API key) |
| Vector DB | `chromadb` | In-memory + local persistence via DuckDB+Parquet |
| Data | `pandas`, `numpy` | Synthetic HR dataset |
| Visualisation | `matplotlib`, `seaborn`, `umap-learn` | UMAP for 2D embedding projection |
| Notebooks | `jupyterlab` | 5 notebooks, run in order |

All dependencies in `requirements.txt`. Python 3.9+ required.

---

## Dataset Summary

Located in `data/`:

- **`skills.csv`** — 90 skills across 6 categories (Leadership, Data & Analytics, Communication, Technology, HR & People, Finance). Each row has: skill_id, skill_name, category, description (2–3 sentences), proficiency_levels (beginner/intermediate/advanced descriptions).

- **`roles.csv`** — 22 job roles across HR, Finance, Data, and Leadership functions. Columns: role_id, role_title, function, level (junior/mid/senior), required_skills (pipe-separated skill_ids), description.

- **`employees.csv`** — 50 synthetic employees. Columns: employee_id, name, role_id, skills (JSON-like string: list of `{skill_id, proficiency}` dicts).

---

## Notebook Sequence

| # | File | Status | What it does |
|---|------|--------|--------------|
| 01 | `01_introduction.ipynb` | ✅ written | Conceptual intro — semantic vs keyword search, HR motivation |
| 02 | `02_synthetic_data.ipynb` | ✅ written | Load CSVs, EDA, skill/role/employee distributions |
| 03 | `03_embeddings_explained.ipynb` | ✅ written | sentence-transformers, UMAP plot, cosine similarity |
| 04 | `04_vector_database.ipynb` | ✅ written | ChromaDB setup, add skills, manual queries |
| 05 | `05_semantic_search.ipynb` | ✅ written | Full search system, 4 HR use cases, keyword vs semantic |

---

## Key Design Decisions

1. **Local-only stack** — no API keys, no cloud services. Everything runs offline after the first model download.
2. **all-MiniLM-L6-v2** chosen for speed and small size (~90 MB). Swap for `all-mpnet-base-v2` for better quality if needed.
3. **ChromaDB in-memory mode** used in notebooks 04–05 for simplicity. Persistence can be added with `chromadb.PersistentClient(path="./chroma_db")`.
4. **UMAP** preferred over t-SNE for the embedding visualisation (faster, more stable). Both are installed.
5. **Skill descriptions are the embedding target** — not just skill names — to get richer semantic representations.
6. **Synthetic data** was designed to have realistic semantic relationships (e.g., "People Analytics" and "HR Data Reporting" should cluster; "Executive Coaching" and "Leadership Development" should cluster).

---

## Potential Extensions (not yet built)

- **Skills gap analysis notebook** — compare an employee's skill profile to a target role and surface gaps
- **Internal mobility search** — given a job description, find the top-N employees whose skills match
- **Skill clustering** — use HDBSCAN on the embeddings to discover skill families automatically
- **Persistent ChromaDB** — save the vector index to disk so it doesn't need to be rebuilt each session
- **Hybrid search** — combine keyword (BM25) and semantic scores for better precision at top-k

---

## How to Run

```bash
pip install -r requirements.txt
jupyter lab
```

Open notebooks in order (01 → 05). Notebook 03 downloads the embedding model on first run (~90 MB).

---

## File Locations

```
C:\DEV_MATESIS\vector-search-skills\
├── README.md
├── requirements.txt
├── CONTEXT.md                ← this file
├── data/
│   ├── skills.csv
│   ├── roles.csv
│   └── employees.csv
└── notebooks/
    ├── 01_introduction.ipynb
    ├── 02_synthetic_data.ipynb
    ├── 03_embeddings_explained.ipynb
    ├── 04_vector_database.ipynb
    └── 05_semantic_search.ipynb
```

---

*Last updated: 2026-05-16*
