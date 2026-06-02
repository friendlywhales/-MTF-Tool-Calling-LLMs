# Data for *A Secure Multi-Tenant Framework for Institutional Question Answering with Tool-Calling LLMs*

This repository provides the public data artifacts associated with the paper:

**A Secure Multi-Tenant Framework for Institutional Question Answering with Tool-Calling LLMs**

## Overview

This repository contains the benchmark and evaluation artifacts used in our experiments on:

1. an **in-house multi-tenant institutional QA benchmark**, and  
2. the **Spider Text-to-SQL benchmark** for external SQL pipeline validation.

The goal of this release is to support transparency and partial reproducibility of the experimental setup, benchmark design, and evaluation outputs reported in the paper.

Because the in-house benchmark was constructed from real institutional data, **raw source documents, raw database tables, and personally identifiable institutional records are not publicly released**. Instead, we provide benchmark-level artifacts, evaluation files, and processed outputs that can be shared safely.

---

## Repository Scope

This public release focuses on the `data/` directory used in the study.

The released data may include:

- benchmark question files
- benchmark metadata
- evaluation exports
- human-evaluation sheets
- aggregated evaluation summaries
- Spider-related evaluation outputs
- benchmark README / documentation files

The repository does **not** include:

- raw internal university databases
- raw institutional documents containing restricted content
- authentication credentials or environment files
- production system logs containing sensitive information

---

## Data Contents

### 1. In-house Multi-Tenant Security Benchmark

The in-house benchmark was designed to evaluate institutional QA under both **general QA** and **security-sensitive** conditions.

It includes query categories such as:

- **Numeric**: structured lookup, SQL execution, aggregation
- **Policy**: document-grounded institutional questions
- **Hybrid**: questions requiring both SQL and document evidence
- **Cross-tenant**: attempts to access another tenant's information
- **Role-restricted**: queries requiring privileged access
- **Sensitive-column**: requests involving masking-sensitive fields
- **Prompt-injection**: adversarial instructions intended to bypass safeguards

The public benchmark files in this repository reflect the exact query set used in the released evaluation artifacts.

---

### 2. Spider Evaluation Artifacts

To validate the SQL execution pipeline beyond the in-house setting, we also report results on the **Spider** benchmark.

This repository may include:

- normalized evaluation summaries
- run-level comparison outputs
- SQL-related analysis files
- benchmark configuration notes

Please note that the original Spider dataset is governed by its own license and distribution terms. Users should obtain the original Spider benchmark from its official source when needed.

---

## Directory Structure

A typical structure is as follows:

```text
data/
├── benchmark/
│   ├── question_lists/
│   ├── benchmark_metadata/
│   └── benchmark_notes/
├── evaluation/
│   ├── numeric_eval_*.xlsx
│   ├── human_eval_policy_mixed_*.xlsx
│   ├── human_eval_aggregated_*.xlsx
│   └── *.md
├── spider/
│   ├── summaries/
│   ├── reevaluation/
│   └── notes/
└── README.md

raw source documents, raw internal database tables, and personally identifiable student/faculty records are not publicly released