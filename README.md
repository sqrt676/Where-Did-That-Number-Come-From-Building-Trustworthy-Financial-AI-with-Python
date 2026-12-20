# Where Did That Number Come From? Building Trustworthy Financial AI with Python

**PyCon US 2027 · 30-minute Talk**

## A verification layer for numerical AI

Financial answers are not reliable merely because they are plausible. A model may calculate with the wrong scale, compare incompatible periods, apply an invalid formula, or cite a source that does not support the claim.

This project explores a practical Python-based answer-verification system: one that evaluates the numerical claim independently, checks its evidence, and exposes why the result is accepted, rejected, or held for review.

The objective is not to build another finance chatbot or trading model. It is to add an explainable trust boundary between model-generated prose and the number it asks the reader to believe.

## The failure is in the reasoning, not just the data

Consider a synthetic annual revenue table:

| Period | Revenue (USD billions) |
| --- | ---: |
| Previous year | 11.2 |
| Current year | 12.4 |

An assistant may answer:

> **Revenue increased by 18%.**

The claim is fluent, confident, and wrong. Applying the source values with decimal arithmetic produces **10.71%**:

```python
from decimal import Decimal, ROUND_HALF_UP

previous = Decimal("11.2")
current = Decimal("12.4")
claimed_growth = Decimal("18.00")

verified_growth = ((current - previous) / previous * 100).quantize(
    Decimal("0.01"), rounding=ROUND_HALF_UP
)

assert verified_growth == Decimal("10.71")
assert claimed_growth != verified_growth
```

Arithmetic is only the first line of defense. A production-quality verification design must also establish that the values describe the same metric, reporting period, currency, scale, accounting basis, and source document.

## Verification architecture

```text
Financial source
      │
      ▼
Structured fact extraction ── source location + provenance
      │
      ▼
Model-generated numerical claim
      │
      ▼
Deterministic verification pipeline
      ├── Schema validation
      ├── Decimal arithmetic
      ├── Unit and scale normalization
      ├── Reporting-period compatibility
      ├── Metric-definition checks
      └── Source-evidence resolution
      │
      ▼
Verified · Rejected · Needs review
```

The verifier does not silently overwrite a model's answer with a guessed correction. It produces an auditable outcome and preserves the distinction between a verified calculation, a detected inconsistency, and insufficient evidence.

## A provenance-aware fact model

A financial fact must carry more than a number and a citation:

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

This structure enables independent checks across the claim, calculation, and source. A citation is a pointer; provenance is the evidence that supports the complete numerical statement.

## The trust envelope

| Check | Question answered |
| --- | --- |
| Schema | Does the claim contain every required field? |
| Arithmetic | Does the claimed result match the source values? |
| Scale | Are millions, billions, and currencies represented consistently? |
| Period | Do the operands describe compatible reporting periods? |
| Definition | Do the values represent the same accounting metric? |
| Provenance | Does the cited source actually support the statement? |
| Sufficiency | Is the available evidence strong enough to decide? |

The pipeline is intentionally conservative: when evidence is missing or contradictory, the defensible result is **needs review** rather than an unsupported correction.

## Failure classes demonstrated

- **Calculation drift:** valid values with an incorrect percentage, ratio, or formula.
- **Scale conversion:** millions interpreted as billions, or nominal values compared across incompatible units.
- **Temporal mismatch:** quarterly and annual figures combined as though they cover the same period.
- **Semantic drift:** similarly named metrics with different accounting definitions.
- **Broken provenance:** a valid-looking citation that does not support the claimed figure.
- **Evidence gaps:** confident language with no complete calculation path or source trace.

## Design and tooling

| Technology | Role |
| --- | --- |
| Python | Verification orchestration and typed domain logic |
| `Decimal` | Exact, explicitly rounded decimal arithmetic |
| `Pydantic` | Strong schemas for facts, citations, and claims |
| `pandas` | Tabular extraction and normalized data preparation |
| `pytest` | Regression coverage for valid claims and failure modes |
| Optional LLM adapter | Structured claim generation or saved-output processing |

Core verification remains deterministic and reproducible. Saved model outputs allow the demonstration to run without a paid API or live service.

## Evaluation framework

A useful evaluation should measure more than whether an answer looks correct:

- Does the verifier catch deliberately seeded numerical failures?
- How often does it preserve valid claims without false positives?
- Can the result explain the specific failure mode and evidence gap?
- Can every accepted figure be traced to a source, period, and calculation?
- Which ambiguity classes require judgment outside deterministic validation?

Synthetic examples are valuable for controlled demonstrations, while real-world public filings introduce harder challenges such as extraction noise, amendments, and inconsistent presentation.

## Scope and responsibility

A passed numerical check is a meaningful trust signal, not a complete fact-authentication guarantee. Source quality, metric interpretation, document amendments, extraction errors, and missing context can still require human review.

This is a technical education project using public or synthetic data. It provides no investment recommendations or financial advice and does not assess the value or risk of any security.

## Conference context

- **Event:** PyCon US 2027
- **Format:** 30-minute talk
- **Topic:** Python, financial data, AI evaluation, numerical correctness, and provenance
- **Author:** Sumit Pandey ([`@sqrt676`](https://github.com/sqrt676))
