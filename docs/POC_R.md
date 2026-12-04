# PoC-R — Possible Initial Proof-of-Concept Scope

**Status:** proposed future experiment. This document does not indicate that a PoC has been implemented, started, or validated.

## Purpose

If and when the research reaches an implementation stage, a small local prototype could test selected mechanisms from the Prisma proposal: provenance-aware memory, simple causal representations, hypothesis revision, and memory-informed decisions without requiring an external LLM as the central reasoning engine.

The prototype is not a prerequisite for describing the research direction in the HDE paper. Its scope should be revised in light of ongoing study and clarified requirements.

## Constraints

- Python-first and locally executable.
- No required external LLM API.
- Small, inspectable modules.
- Deterministic behavior wherever practical.
- Explicit records and traceable transformations.
- Reproducible tests that expose failure cases.

## Minimum capabilities

1. **Typed ingestion:** accept typed records, validate required fields, assign stable identifiers, and preserve source provenance.
2. **Persistent memory:** store and retrieve entities, observations, events, hypotheses, decisions, and outcomes. Retrieval returns evidence and metadata rather than silently converting a record into an instruction.
3. **Relationship representation:** represent semantic, temporal, causal, and execution relations with distinct relation types. Reject or flag invalid relation types and missing references.
4. **Epistemic status:** represent unknown/not established, supported, contradicted, prediction error observed, and superseded or unresolved. Do not use one status as a substitute for all the others.
5. **Causal evaluation:** support a deliberately small causal model with explicit assumptions. Tests should demonstrate that temporal order alone is insufficient to assert causation. Counterfactual operations must state the model and intervention assumptions they use.
6. **Hypothesis revision:** accept new evidence, update a hypothesis status, and preserve the previous hypothesis version and evidence trail.
7. **Memory-informed decision:** compare at least two candidate actions using current constraints and retrieved context. A remembered preference may influence evaluation but must not automatically force the selected action.
8. **Execution trace:** record proposed actions separately from completed actions and observed outcomes. A successful function return is not proof of a real-world outcome unless that outcome is independently observed.

## Suggested module boundaries

These are starting points, not mandatory final names:

- schemas — typed records and validation;
- memory — persistence and retrieval;
- graphs — knowledge, causal, temporal, and execution relations;
- inference — rules and candidate evaluation;
- epistemics — uncertainty, contradiction, and hypothesis revision;
- decision — constrained action comparison;
- execution — tool adapters and outcome records;
- tests — functional, regression, and adversarial tests.

## Acceptance tests

The first prototype should pass tests showing that:

1. an unknown value remains unknown rather than being fabricated;
2. conflicting claims remain visible with their sources;
3. temporal precedence does not automatically create a causal edge;
4. a counterexample changes a hypothesis status without deleting prior evidence;
5. retrieved memory can influence a decision without determining it automatically;
6. proposed, executed, and validated actions are distinguishable;
7. the same inputs and configuration produce reproducible outputs where determinism is intended.

## Explicit exclusions

The first PoC does not attempt to implement subjective consciousness or biological life, a universal causal engine, unrestricted autonomous learning, a complete personality model, autonomous natural-language conversation, full integration with every Maktub subsystem, or a benchmark claim of superiority over LLMs.

## Evaluation

Report failures as well as successes. Separate functional correctness, runtime/resource measurements, and behavioral quality. Do not generalize from a small demonstration to broad claims about cognition or efficiency.
