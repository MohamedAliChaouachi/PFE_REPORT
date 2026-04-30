---
name: crisp-dm-skill
description: >
  Apply the CRISP-DM (CRoss-Industry Standard Process for Data Mining) methodology to any data science,
  machine learning, AI, or analytics project. Use this skill whenever the user mentions CRISP-DM, data mining
  methodology, ML project lifecycle, data science workflow, model deployment pipeline, or wants to structure
  a data/AI project from business understanding through deployment. Also trigger when users ask about
  project planning for ML/AI, need help with data preparation strategy, model evaluation frameworks,
  or want to map business problems to technical data mining goals. This skill goes beyond the generic
  CRISP-DM reference model — it provides specialized task mappings, process instance templates,
  technology stack recommendations, and architecture patterns for modern data/AI projects.
argument-hint: 'Describe your project context, current phase, and desired output (plan, checklist, deliverable, or review).'
---

# CRISP-DM Methodology Skill

## Overview

CRISP-DM is a six-phase, iterative process model for data mining and data science projects. The phases are not rigid — backtracking and iteration between phases is expected and encouraged. The outer loop is also cyclical: deployed solutions trigger new business questions that feed the next project.

**The six phases**: Business Understanding → Data Understanding → Data Preparation → Modeling → Evaluation → Deployment

**Key principle**: The process is hierarchical with four levels of abstraction:
1. **Phases** — the six top-level stages
2. **Generic Tasks** — stable, complete tasks within each phase
3. **Specialized Tasks** — context-specific instructions (how tasks change based on problem type, domain, tools)
4. **Process Instances** — the actual record of what happened in a specific project

## When to Use This Skill

Trigger this skill for any of the following:
- Structuring a new data science / ML / AI project end-to-end
- Creating a project charter or plan for a data mining engagement
- Mapping business problems to data mining goals
- Designing data preparation pipelines
- Planning model evaluation and deployment strategies
- Conducting project retrospectives on data/AI work
- Building specialized CRISP-DM templates for a specific domain or problem type
- Selecting technology stacks and architectures for data projects

## How to Use This Skill

1. **Identify where the user is in the CRISP-DM lifecycle** — are they starting fresh, mid-project, or retrospecting?
2. **Determine the data mining context** by establishing four dimensions:
   - Application domain (e.g., healthcare, finance, retail, manufacturing)
   - Problem type (classification, prediction, segmentation, dependency analysis, concept description, summarization)
   - Technical aspects (missing values, outliers, high dimensionality, real-time requirements)
   - Tools and techniques (Python/R ecosystem, cloud platforms, specific frameworks)
3. **Map generic tasks to specialized tasks** using the context — see `./phase-details.md`
4. **Recommend architecture and stack** — see `./stacks-and-architecture.md`
5. **Produce deliverables** appropriate to the current phase

## Decision Points and Branching

Use these branch rules while guiding users:
- If business objectives are not measurable, stop and refine scope before Data Understanding.
- If data quality or coverage is insufficient, branch back from Data Understanding to Business Understanding for scope reset.
- If preparation logic is not reproducible, do not proceed to Modeling.
- If technical metrics look good but business criteria are missed, branch from Evaluation back to Business Understanding or Modeling depending on root cause.
- If deployment ownership and monitoring are undefined, block production rollout.

## Completion Checks

A phase is complete only when these checks pass:
- Business Understanding: measurable business success criteria, technical success criteria, risk/cost notes, and approved project plan.
- Data Understanding: data inventory, profiling summary, leakage checks, and quality findings documented.
- Data Preparation: versioned dataset, reproducible transformations, and split strategy justified.
- Modeling: baseline comparison, experiment log, and selected model rationale documented.
- Evaluation: business-facing results summary, go/no-go decision, and known limitations.
- Deployment: runbook, monitoring plan, ownership matrix, and retraining trigger policy.

## Phase Quick Reference

### Phase 1: Business Understanding
**Goal**: Understand what the business needs and translate it into a data mining problem.

Generic Tasks and Outputs:
- **Determine Business Objectives** → Background, Business Objectives, Business Success Criteria
- **Assess Situation** → Inventory of Resources, Requirements/Assumptions/Constraints, Risks & Contingencies, Terminology, Costs & Benefits
- **Determine Data Mining Goals** → Data Mining Goals, Data Mining Success Criteria
- **Produce Project Plan** → Project Plan, Initial Assessment of Tools & Techniques

Critical actions:
- Interview stakeholders to distinguish the *real* business problem from the *stated* one
- Define measurable success criteria in both business terms (e.g., reduce churn by 15%) and technical terms (e.g., AUC > 0.85)
- Perform a cost-benefit analysis — if ROI is unclear, the project shouldn't proceed
- Assess whether the organization has the data, skills, and infrastructure to succeed
- Plan for deployment from day one — don't treat it as an afterthought

