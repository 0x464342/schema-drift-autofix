# schema-drift-autofix

![Status](https://img.shields.io/badge/status-experimental-orange)
![License](https://img.shields.io/badge/license-MIT-blue)
![Stack](https://img.shields.io/badge/stack-Python%20%7C%20DuckDB%20%7C%20dbt%20%7C%20Airflow%20%7C%20Docker-informational)

**Schema drift is a silent killer — your parser returns None, the pipeline succeeds, and you find out hours later when downstream data is wrong.**

This toolkit handles structural drift detection and AI-assisted field mapping for structured data pipelines. Built around XML vendor feeds but designed to extend to JSON, CSV, and any schema-on-read format with minimal adaptation.

Core patterns: immutable raw storage, replayable transformations, and an LLM-assisted layer that handles schema evolution without manual intervention.

**This is an early release. Feedback, contributions, and war stories welcome.**

---

## The Problem

Most ingestion tools assume a stable, known schema. Real-world data sources don't behave that way.

Over time, XML (and JSON, CSV) sources accumulate silent changes: fields renamed, nodes restructured, types shifted. Hard-coding a schema means constant maintenance, silent data loss, or 2am pipeline failures.

This toolkit takes a different approach: detect drift at ingestion time, map new fields automatically using an LLM, and route decisions by confidence — auto-approve, flag for review, or pause the pipeline.

---

## How It Works

```
Source data (XML / JSON / CSV)
    |
    v
[ Ingestion ]       schema-on-read, no hard-coded field mapping
    |
    v
[ Schema Diff ]     compare today's schema against known baseline
    |
    v
[ LLM Mapping ]     new fields mapped by Claude or Ollama, confidence-tiered
    ├── ≥ 0.90  auto_approved   → pipeline continues
    ├── ≥ 0.70  flagged_review  → continues, flag logged
    └── < 0.70  pending_human   → awaits human decision
    |
    v
[ Transformation ]  dbt models, deduplication, variant reconciliation
    |
    v
[ Analytics ]       DuckDB + Superset dashboard
```

---

## What's Working

- Schema-on-read parser with surrogate key injection
- Schema diff engine — detects new fields, variant drift, type conflicts
- LLM-assisted field mapping — Claude API + Ollama (local) support
- Confidence-tiered routing with immutable mapping registry
- dbt staging, intermediate, and mart layers
- Airflow DAG (Docker)
- Snowflake target — same dbt models, no SQL changes
- 80 tests across all layers

## What's Not Done Yet

- Flask human review UI for pending_human mappings
- Incremental loads
- Corpus self-improvement (approved mappings feed back into baseline)
- JSON and CSV adapters (architecture supports it, not yet implemented)

---

## Quickstart

```bash
git clone https://github.com/0x464342/schema-drift-autofix
cd schema-drift-autofix
cp docker/.env.example .env   # add your LLM API key if using Claude
docker compose -f docker/docker-compose.yml up -d
python ingestion/parser.py
python ingestion/schema_diff.py
python ingestion/rag_mapper.py
cd dbt && dbt run && dbt test
```

Sample XML files are in `data/sample/` — enough to run the full pipeline locally.

---

## Stack

- **Python + lxml** — ingestion and schema diffing
- **DuckDB** — local analytical engine and mapping registry
- **dbt** — transformation and data quality tests
- **Airflow** — orchestration (Docker)
- **Claude API / Ollama** — LLM field mapping (switchable)
- **Apache Superset** — dashboard
- **Snowflake** — optional cloud target

---

## Contributing

This is an open experiment. If you've dealt with schema drift in production and have opinions, open an issue or PR. Particularly interested in:

- Real-world drift scenarios beyond XML
- JSON and CSV adapter implementations
- Lighter alternatives to the current stack
- The human review UI (Flask or anything simple)

---

## License

MIT — [0x464342](https://github.com/0x464342)
