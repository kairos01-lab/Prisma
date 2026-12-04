# Prisma

**Prisma** is an exploratory cognitive architecture project focused on building systems that can interpret information, maintain persistent memory, reason about relationships and causes, revise hypotheses, make context-sensitive decisions, and evaluate the consequences of actions.

The project is being developed in parallel with **Kairós**, but it has a distinct purpose and repository. Prisma is intended to investigate a path toward greater cognitive and operational independence from externally hosted large language models (LLMs). This is a research direction, not an established result.

## Current status

**Status: architectural design and scope definition.**

This repository currently contains the initial architecture and proof-of-concept plan. It does not yet contain a working cognitive kernel. Proposed capabilities, performance, efficiency, and feasibility have not been experimentally established.

The first implementation target is a small, locally executable proof of concept (PoC-R), designed to test a limited set of functional requirements before expanding the system.

## Design objective

Prisma is intended to support a system that can:

1. Interpret typed information without making an LLM its central reasoning engine.
2. Store and retrieve experiences, knowledge, and operational history.
3. Represent semantic, temporal, and causal relationships.
4. Identify missing information, conflicting evidence, and failed predictions as distinct conditions.
5. Revise hypotheses while preserving the evidence and history that led to earlier conclusions.
6. Compare possible actions using context, memory, constraints, and internal state.
7. Execute actions through external tools and evaluate their outcomes.
8. Maintain operational continuity across interactions.

These are research objectives, not claims that the current repository already implements them.

## Proposed functional architecture

The initial design separates responsibilities into interacting subsystems:

- **Cognitive kernel:** active inference, interpretation, abstraction, causal reasoning, decision-making, and epistemic revision.
- **Memory:** persistent storage and retrieval of knowledge, experiences, and trajectories.
- **Internal-state regulation:** state variables and homeostatic mechanisms. The Kairós project provides relevant prior research, but Prisma does not assume that its implementation must be copied unchanged.
- **Execution:** tool invocation, action tracking, outcome observation, and validation.
- **Language interface:** input/output translation and communication. Language generation is treated as an interface capability, not necessarily as the central cognitive process.

These boundaries are conceptual and may evolve as implementation exposes better abstractions.

## Initial proof of concept

The first PoC is intentionally constrained:

- Python-first and locally executable.
- No required external LLM API.
- Typed information ingestion with provenance.
- Persistent identifiers and traceable records.
- Separate representations for knowledge, causal relations, temporal events, and execution history.
- Explicit handling of unknown information, contradictory evidence, and prediction errors.
- Hypothesis revision that preserves prior evidence and decisions.
- Small, reproducible tests for memory-informed decisions and causal claims.

The goal is to test useful mechanisms, not to build a universal reasoning engine.

## Research principles

- **Evidence before claims:** distinguish implemented behavior, measured results, hypotheses, and future plans.
- **Provenance:** retain where information came from and how conclusions were derived.
- **Reversibility of belief, not history:** hypotheses may change status; original observations should remain traceable.
- **Causal discipline:** temporal order or correlation alone does not establish causation.
- **Modularity:** subsystems should have explicit contracts and be independently testable.
- **Functional scope:** architecture choices should serve the system's actual requirements, not be selected to confirm an external theory.

## Relationship to Kairós

[Kairós](https://github.com/kairos01-lab/kairos) is a related research project concerned with auditable internal-state regulation and agent-control mechanisms. Prisma explores a broader cognitive architecture. The projects may exchange interfaces or research insights, but they are not the same system, and results from one should not be presented as validation of the other.

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [PoC-R scope](docs/POC_R.md)
- [Research boundaries and terminology](docs/RESEARCH_BOUNDARIES.md)
- [Roadmap](docs/ROADMAP.md)

## Contributions and research

Critical review, alternative designs, reproducible experiments, and falsifiable proposals are welcome. Please distinguish conceptual suggestions from demonstrated implementation results.

## License

No license has been selected for Prisma yet. Until a license is added, the repository should be treated as **all rights reserved** by default. Do not assume that Kairós's license automatically applies to this project.
