# Automated Survey Data Pipeline: KoboToolbox to Looker Studio

An end-to-end pipeline built for **Yes Bank Foundation** that turns raw field-survey responses collected in KoboToolbox into a live, decision-ready Looker Studio dashboard. Data is pulled by API, cleaned with Pandas, centralised in BigQuery, and served to the dashboard through Google Sheets.

> **Demo video (about 1 min 40 s):** [`docs/pipeline_demo.mp4`](docs/pipeline_demo.mp4)
> <!-- TIP: on GitHub, edit this README in the browser and drag the .mp4 here to get an inline player (files under 10 MB). Otherwise link an unlisted YouTube video. -->

---

## The problem

Field teams collected survey data through KoboToolbox forms. The responses were spread across **three separate Kobo accounts** (European Union server), each with its own CSV API link and access token. The raw data also had quality problems:

- null values
- duplicate submissions
- inconsistent gender entries (`male`, `M`, `MALE `, `female`, `F`, ...)
- stray leading and trailing spaces

Reporting required manual downloads, copy-paste and clean-up. That was slow and error-prone.

## The solution

An automated pipeline that pulls from all three accounts, cleans and merges the data in one repeatable notebook, and publishes a single trusted table that feeds the dashboard.

## Architecture

```mermaid
flowchart LR
    A1[Kobo Account 1<br/>CSV API + token]:::kobo --> C
    A2[Kobo Account 2<br/>CSV API + token]:::kobo --> C
    A3[Kobo Account 3<br/>CSV API + token]:::kobo --> C
    C[Google Colab<br/>Pandas cleaning]:::colab --> B[(BigQuery<br/>single table)]:::bq
    B --> S[Google Sheets<br/>reporting views]:::sheets
    S --> L[Looker Studio<br/>dashboard]:::looker

    classDef kobo fill:#14b8a6,stroke:#0f766e,color:#fff
    classDef colab fill:#f59e0b,stroke:#b45309,color:#fff
    classDef bq fill:#3b82f6,stroke:#1d4ed8,color:#fff
    classDef sheets fill:#22c55e,stroke:#15803d,color:#fff
    classDef looker fill:#a855f7,stroke:#7e22ce,color:#fff
```

## Pipeline stages

| # | Stage | What happens |
|---|-------|--------------|
| 1 | **Collect** (KoboToolbox) | Field teams submit responses through Kobo forms. Data lives in 3 accounts on the EU server. |
| 2 | **Extract** (CSV API) | Each account exposes a CSV API link, authenticated with its own token. The notebook pulls all three directly, with no manual downloads. |
| 3 | **Transform** (Colab + Pandas) | Merge the 3 datasets, trim whitespace, standardise gender values, remove nulls, drop duplicates. |
| 4 | **Load** (BigQuery) | The cleaned DataFrame is loaded into **one BigQuery table**, the single source of truth. |
| 5 | **Serve** (Google Sheets) | BigQuery data feeds several Google Sheets, each prepared for a specific reporting view. `[describe how: Connected Sheets / scheduled query / script]` |
| 6 | **Visualise** (Looker Studio) | The Sheets power an interactive dashboard with KPIs, charts and filters. |

## Data cleaning rules

| Issue | Fix | Example |
|-------|-----|---------|
| Three separate sources | Concatenate into one DataFrame | 3 CSVs to 1 table |
| Leading/trailing spaces | `str.strip()` on text columns | `"Asha  "` to `"Asha"` |
| Gender anomalies | Normalise and map to standard values | `M`, `MALE `, `male` to `Male` |
| Null values | Drop rows missing required fields | `NULL` gender row removed |
| Duplicate submissions | `drop_duplicates()` after cleaning | Same respondent twice, kept once |

## Tech stack

- **KoboToolbox** (EU server): form-based data collection
- **Python 3 / Pandas / Requests**: extraction and cleaning
- **Google Colab**: notebook environment
- **Google BigQuery**: central data warehouse
- **Google Sheets**: reporting layer
- **Looker Studio**: dashboards

