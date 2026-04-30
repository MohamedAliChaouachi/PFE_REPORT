# CRISP-DM Phase Details: Specialized Tasks, Mapping Gaps, and Process Instances

## Table of Contents
1. [Mapping Framework](#mapping-framework)
2. [Specialized Tasks by Problem Type](#specialized-tasks-by-problem-type)
3. [Specialized Tasks by Domain](#specialized-tasks-by-domain)
4. [Common Mapping Gaps](#common-mapping-gaps)
5. [Process Instance Templates](#process-instance-templates)

---

## Mapping Framework

To specialize CRISP-DM for a specific project, follow this mapping strategy:

1. **Analyze your context** along all four dimensions:
   - Application domain + sub-domain
   - Problem type(s) — often a project combines multiple types
   - Technical challenges specific to your data/environment
   - Available tools, budget, team skills

2. **For each generic task**, apply these operations:
   - **Remove** details not applicable to your context
   - **Add** details specific to your context
   - **Specialize** generic descriptions to your concrete situation
   - **Rename** generic terms to domain-specific terms for clarity

3. **Choose your mapping scope**:
   - **Mapping for the present**: A one-time adaptation for a single project. Quick, pragmatic.
   - **Mapping for the future**: A reusable specialized process model for repeated use in similar contexts (e.g., "our standard churn prediction process"). Worth the extra investment if you run similar projects regularly.

---

## Specialized Tasks by Problem Type

### Classification / Supervised Learning (Discrete Target)

**Business Understanding specializations:**
- Determine if the classification boundary is well-defined (binary vs. multi-class vs. multi-label)
- Define the cost of false positives vs. false negatives — this drives threshold selection later
- Establish the minimum acceptable precision/recall/F1 for each class
- Determine if class probabilities are needed or just hard labels
- Assess class imbalance: what is the prior distribution of classes?

**Data Understanding specializations:**
- Check target variable distribution — flag if imbalance exceeds 1:10
- Analyze separability: are there features that clearly distinguish classes?
- Identify potential label noise (mislabeled training examples)
- Check temporal stability: does the class definition drift over time?

**Data Preparation specializations:**
- Handle class imbalance: oversampling (SMOTE), undersampling, class weights, or synthetic data
- Encode categorical variables appropriately for the chosen model family
- Create time-aware splits if temporal ordering matters — never shuffle time-series for classification
- Engineer features based on domain knowledge of what distinguishes classes

**Modeling specializations:**
- Start with logistic regression or decision tree as interpretable baseline
- Compare at least one linear model, one tree-based model, and (if scale allows) one neural approach
- Tune classification threshold using the business cost matrix, not just maximizing accuracy
- For multi-class: decide one-vs-rest vs. one-vs-one vs. native multi-class
- Evaluate using confusion matrix, precision/recall by class, ROC-AUC, PR-AUC, calibration curves

**Evaluation specializations:**
- Present results as lift/gain curves if the business thinks in terms of targeting
- Simulate deployment: score a holdout period and compare predicted vs. actual decisions
- Assess fairness across protected groups if applicable
- Check calibration: do predicted probabilities match observed frequencies?

---

### Prediction / Regression (Continuous Target)

**Business Understanding specializations:**
- Define acceptable error ranges in business units (dollars, hours, units)
- Determine if point predictions or prediction intervals are needed
- Establish if the relationship is expected to be linear, non-linear, or unknown
- Clarify the prediction horizon for time-dependent targets

**Data Understanding specializations:**
- Analyze the target distribution: skewness, outliers, floor/ceiling effects
- Check for heteroscedasticity (error variance changing with prediction level)
- Identify if the target needs transformation (log, Box-Cox)
- Assess multicollinearity among predictors

**Data Preparation specializations:**
- Transform skewed target if needed (log transform for right-skewed targets)
- Normalize/standardize features for distance-based and gradient-based models
- Create lag features and rolling aggregates for time-series prediction
- Handle outliers in the target: winsorize, clip, or model separately

**Modeling specializations:**
- Baseline: mean prediction, linear regression, or naive seasonal model for time series
- Compare linear regression, regularized regression (Ridge/Lasso/ElasticNet), tree ensembles, neural nets
- Evaluate using MAE, RMSE, MAPE, R², and residual analysis
- Check residual plots for patterns — non-random residuals indicate model misspecification
- For time series: use walk-forward validation, not random cross-validation

**Evaluation specializations:**
- Present error in business units, not abstract metrics
- Show prediction intervals alongside point predictions
- Analyze error distribution: are errors symmetric? Are large errors concentrated in a subpopulation?
- Backtest on multiple historical periods to assess stability

---

### Segmentation / Clustering (Unsupervised)

**Business Understanding specializations:**
- Define what makes a "useful" segment in business terms (actionable, stable, interpretable, distinct)
- Determine the desired number of segments or acceptable range
- Establish how segments will be used downstream (targeting, personalization, resource allocation)
- Define whether segments should be mutually exclusive or overlapping

**Data Understanding specializations:**
- Analyze variable scales — clustering is sensitive to scale differences
- Identify natural groupings through visualization (PCA scatter plots, t-SNE)
- Check for outliers that could dominate cluster formation
- Assess if the feature space is appropriate for distance-based methods

**Data Preparation specializations:**
- Standardize all features to comparable scales
- Handle mixed data types: numeric, categorical, ordinal — choose appropriate distance metrics
- Reduce dimensionality if the feature space is very high
- Consider creating composite features that capture segment-relevant behavior

**Modeling specializations:**
- Compare multiple algorithms: K-means, hierarchical, DBSCAN, Gaussian mixture models
- Use multiple cluster validity indices: silhouette, Calinski-Harabasz, Davies-Bouldin, elbow method
- Try different numbers of clusters and compare interpretability
- Profile each cluster: what makes it distinct? Can you name it in business terms?

**Evaluation specializations:**
- Validate segments with domain experts — do they recognize the groups?
- Test segment stability: does re-running on different samples produce similar segments?
- Measure actionability: can the business actually do something different for each segment?
- Check temporal stability: do segments hold over time or do members constantly switch?

---

### NLP / Text Mining

**Business Understanding specializations:**
- Define the text source (documents, chat logs, social media, reviews) and its characteristics
- Determine the NLP task type: classification, NER, sentiment, summarization, generation, Q&A
- Establish language(s), domain-specific vocabulary, and expected text length
- Define human-level performance benchmark if possible

**Data Understanding specializations:**
- Analyze text statistics: length distribution, vocabulary size, language mix
- Check for encoding issues, HTML artifacts, emoji, special characters
- Identify domain-specific terminology and jargon
- Assess label quality for supervised tasks — inter-annotator agreement

**Data Preparation specializations:**
- Text cleaning: normalize casing, remove noise, handle abbreviations
- Tokenization strategy: word-level, subword (BPE/WordPiece), character-level
- For classical ML: TF-IDF, n-grams, topic model features
- For deep learning: pre-trained embeddings (Word2Vec, GloVe) or transformer tokenization
- For LLM-based: prompt engineering, few-shot examples, retrieval augmentation

**Modeling specializations:**
- Classical baseline: TF-IDF + Logistic Regression or SVM
- Deep learning: fine-tuned transformers (BERT, RoBERTa for understanding; GPT/T5 for generation)
- LLM-based: prompt engineering, fine-tuning, or RAG pipelines
- Evaluate using task-appropriate metrics: accuracy/F1 for classification, BLEU/ROUGE for generation, exact match/F1 for Q&A

---

### Time Series Forecasting

**Business Understanding specializations:**
- Define forecast horizon (next hour, day, week, month, year)
- Determine if point forecasts or probabilistic forecasts are needed
- Identify known future events that affect the forecast (promotions, holidays, planned changes)
- Establish the cadence of forecast updates

**Data Understanding specializations:**
- Decompose into trend, seasonality, and residuals
- Test for stationarity (ADF test, KPSS test)
- Identify seasonality patterns at multiple frequencies
- Check for structural breaks or regime changes

**Data Preparation specializations:**
- Create lag features, rolling statistics, and calendar features
- Handle missing time steps: interpolation vs. explicit missing indicators
- Create exogenous feature forecasts if using external predictors
- Split data temporally — never randomly shuffle time series

**Modeling specializations:**
- Statistical baselines: naive, seasonal naive, exponential smoothing, ARIMA/SARIMA
- ML approaches: gradient-boosted trees with lag features, Prophet, NeuralProphet
- Deep learning: LSTM, Transformer-based (Temporal Fusion Transformer, TimesFM)
- Evaluate using MAE, RMSE, MAPE, MASE, and coverage for prediction intervals
- Always use walk-forward or expanding-window cross-validation

---

### Anomaly Detection

**Business Understanding specializations:**
- Define what constitutes an "anomaly" — is it rare? Dangerous? Costly?
- Determine the expected anomaly rate (1%, 0.1%, 0.001%?)
- Establish the cost of missed anomalies vs. false alarms
- Define the required detection latency (real-time vs. batch)

**Data Understanding specializations:**
- Characterize "normal" behavior thoroughly before looking for anomalies
- Identify known historical anomalies if any exist (for supervised/semi-supervised approaches)
- Check for concept drift: does "normal" change over time?
- Analyze feature correlations — anomalies often appear in multi-variate relationships

**Modeling specializations:**
- Unsupervised: Isolation Forest, Local Outlier Factor, autoencoders, one-class SVM
- Semi-supervised: train on clean/normal data only, flag deviations
- Supervised (if labeled anomalies exist): treat as extreme class imbalance classification
- Statistical: control charts, z-score thresholds, change-point detection
- Evaluate: precision/recall at various thresholds, area under PR curve, time-to-detection

---

### Generative AI / LLM Applications

**Business Understanding specializations:**
- Define the generation task: content creation, code generation, summarization, conversation, data augmentation
- Establish quality criteria: factual accuracy, style, safety, brand voice compliance
- Determine acceptable latency and cost per generation
- Assess risk: what happens if the model generates harmful, biased, or incorrect content?
- Define human-in-the-loop requirements: full automation vs. human review

**Data Understanding specializations:**
- Audit training/fine-tuning data for quality, bias, PII, and copyright concerns
- For RAG: assess knowledge base coverage, freshness, and quality
- Evaluate baseline LLM performance on representative tasks before customization
- Identify failure modes: hallucination patterns, edge cases, adversarial inputs

**Data Preparation specializations:**
- Curate high-quality examples for fine-tuning or few-shot prompting
- Build and index knowledge bases for RAG pipelines
- Create evaluation datasets with human-written gold standards
- Design prompt templates with clear instructions, examples, and guardrails

**Modeling specializations:**
- Prompt engineering: zero-shot → few-shot → chain-of-thought → tool use
- Fine-tuning: LoRA, QLoRA, full fine-tuning — choose based on data volume and budget
- RAG: retrieval pipeline design, chunking strategy, re-ranking, citation
- Evaluate: human evaluation, automated metrics (BLEU, ROUGE, BERTScore), LLM-as-judge, factuality checks, safety red-teaming

**Deployment specializations:**
- Implement content filters and safety guardrails
- Set up caching and rate limiting for cost control
- Monitor for prompt injection and adversarial use
- Establish feedback loops for continuous improvement
- Plan for model updates (new LLM versions, knowledge base refreshes)

---

## Specialized Tasks by Domain

### Healthcare / Life Sciences
- **Business Understanding**: Involve clinicians, IRB/ethics boards, define regulatory constraints (HIPAA, GDPR for health data)
- **Data Understanding**: Handle ICD codes, lab values, unstructured clinical notes; assess selection bias in patient populations
- **Data Preparation**: De-identify PHI, handle irregular time intervals between observations, address censored survival data
- **Modeling**: Prioritize interpretability for clinical adoption; validate across patient subgroups; handle small datasets via transfer learning
- **Evaluation**: Clinical validation studies, comparison to current clinical practice, sensitivity analysis on subgroups
- **Deployment**: Integration with EHR systems, FDA/CE regulatory pathways, clinician training and change management

### Finance / Banking / Insurance
- **Business Understanding**: Define regulatory requirements (Basel, Solvency, PSD2), model risk management standards (SR 11-7)
- **Data Understanding**: Handle transaction data at scale, time-series financial data, alternative data sources
- **Data Preparation**: Feature engineering for financial behavior (recency, frequency, monetary), handle currency/timezone issues
- **Modeling**: Stress testing, backtesting across market regimes, explainability requirements for regulated models
- **Evaluation**: Regulatory model validation, out-of-time validation, stability analysis (PSI, CSI)
- **Deployment**: Model governance, champion-challenger frameworks, real-time scoring latency requirements

### Retail / E-commerce
- **Business Understanding**: Map to customer lifecycle (acquisition, engagement, retention, reactivation)
- **Data Understanding**: Clickstream data, transaction data, product catalogs, inventory; handle seasonality
- **Data Preparation**: Create customer-level features from transaction-level data, handle cold-start for new products/customers
- **Modeling**: Recommendation engines, demand forecasting, price optimization, customer lifetime value
- **Evaluation**: A/B testing in production, incremental lift measurement, cannibalization analysis
- **Deployment**: Real-time recommendation serving, batch scoring for campaigns, integration with marketing platforms

### Manufacturing / IoT
- **Business Understanding**: Define predictive maintenance vs. quality control vs. process optimization goals
- **Data Understanding**: Sensor data at high frequency, handle missing sensors, synchronize multiple data streams
- **Data Preparation**: Signal processing (FFT, wavelets), feature extraction from time series, handle sensor drift
- **Modeling**: Survival analysis for remaining useful life, anomaly detection for fault detection, process control models
- **Evaluation**: Validate against maintenance records, cost of false alarms vs. missed failures
- **Deployment**: Edge deployment, real-time inference, integration with SCADA/MES systems

---

## Common Mapping Gaps

These are gaps that frequently appear when mapping the generic CRISP-DM model to real projects. Address them proactively.

### Gap 1: MLOps and Continuous Delivery are Absent
CRISP-DM was written in 2000 — it treats deployment as a one-time event. Modern projects need:
- **CI/CD for ML**: Automated testing, validation, and deployment pipelines
- **Model versioning**: Track models, data, code, and configuration together
- **A/B testing and canary deployments**: Gradual rollout, not big-bang deployment
- **Monitoring and observability**: Data drift, model performance, system health
- **Automated retraining**: Triggered by drift detection or on a schedule

**How to fill**: Add an "MLOps" dimension to Phase 6 (Deployment) and create a feedback loop back to Phase 3 (Data Preparation) and Phase 4 (Modeling).

### Gap 2: Ethics, Fairness, and Responsible AI
CRISP-DM doesn't address:
- **Bias auditing**: Testing model performance across demographic groups
- **Fairness constraints**: Equal opportunity, demographic parity, calibration across groups
- **Explainability**: SHAP, LIME, attention visualization, counterfactual explanations
- **Privacy**: Differential privacy, federated learning, data minimization
- **Environmental impact**: Carbon footprint of training large models

**How to fill**: Add an Ethics & Fairness checklist to Phase 1 (Business Understanding) and Phase 5 (Evaluation). Make it a gate — don't proceed to deployment without passing it.

### Gap 3: Data Governance and Lineage
- **Data catalog**: What data exists, who owns it, how it can be used
- **Data lineage**: Track transformations from raw data to model features
- **Access control**: Who can access what, audit trail
- **Data contracts**: Agreements between data producers and consumers
- **Compliance**: GDPR, CCPA, industry-specific regulations

**How to fill**: Add data governance checkpoints to Phase 2 (Data Understanding) and Phase 3 (Data Preparation).

### Gap 4: Experiment Tracking and Reproducibility
- **Experiment management**: Log every run with parameters, metrics, artifacts
- **Reproducibility**: Pin random seeds, library versions, data versions, environment
- **Collaboration**: Share experiments across team members

**How to fill**: Add experiment tracking as a required output of Phase 4 (Modeling).

### Gap 5: Human-in-the-Loop and Feedback Loops
- **Active learning**: Use model uncertainty to prioritize human labeling
- **Feedback collection**: Capture user corrections and incorporate into retraining
- **Label quality**: Measure and improve annotation consistency

**How to fill**: Add feedback loop design to Phase 6 (Deployment) and connect it back to Phase 2 (Data Understanding).

### Gap 6: Team Roles and Cross-Functional Collaboration
CRISP-DM references "the data mining engineer" but modern projects involve:
- Data engineers (pipelines, infrastructure)
- ML engineers (model training, optimization)
- Data scientists (analysis, experimentation)
- Domain experts (business knowledge, validation)
- ML/DevOps engineers (deployment, monitoring)
- Product managers (requirements, prioritization)

**How to fill**: Define RACI matrix during Phase 1 (Business Understanding) and update throughout.

---

## Process Instance Templates

### Template: Classification Project Instance

```
PROJECT: [Project Name]
DATE: [Start Date] — [End Date]
TEAM: [Team Members and Roles]

== PHASE 1: BUSINESS UNDERSTANDING ==
Business Objective: [What the business wants to achieve]
Business Success Criteria: [Measurable business metrics]
Data Mining Goal: [Technical translation — e.g., "classify customers as churn/no-churn"]
Data Mining Success Criteria: [Technical metrics — e.g., "AUC > 0.82, Recall > 0.70"]
Constraints: [Timeline, budget, legal, data access]
Risks: [Key risks and contingency plans]
Approved Plan: [High-level project plan with milestones]

== PHASE 2: DATA UNDERSTANDING ==
Data Sources: [List sources, volumes, access methods]
Data Profile: [Key statistics — rows, columns, types, missing rates]
Quality Issues: [Identified problems with data quality]
Key Findings: [Insights from exploration — class distribution, key correlations]
Feasibility Assessment: [Is the data sufficient for the stated goal?]

== PHASE 3: DATA PREPARATION ==
Feature Engineering: [New features created and rationale]
Data Cleaning: [Actions taken — imputation, outlier handling, deduplication]
Transformations: [Encoding, scaling, aggregation]
Split Strategy: [Train/validation/test split rationale and sizes]
Final Dataset: [Description — rows, columns, target distribution]

== PHASE 4: MODELING ==
Baseline: [Simple model performance]
Experiments: [For each experiment: technique, params, metrics]
Best Model: [Selected model with justification]
Model Description: [How the model works, key features, interpretability]
Assumptions: [What the model assumes about the data]

== PHASE 5: EVALUATION ==
Business Evaluation: [Does it meet business success criteria?]
Fairness Check: [Performance across subgroups]
Process Review: [What went well, what could improve]
Decision: [Deploy / Iterate / Abandon — with rationale]

== PHASE 6: DEPLOYMENT ==
Deployment Method: [Batch scoring / API / Embedded / Report]
Monitoring Plan: [What to monitor, alerting thresholds]
Maintenance Plan: [Retraining schedule, data refresh cadence]
Documentation: [Links to final report, runbook, model card]
Lessons Learned: [Key takeaways for future projects]
```

### Template: GenAI/LLM Project Instance

```
PROJECT: [Project Name]
DATE: [Start Date] — [End Date]

== PHASE 1: BUSINESS UNDERSTANDING ==
Use Case: [What the LLM application should do]
Success Criteria: [Quality, latency, cost, safety thresholds]
Risk Assessment: [Hallucination impact, brand risk, legal exposure]
Human-in-the-Loop: [Where humans review before output reaches users]

== PHASE 2: DATA UNDERSTANDING ==
Knowledge Sources: [Documents, databases, APIs for RAG]
Evaluation Data: [Gold-standard examples for measuring quality]
Failure Modes: [Known LLM weaknesses for this task]
Baseline Assessment: [Off-the-shelf LLM performance on sample tasks]

== PHASE 3: DATA PREPARATION ==
Knowledge Base: [Chunking strategy, indexing, metadata]
Prompt Templates: [System prompts, few-shot examples, guardrails]
Fine-tuning Data: [If applicable — curation, format, quality]
Test Suites: [Adversarial inputs, edge cases, safety tests]

== PHASE 4: MODELING ==
Architecture: [Direct prompting / RAG / Fine-tuned / Agent]
Prompt Iterations: [Version history of prompt engineering]
Retrieval Pipeline: [Embedding model, vector store, re-ranker, top-k]
Model Selection: [Which LLM, why, cost/quality tradeoff]

== PHASE 5: EVALUATION ==
Quality Assessment: [Human eval results, automated metrics]
Safety Audit: [Red-teaming results, content filter effectiveness]
Cost Analysis: [Per-request cost, total projected cost]
Decision: [Ship / Iterate / Pivot]

== PHASE 6: DEPLOYMENT ==
Infrastructure: [API gateway, caching, rate limiting]
Guardrails: [Input/output filtering, PII detection]
Monitoring: [Quality sampling, latency, cost, error rates]
Feedback Loop: [How user corrections flow back to improvement]
```

### Template: Time Series Forecasting Instance

```
PROJECT: [Project Name]
DATE: [Start Date] — [End Date]

== PHASE 1: BUSINESS UNDERSTANDING ==
Forecast Target: [What to predict]
Forecast Horizon: [How far ahead]
Update Cadence: [How often forecasts are refreshed]
Business Success Criteria: [Acceptable error in business units]

== PHASE 2: DATA UNDERSTANDING ==
Time Range: [Start to end of available history]
Granularity: [Hourly / Daily / Weekly / Monthly]
Seasonality: [Identified patterns and frequencies]
Exogenous Variables: [External factors that influence the target]
Stationarity: [Test results and implications]

== PHASE 3: DATA PREPARATION ==
Temporal Features: [Lag features, rolling statistics, calendar features]
External Features: [Holiday indicators, weather, economic indicators]
Missing Handling: [Interpolation strategy for gaps]
Split: [Training window, validation window, test window — all temporal]

== PHASE 4: MODELING ==
Statistical Baseline: [Naive, seasonal naive, ETS, ARIMA results]
ML Models: [Gradient boosted trees, Prophet, neural approaches]
Ensemble: [If applicable — how models are combined]
Backtesting: [Walk-forward validation results across multiple origins]

== PHASE 5: EVALUATION ==
Accuracy: [MAE, RMSE, MAPE across horizons]
Reliability: [Prediction interval coverage]
Business Impact: [Forecast error translated to business cost]
Decision: [Deploy with which model, at which horizon]

== PHASE 6: DEPLOYMENT ==
Serving: [Batch precomputed / On-demand / Dashboard]
Refresh: [Automated retraining pipeline]
Monitoring: [Forecast accuracy tracking, drift detection]
Escalation: [What happens when forecasts degrade]
```
