# Technology Stacks and Architecture Patterns for CRISP-DM Projects

## Table of Contents
1. [Stack Selection Framework](#stack-selection-framework)
2. [Reference Stacks by Project Type](#reference-stacks-by-project-type)
3. [Architecture Patterns](#architecture-patterns)
4. [MLOps Maturity Model](#mlops-maturity-model)
5. [Tool Selection Decision Trees](#tool-selection-decision-trees)

---

## Stack Selection Framework

Choose your stack based on these five dimensions:

| Dimension | Low End | High End |
|---|---|---|
| **Data Volume** | < 1 GB, fits in memory | > 1 TB, distributed |
| **Latency Requirement** | Batch (hours/days) | Real-time (< 100ms) |
| **Team Skill** | Analysts / Citizen DS | ML Engineers / Researchers |
| **Model Complexity** | Linear / Tree models | Deep learning / LLMs |
| **Operational Maturity** | Ad-hoc / Notebooks | Full CI/CD + monitoring |

---

## Reference Stacks by Project Type

### Stack A: Analyst / Small Team / Exploratory
**Best for**: Small data, quick iteration, insight-focused projects, PoC/MVP

| CRISP-DM Phase | Tools |
|---|---|
| Business Understanding | Notion/Confluence, Miro/FigJam, Google Docs |
| Data Understanding | Python (pandas, ydata-profiling), Jupyter, SQL |
| Data Preparation | pandas, DuckDB, dbt (if SQL sources) |
| Modeling | scikit-learn, XGBoost, LightGBM, statsmodels |
| Evaluation | matplotlib, seaborn, Plotly, scikit-learn metrics |
| Deployment | Streamlit dashboard, scheduled notebook, CSV export |

**Infrastructure**: Local machine or single cloud VM. Version control with Git. No orchestrator needed.

---

### Stack B: Data Science Team / Mid-Scale Production
**Best for**: Structured ML projects, moderate data, team collaboration, production models

| CRISP-DM Phase | Tools |
|---|---|
| Business Understanding | Jira/Linear, Confluence, stakeholder interview templates |
| Data Understanding | Python (pandas/polars, Great Expectations), SQL, Apache Superset/Metabase |
| Data Preparation | PySpark or Polars for scale, dbt for SQL transforms, feature store (Feast/Tecton) |
| Modeling | scikit-learn, XGBoost, LightGBM, PyTorch/TensorFlow, Optuna for HPO |
| Evaluation | MLflow or Weights & Biases for experiment tracking, custom evaluation pipelines |
| Deployment | FastAPI/Flask for serving, Docker, Kubernetes or cloud-managed inference (SageMaker/Vertex AI) |

**Infrastructure**: Cloud (AWS/GCP/Azure). Object storage for data (S3/GCS). Managed database (PostgreSQL/BigQuery/Snowflake). CI/CD (GitHub Actions/GitLab CI). Container registry. Model registry (MLflow).

**MLOps**: 
- Data versioning: DVC or lakehouse (Delta Lake/Iceberg)
- Pipeline orchestration: Airflow, Prefect, or Dagster
- Monitoring: Evidently AI, Whylabs, or custom dashboards
- Feature store: Feast (open source) or Tecton (managed)

---

### Stack C: ML Engineering / Large-Scale Production
**Best for**: High-volume, low-latency, enterprise-grade ML systems

| CRISP-DM Phase | Tools |
|---|---|
| Business Understanding | OKR frameworks, ML canvas, value modeling |
| Data Understanding | Spark/Flink for profiling at scale, data catalog (Amundsen/DataHub/Unity Catalog) |
| Data Preparation | Spark/Flink/Beam, feature store with online+offline serving, materialized views |
| Modeling | Distributed training (Horovod, DeepSpeed, Ray Train), AutoML (Vertex AI AutoML, SageMaker Autopilot) |
| Evaluation | Automated evaluation pipelines, shadow mode/canary deployments, statistical significance testing |
| Deployment | Kubernetes + KServe/Seldon/Triton, A/B testing framework, feature store online serving |

**Infrastructure**: Kubernetes cluster, GPU pool (for deep learning), managed Spark (Databricks/EMR), streaming platform (Kafka/Kinesis), data lake (S3/GCS + Delta Lake/Iceberg), API gateway.

---

### Stack D: NLP / LLM / Generative AI
**Best for**: Text-heavy projects, LLM applications, RAG systems, AI agents

| CRISP-DM Phase | Tools |
|---|---|
| Business Understanding | Use case canvas, risk assessment framework for GenAI |
| Data Understanding | Text profiling, embedding visualization, topic modeling for corpus analysis |
| Data Preparation | LangChain/LlamaIndex for RAG, unstructured for document parsing, vector DB (Pinecone/Weaviate/pgvector/Qdrant/Chroma) |
| Modeling | OpenAI API / Anthropic API / open-source (Llama, Mistral), Hugging Face Transformers, vLLM/TGI for serving, LoRA/QLoRA for fine-tuning |
| Evaluation | RAGAS for RAG evaluation, human evaluation pipelines, LLM-as-judge, red-teaming frameworks |
| Deployment | LangServe/FastAPI, guardrails (NeMo Guardrails/Guardrails AI), caching (Redis/GPTCache), observability (LangSmith/Langfuse/Helicone) |

**Infrastructure**: API access to LLM providers, vector database, document storage, embedding service, caching layer, content filtering/moderation API.

---

### Stack E: Real-Time / Streaming / IoT
**Best for**: Sensor data, event-driven predictions, fraud detection, real-time personalization

| CRISP-DM Phase | Tools |
|---|---|
| Business Understanding | Event storming, latency requirements specification |
| Data Understanding | Streaming profiling (Kafka monitoring), time-series databases (TimescaleDB, InfluxDB) |
| Data Preparation | Apache Flink/Kafka Streams for feature computation, online feature store |
| Modeling | Online learning (River), lightweight models for edge (ONNX Runtime, TensorFlow Lite), pre-trained models for batch scoring |
| Evaluation | A/B testing with assignment service, online evaluation metrics |
| Deployment | Kafka → model service → Kafka, ONNX export for edge, Kubernetes for auto-scaling |

**Infrastructure**: Event streaming (Kafka/Pulsar/Kinesis), stream processing (Flink/Spark Structured Streaming), time-series database, edge runtime (for IoT), low-latency model serving.

---

## Architecture Patterns

### Pattern 1: Batch Prediction Pipeline
```
Schedule/Trigger
    → Data Extraction (from warehouse/lake)
    → Feature Computation (batch features)
    → Model Scoring (batch inference)
    → Result Storage (database/warehouse table)
    → Downstream Consumption (dashboards, campaigns, reports)
```
**Use when**: Predictions are needed periodically (hourly/daily/weekly), latency > 1 hour is acceptable, features can be precomputed.
**CRISP-DM alignment**: Simplest deployment pattern. Phase 6 focuses on scheduling, monitoring batch job success/failure, data freshness.

### Pattern 2: Real-Time Prediction Service
```
Request (API call / event)
    → Feature Lookup (online feature store) + Feature Computation (real-time features)
    → Model Inference (low-latency serving)
    → Response (prediction + metadata)
    → Logging (for monitoring and retraining)
```
**Use when**: Predictions needed per-request with < 100ms latency, features include real-time signals.
**CRISP-DM alignment**: Phase 6 must address latency SLAs, fallback behavior, A/B testing, and graceful degradation.

### Pattern 3: RAG (Retrieval-Augmented Generation)
```
User Query
    → Query Processing (rewriting, expansion)
    → Retrieval (vector search + keyword search + re-ranking)
    → Context Assembly (chunk selection, prompt construction)
    → LLM Generation (with retrieved context)
    → Post-Processing (citation, filtering, formatting)
    → Response
```
**Use when**: Knowledge-intensive tasks where the LLM needs access to domain-specific or up-to-date information.
**CRISP-DM alignment**: Phase 3 focuses on knowledge base construction and indexing. Phase 4 focuses on retrieval pipeline tuning and prompt engineering. Phase 6 must address knowledge base freshness and retrieval quality monitoring.

### Pattern 4: ML Pipeline with Feature Store
```
Raw Data Sources
    → Feature Engineering Pipelines (batch + streaming)
    → Feature Store (offline store for training, online store for serving)
    → Training Pipeline (reads from offline store → trains model → registers in model registry)
    → Serving Pipeline (reads from online store → runs inference → returns prediction)
    → Monitoring (data drift, model performance, feature health)
    → Retraining Trigger (automated or manual)
```
**Use when**: Multiple models share features, features are expensive to compute, need consistency between training and serving.
**CRISP-DM alignment**: This is the mature version of Phases 3-6, where data preparation and deployment are deeply integrated.

### Pattern 5: Edge / Embedded ML
```
Cloud Training Pipeline
    → Model Export (ONNX, TFLite, Core ML)
    → Model Distribution (OTA update to devices)
    → Edge Inference (on-device prediction)
    → Telemetry Upload (batch/periodic)
    → Central Monitoring + Retraining
```
**Use when**: Low latency required, intermittent connectivity, privacy-sensitive data, cost optimization (avoid cloud inference costs).
**CRISP-DM alignment**: Phase 4 must consider model size and computational constraints. Phase 6 must handle model distribution, versioning across devices, and degraded monitoring.

### Pattern 6: Human-in-the-Loop ML
```
Input
    → Model Prediction (with confidence score)
    → Routing Decision:
        High confidence → Auto-action
        Low confidence → Human Review Queue
    → Human Decision (approve/correct/reject)
    → Action Taken
    → Feedback captured for retraining
```
**Use when**: High-stakes decisions, model confidence varies, human expertise available for ambiguous cases, regulatory requirements.
**CRISP-DM alignment**: Phase 5 must define confidence thresholds. Phase 6 must design the human review workflow and feedback pipeline.

---

## MLOps Maturity Model

Mapped to CRISP-DM phases to help you determine where to invest based on your organization's maturity.

### Level 0: Manual (Ad-hoc)
- **Phase 3**: Manual scripts, copy-paste data preparation
- **Phase 4**: Notebook-based experiments, no tracking
- **Phase 6**: Manual deployment, no monitoring
- **Retraining**: Manual, infrequent, triggered by complaints

### Level 1: Tracked (Repeatable)
- **Phase 3**: Version-controlled scripts, documented steps
- **Phase 4**: Experiment tracking (MLflow/W&B), model registry
- **Phase 6**: Scripted deployment, basic monitoring (is the service up?)
- **Retraining**: Scheduled, semi-automated

### Level 2: Automated (Reliable)
- **Phase 3**: Automated data pipelines (Airflow/Prefect), data validation (Great Expectations)
- **Phase 4**: Automated training pipelines, hyperparameter optimization
- **Phase 6**: CI/CD for models, A/B testing, data drift monitoring
- **Retraining**: Triggered by drift detection or performance degradation

### Level 3: Optimized (Proactive)
- **Phase 3**: Feature store, data contracts, automated quality gates
- **Phase 4**: AutoML for exploration, distributed training, model compression
- **Phase 6**: Canary deployments, shadow mode, full observability stack, automated rollback
- **Retraining**: Continuous learning, online model updates, automated champion-challenger

---

## Tool Selection Decision Trees

### Choosing a Compute Engine
```
Data fits in memory (< ~50 GB)?
├── Yes → pandas / polars / DuckDB
└── No
    ├── Structured SQL queries? → Snowflake / BigQuery / Redshift / DuckDB (out-of-core)
    ├── Complex transformations? → PySpark / Databricks / EMR
    └── Streaming? → Flink / Kafka Streams / Spark Structured Streaming
```

### Choosing a Model Serving Approach
```
Latency requirement?
├── Batch (> 1 hour) → Scheduled job (Airflow/cron) writing to DB/warehouse
├── Near real-time (seconds) → Message queue + consumer service
├── Real-time (< 100ms) → 
│   ├── Simple model? → FastAPI + Docker
│   ├── GPU needed? → Triton / TorchServe / vLLM
│   └── Enterprise scale? → KServe / Seldon / SageMaker Endpoints
└── Edge (on-device) → ONNX Runtime / TFLite / Core ML
```

### Choosing an Experiment Tracker
```
Team size?
├── Solo / Small team → MLflow (open source, local)
├── Medium team → Weights & Biases or MLflow (hosted/managed)
└── Large team / Enterprise → Managed platform (Databricks, SageMaker, Vertex AI)
```

### Choosing a Vector Database (for RAG / Embeddings)
```
Scale and requirements?
├── Prototype / Small (< 1M vectors) → Chroma / FAISS (in-memory)
├── Production / Medium → pgvector (if already using PostgreSQL) / Qdrant / Weaviate
├── Production / Large (> 100M vectors) → Pinecone / Milvus / Weaviate (clustered)
└── Need hybrid search (vector + keyword)? → Elasticsearch with vector plugin / Weaviate / Qdrant
```

### Choosing an Orchestrator
```
Pipeline complexity?
├── Simple sequential → cron + scripts
├── DAG-based, batch → Airflow / Prefect / Dagster
├── ML-specific → Kubeflow Pipelines / Vertex AI Pipelines / SageMaker Pipelines
└── Hybrid (ML + data) → Dagster / Prefect (handle both natively)
```