## Code outline (sanitised)

> Illustrative only. Real URLs, tokens and data are **not** included in this repository.

```python
import io
import pandas as pd
import requests
from google.colab import userdata  # tokens stored in Colab Secrets, never in code

# 1. EXTRACT: one CSV API link + token per Kobo account
ACCOUNTS = [
    {"name": "account_1", "url": userdata.get("KOBO_URL_1"), "token": userdata.get("KOBO_TOKEN_1")},
    {"name": "account_2", "url": userdata.get("KOBO_URL_2"), "token": userdata.get("KOBO_TOKEN_2")},
    {"name": "account_3", "url": userdata.get("KOBO_URL_3"), "token": userdata.get("KOBO_TOKEN_3")},
]

frames = []
for acc in ACCOUNTS:
    r = requests.get(acc["url"], headers={"Authorization": f"Token {acc['token']}"}, timeout=60)
    r.raise_for_status()
    df = pd.read_csv(io.StringIO(r.text), sep=";")  # match the separator of your Kobo export
    df["source_account"] = acc["name"]
    frames.append(df)

raw = pd.concat(frames, ignore_index=True)

# 2. TRANSFORM
GENDER_MAP = {"male": "Male", "m": "Male", "female": "Female", "f": "Female"}

df = raw.copy()
text_cols = df.select_dtypes(include="object").columns
df[text_cols] = df[text_cols].apply(lambda s: s.str.strip())          # trim spaces
df["gender"] = df["gender"].str.lower().map(GENDER_MAP)               # fix gender anomalies
df = df.dropna(subset=["gender"])                                     # remove nulls (add your required columns)
df = df.drop_duplicates()                                             # drop duplicates

# 3. LOAD into a single BigQuery table
from google.colab import auth
from google.cloud import bigquery

auth.authenticate_user()
client = bigquery.Client(project="YOUR_PROJECT_ID")
table_id = "YOUR_PROJECT_ID.your_dataset.survey_responses"

job = client.load_table_from_dataframe(
    df, table_id,
    job_config=bigquery.LoadJobConfig(write_disposition="WRITE_TRUNCATE"),
)
job.result()
print(f"Loaded {len(df)} rows into {table_id}")
```

## Suggested repository structure

```
.
├── README.md
├── docs/
│   ├── pipeline_demo.mp4          # the demo video
│   └── dashboard_screenshot.png   # blurred / anonymised screenshot
├── notebooks/
│   └── kobo_to_bigquery.ipynb     # sanitised notebook (no tokens, no real data)
├── sample_data/
│   └── sample_survey.csv          # FAKE data only
└── .gitignore                     # exclude .env, credentials, real CSVs
```

## Security and data-privacy notes

- **No credentials in the repo.** Tokens live in Colab Secrets (or environment variables). If a token was ever committed, rotate it in Kobo, because Git history keeps old versions.
- **No real respondent data.** Only fake sample data is included.
- Looker Studio and Sheets access is controlled through Google sharing permissions.

## Results and impact

`[Add only figures you can verify, for example: number of Kobo accounts unified (3), manual hours saved per reporting cycle, number of dashboard views or users, reporting turnaround before and after.]`

## What I learned

`[2 to 4 bullets in your own words, for example: handling multiple API credentials safely, designing repeatable cleaning rules, choosing BigQuery as a single source of truth, designing dashboards for non-technical stakeholders.]`

## Possible improvements

- Schedule the notebook so the pipeline runs without manual triggering (for example Cloud Scheduler plus Cloud Functions, or scheduled Colab/Airflow).
- Add data-quality checks (row counts, schema validation) before each load.
- Switch to incremental loads instead of full refreshes.

---

*Demo video narration generated with open-source text-to-speech; animations rendered with Python (Pillow) and ffmpeg.*