### Phase 2: Data Understanding
**Goal**: Get familiar with the data, identify quality issues, and discover initial insights.

Generic Tasks and Outputs:
- **Collect Initial Data** → Initial Data Collection Report
- **Describe Data** → Data Description Report
- **Explore Data** → Data Exploration Report
- **Verify Data Quality** → Data Quality Report

Critical actions:
- Profile every field: type, cardinality, distribution, missing rate, outliers
- Check for data leakage — features that wouldn't be available at prediction time
- Validate that the data actually represents what stakeholders claim it does
- Assess whether the data volume and quality are sufficient for the planned approach
- Document all assumptions — they will be tested during data preparation

### Phase 3: Data Preparation
**Goal**: Construct the final dataset for modeling from raw data. This phase typically consumes 50-70% of project effort.

Generic Tasks and Outputs:
- **Select Data** → Rationale for Inclusion/Exclusion
- **Clean Data** → Data Cleaning Report
- **Construct Data** → Derived Attributes, Generated Records
- **Integrate Data** → Merged Data
- **Format Data** → Reformatted Data
- Overall: **Dataset** + **Dataset Description**

Critical actions:
- Document every transformation — reproducibility is essential
- Build pipelines, not notebooks — every cleaning/feature step should be automated
- Handle missing data with domain-appropriate strategies, not just mean imputation
- Create train/validation/test splits before any feature engineering that uses the target
- Version your datasets — you will iterate

### Phase 4: Modeling
**Goal**: Select and apply modeling techniques, calibrate parameters, iterate.

Generic Tasks and Outputs:
- **Select Modeling Technique** → Modeling Technique, Modeling Assumptions
- **Generate Test Design** → Test Design
- **Build Model** → Parameter Settings, Models, Model Descriptions
- **Assess Model** → Model Assessment, Revised Parameter Settings

Critical actions:
- Start with a simple baseline — always know what "good enough without ML" looks like
- Record all experiments: hyperparameters, metrics, data versions, code versions
- Verify modeling assumptions (e.g., linear regression assumes linearity, normality)
- Compare multiple techniques — don't commit to one approach prematurely
- Iterate between data preparation and modeling as needed

### Phase 5: Evaluation
**Goal**: Ensure the model meets business objectives, not just technical metrics.

Generic Tasks and Outputs:
- **Evaluate Results** → Assessment of Data Mining Results w.r.t. Business Success Criteria, Approved Models
- **Review Process** → Review of Process
- **Determine Next Steps** → List of Possible Actions, Decision

Critical actions:
- Test the model on realistic, real-world scenarios — not just held-out test sets
- Check for bias, fairness, and edge cases that could harm users or the business
- Present results to business stakeholders in their language, not yours
- Decide: deploy, iterate further, or abandon? All three are valid outcomes
- Total output = MODELS + FINDINGS (insights beyond the model matter too)

### Phase 6: Deployment
**Goal**: Make the results usable. Deployment can be as simple as a report or as complex as a real-time scoring system.

Generic Tasks and Outputs:
- **Plan Deployment** → Deployment Plan
- **Plan Monitoring and Maintenance** → Monitoring & Maintenance Plan
- **Produce Final Report** → Final Report, Final Presentation
- **Review Project** → Experience Documentation

Critical actions:
- Define who owns the model in production and who monitors it
- Set up data drift and model performance monitoring from day one
- Document retraining triggers: when to update, who decides, what data to use
- Write the final report for the intended audience — executives need different content than engineers
- Conduct a retrospective and capture lessons learned for future projects

## Context-Driven Mapping

The power of CRISP-DM is in mapping the generic model to your specific context. Read `./phase-details.md` for:
- Specialized task templates per problem type (classification, regression, clustering, NLP, computer vision, recommendation, time series, anomaly detection, GenAI/LLM)
- Domain-specific checklists (healthcare, finance, retail, manufacturing, telecom)
- Common mapping gaps and how to fill them

## Technology Stack and Architecture Selection

Read `./stacks-and-architecture.md` for:
- Stack recommendations mapped to project type and scale
- Reference architectures (batch, real-time, hybrid, edge)
- MLOps maturity model aligned to CRISP-DM phases
- Tool selection decision trees

## Producing a Process Instance

When the user has a concrete project, help them produce a **Process Instance** — the actual record of their specific project organized according to CRISP-DM phases. This includes:

1. **Project Charter**: A single document combining Business Understanding outputs
2. **Data Report**: Combining Data Understanding outputs into one assessment
3. **Preparation Pipeline**: Documented, versioned data preparation code + rationale
4. **Experiment Log**: All modeling experiments with parameters, metrics, decisions
5. **Evaluation Summary**: Business-facing assessment of results + recommendation
6. **Deployment Runbook**: Step-by-step operational guide for putting results into production
7. **Retrospective**: What worked, what didn't, what to do differently next time

For each deliverable, tailor the depth to the project's scale and the audience's needs.
