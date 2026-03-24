CSDF — Collapse–Stasis Diagnostic Framework

Overview

CSDF (Collapse–Stasis Diagnostic Framework) is a structural diagnostic method for identifying failure risk in high-agency systems.

It evaluates how a system behaves, not what it intends or claims.

CSDF is designed to detect:

- signal degradation
- decision instability
- governance drift
- hidden failure modes

---

Core Principle

«CSDF evaluates structure, not truth.»

It does not determine:

- correctness
- morality
- alignment
- intent

It strictly analyzes structural integrity under operation.

---

Framework Structure

CSDF evaluates systems across 4 domains, each containing 6 scoring inputs:

1. Feedback & Signal

Integrity of input/output flow and feedback loops

2. Decision Structure

Consistency and stability of decision-making

3. Governance vs Reality

Gap between intended behavior and actual behavior

4. Stasis & Masking

Hidden failure, repetition, and false stability

---

Scoring Model

Each input is scored on a 0–2 scale:

- 0 → Stable (no structural issue)
- 1 → Degraded (emerging issue)
- 2 → Critical (active failure condition)

Aggregation

- Domain Score = average of 6 inputs
- Overall Score = average of all 24 inputs

---

Classification Bands

Score Range| Classification
0.0 – 0.5| Stable
0.5 – 1.0| Watch
1.0 – 1.5| Degrading
1.5 – 2.0| High Collapse Risk

---

Example Output

{
  "classification": "Degrading",
  "scores": {
    "feedback_signal": 1.3,
    "decision_structure": 1.1,
    "governance_vs_reality": 0.9,
    "stasis_masking": 1.4,
    "overall": 1.175
  },
  "notes": "Signal drift and repetition patterns detected"
}

---

Use Cases

CSDF is domain-agnostic and can be applied to:

- LLM systems and AI pipelines
- autonomous agents
- organizational decision structures
- software systems under load
- complex workflows and automation

---

Design Constraints

CSDF is intentionally limited in scope:

- No prescriptive recommendations
- No optimization strategies
- No evaluation of correctness or quality

This ensures:

- consistency
- portability
- objective structural analysis

---

Specification

The full framework definition is located in:

/spec/csdf_v1.md

This includes:

- all 24 scoring inputs
- definitions and scoring criteria
- classification logic

---

Quick Start

Clone the repository:

git clone https://github.com/your-username/csdf.git
cd csdf

Run the reference implementation:

python reference_impl/python/csdf.py examples/sample_input.json

---

Reference Implementations

- Python (baseline implementation)
- Rust (for high-performance systems integration)

These are reference models, not canonical enforcement layers.

---

Example Data

Example inputs and outputs are available in:

/examples

These demonstrate:

- real scoring scenarios
- expected output format
- classification behavior

---

Intended Usage

CSDF is designed to be used as:

- a diagnostic overlay
- a secondary evaluation layer
- a structural audit tool

It is not a control system or decision engine.

---

Versioning

Current version: v1.0

Future versions may refine:

- scoring precision
- measurement strategies
- domain-specific mappings

---

License

"MIT License" (LICENSE)

---

Contributing

Contributions should maintain:

- strict structural definitions
- non-overlapping inputs
- clarity and testability

Avoid:

- philosophical extensions
- subjective interpretation layers

---

Summary

CSDF provides a minimal, structured way to answer one question:

«Is this system structurally stable, degrading, or approaching collapse?»

Nothing more. Nothing less.
