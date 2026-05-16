# vector-search-skills

**A hands-on learning project for people analytics professionals** — learn semantic similarity search using vector databases, applied to a realistic HR skills dataset.

---

## What You'll Learn

By the end of this project you'll be able to:

- Explain what vector embeddings are and why they're powerful for skills data
- Use `sentence-transformers` to convert text into numerical vectors locally (no API key needed)
- Store and query those vectors in **ChromaDB**, a local vector database
- Build a semantic skill search function that finds conceptually related skills even when the keywords don't match
- Answer practical HR questions like *"What skills are similar to 'data analysis'?"* or *"Which employees best match this job description?"*

---

## Project Structure

```
vector-search-skills/
├── README.md                    ← you are here
├── requirements.txt             ← Python dependencies
├── CONTEXT.md                   ← agent context for future sessions
├── data/
│   ├── skills.csv               ← 90 realistic skills with descriptions
│   ├── roles.csv                ← 22 job roles with required skills
│   └── employees.csv            ← 50 synthetic employees with skill profiles
└── notebooks/
    ├── 01_introduction.ipynb    ← What is semantic search? (conceptual)
    ├── 02_synthetic_data.ipynb  ← Explore the skills dataset
    ├── 03_embeddings_explained.ipynb  ← What are embeddings? Visualise them
    ← 04_vector_database.ipynb   ← ChromaDB: store and query vectors
    └── 05_semantic_search.ipynb ← Full search system + real HR use cases
```

---

## Quick Start

```bash
# 1. Create a virtual environment (recommended)
python -m venv .venv
source .venv/bin/activate        # macOS/Linux
.venv\Scripts\activate           # Windows

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch JupyterLab
jupyter lab
```

Then open the notebooks in order, starting with `01_introduction.ipynb`.

> **First run note:** Notebook 03 downloads the `all-MiniLM-L6-v2` model (~90 MB) from HuggingFace the first time it runs. Subsequent runs use the cached version.

---

## The Dataset

The synthetic dataset covers a realistic people analytics / HR context:

| File | Rows | Key columns |
|------|------|-------------|
| `skills.csv` | 90 | skill_id, skill_name, category, description, proficiency_levels |
| `roles.csv` | 22 | role_id, role_title, function, level, required_skills, description |
| `employees.csv` | 50 | employee_id, name, role_id, skills (with proficiency) |

**Skill categories:** Leadership, Data & Analytics, Communication, Technology, HR & People, Finance

---

## Why This Matters for HR

Traditional keyword search on skills is brittle. A search for *"data analysis"* won't surface *"statistical modelling"*, *"people analytics"*, or *"Excel proficiency"* — even though they're conceptually related. Semantic search fixes this by understanding *meaning*, not just matching characters.

This becomes powerful at scale: talent marketplaces, skills gap analysis, internal mobility matching, and job architecture all benefit from semantic understanding of skills.

---

## Prerequisites

- Python 3.9+
- Basic familiarity with pandas and Jupyter notebooks
- No prior knowledge of machine learning or vector databases needed
