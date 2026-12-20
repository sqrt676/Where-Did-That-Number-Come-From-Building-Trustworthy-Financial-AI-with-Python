# Where Did That Number Come From? Building Trustworthy Financial AI with Python

**PyCon US 2027 | 30-minute Talk | Technical demo and design companion**

An AI assistant reads a financial report, finds the relevant table, and produces a confident answer. The problem: a correct-looking answer can still use the wrong units, reporting period, formula, or citation.

This repository explores how ordinary Python validation can check numerical claims before an AI-generated financial answer is treated as reliable. The goal is not another finance chatbot or stock-picking model. It is a small, explainable verification layer that makes it easier to spot errors and trace where a number came from.

> **Scope:** This README describes the planned demonstration and validation approach. Do not interpret the architecture as implemented or independently audited unless supporting code and tests are published in this repository.

## The problem in one example

Suppose a model sees these **synthetic** annual revenue figures:

| Period | Revenue (USD billions) |
| --- | ---: |
| Previous year | 11.2 |
| Current year | 12.4 |

The assistant reports: *"Revenue increased by 18%."* This is incorrect. A deterministic calculation gives approximately **10.71%**.

```python
from decimal import Decimal, ROUND_HALF_UP

previous = Decimal("11.2")
current = Decimal("12.4")
claimed_growth = Decimal("18.00")

actual_growth = ((current - previous) / previous * 100).quantize(
    Decimal("0.01"), rounding=ROUND_HALF_UP
)

print(f"Claim: {claimed_growth}% | Verified: {actual_growth}%")
assert actual_growth == Decimal("10.71")
assert claimed_growth != actual_growth
```

The harder problem is ensuring that the underlying values come from the right source, refer to the same metric and period, and use compatible units.

## Proposed verification workflow

```text
Public filing or synthetic financial dataset
          |
Extract financial facts + source metadata
          |
LLM produces a structured numerical claim
          |
Python checks: schema / calculation / units / dates / evidence
          |
Verified calculation, flagged inconsistency, or needs review
```

The verification layer should not silently overwrite an AI answer with a guessed correction. When evidence is incomplete or contradictory, the correct output may be **needs review**.

## Minimal financial fact record

A financial number should carry enough metadata to be checked independently. The values below are synthetic:

```json
{
  "metric": "revenue",
  "value": "12.4",
  "currency": "USD",
  "scale": "billions",
  "period_end": "2025-12-31",
  "period_type": "FY",
  "document_id": "synthetic-annual-report",
  "source_location": "income-statement/table-1"
}
```

A citation string alone is not proof. A verifier needs to check that the cited source supports the claimed metric, value, period, and units.

## Python tools and responsibilities

| Tool | Responsibility |
| --- | --- |
| `pandas` | Load and normalize tabular financial data |
| `Pydantic` | Validate fact and claim schemas |
| `decimal.Decimal` | Perform predictable decimal arithmetic |
| `pytest` | Exercise valid cases and seeded errors |
| LLM interface (optional) | Generate candidate answers or structured claims |

Core numerical checks should run from saved model outputs so the demonstration does not depend on a paid LLM API or live service.

## Failure scenarios

1. **Arithmetic:** The source values are right, but the percentage is wrong.
2. **Scale:** Millions are mistakenly treated as billions.
3. **Period:** Quarterly and annual values are compared as though they cover the same period.
4. **Definition:** Similarly named metrics use different accounting definitions.
5. **Provenance:** The citation does not support the claimed figure.
6. **Missing evidence:** A confident answer has no defensible source or calculation path.

## Evaluation plan

- Does the check catch deliberately seeded numerical errors?
- Does it avoid flagging valid claims unnecessarily?
- Can the output explain why a claim was flagged?
- Can every verified figure be connected to a specific source and period?
- What error categories remain outside deterministic validation?

Published evaluation results must identify datasets, scoring rules, and test cases. Synthetic exercise outcomes must not be described as real-filing performance.

## Planned repository additions

- Small synthetic or appropriately licensed public datasets.
- Pydantic schemas for facts, citations, and numerical claims.
- Verification functions for calculations, scale, periods, and evidence.
- Pytest cases for valid claims and seeded errors.
- A reproducible command-line or notebook demonstration.

## Limits and data policy

A passed arithmetic check does not prove that an AI answer is factually correct. Source authenticity, metric definitions, document amendments, extraction mistakes, and missing context may require human review.

This is a technical education project. It provides no investment recommendations or financial advice. Use public or synthetic data only; do not commit employer, client, or confidential financial information.

## Conference context

- **Event:** PyCon US 2027
- **Format:** Talk (30 minutes)
- **Topic:** Python, financial data, AI evaluation, numerical correctness, and source provenance
- **Author:** Sumit Pandey ([@sqrt676](https://github.com/sqrt676))
