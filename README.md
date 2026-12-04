# Prisma
### An exploratory research direction for alternative cognitive architectures

**Current status: architectural research and ongoing design exploration. No integrated Prisma implementation or experimental validation is claimed.**

Prisma is a research line exploring how an artificial system might organize persistent memory, inference, causal representations, internal-state regulation, decision-making, and action without requiring a large language model (LLM) to act as its central cognitive engine.

The practical question behind the project is:

> Can useful cognitive functions be organized into explicit, inspectable subsystems, with language models serving as optional interfaces or specialized tools rather than the system's entire reasoning core?

This is an open research question—not an established result.

## Why explore this direction?

Many agent architectures rely heavily on language models to interpret context, retrieve and summarize information, plan, and select actions. This is useful, but it raises engineering questions about persistent memory, traceable reasoning, causal models, revision of beliefs, operational cost, and dependence on external inference services.

Prisma explores a different division of responsibilities. Memory, inference, causal representation, internal regulation, and execution should be distinguishable and able to interact through explicit interfaces.

The aim is not to reject LLMs. It is to investigate which functions benefit from them, which may be handled by other mechanisms, and how the parts should cooperate.

## Proposed architectural direction

The current exploration separates these functional responsibilities:

- **Cognitive kernel:** active inference, interpretation, abstraction, hypothesis evaluation, and decision processes.
- **Persistent memory:** knowledge, experiences, temporal trajectories, and provenance.
- **Causal representations:** candidate causes, effects, mechanisms, and counterfactual assumptions.
- **Internal-state regulation:** operational state variables that may influence system behavior without implying subjective experience.
- **Execution:** tools, actions, observations, and outcome records.
- **Language interface:** communication and linguistic transformation, potentially supported by LLMs but not assumed to be the central cognitive substrate.

These are proposed functional boundaries. Their best implementation and interactions remain open questions.

## Research questions

The project is investigating questions such as:

- What is the minimum useful representation for persistent, provenance-aware memory?
- How can a system distinguish missing information, contradiction, uncertainty, and prediction error?
- How can hypotheses be revised without erasing the evidence and history behind earlier conclusions?
- What is required for causal reasoning beyond temporal sequence or correlation?
- How can memory influence a decision without automatically determining it?
- Which functions can operate without an LLM at the center, and what trade-offs follow?

See [Research Questions](docs/RESEARCH_QUESTIONS.md) for the current list.

## Relationship to Kairós and the HDE paper

Prisma is a separate research line from [Kairós](https://github.com/kairos01-lab/kairos). Kairós contains an existing experimental codebase focused on auditable internal-state control for agents. Its implementation status and limitations should be evaluated on its own evidence; it does not prove that Prisma's proposed architecture works.

The HDE paper discusses the possibility that efficiency pressures may encourage diversification among AI system architectures. Prisma is mentioned as a prospective research direction related to that broader question. **Prisma is not evidence for HDE, and HDE does not validate Prisma.**

## Current status: what exists and what does not

**Available now:** a public architectural proposal, functional boundaries, research questions, a provisional development direction, and explicit limitations.

**Not available yet:** a complete Prisma implementation, a validated cognitive kernel, an integrated system, or experimental evidence that the proposed architecture is more capable or efficient than alternatives.

The [PoC-R document](docs/POC_R.md) describes a possible restricted first prototype. It is a planning document, not a claim that the prototype exists or a prerequisite for publishing this research direction. The architecture may change as investigation continues.

## How progress should be evaluated

Progress should come from narrow, reproducible tests—not broad claims about intelligence or consciousness. Candidate investigations include typed information ingestion, provenance-preserving memory, explicit handling of contradictory evidence, causal representation under stated assumptions, and evidence-based hypothesis revision.

Future implementations and results should be documented separately from the conceptual proposal. Negative and inconclusive findings are part of the research record.

## Invitation

Researchers and developers interested in cognitive architectures, memory systems, causal inference, agent design, and efficient AI systems are invited to examine the proposal, challenge its assumptions, point to relevant prior work, and suggest falsifiable tests.

Critical feedback is welcome. The objective is to discover whether this direction is useful and technically viable—not to defend it regardless of evidence.

---

*Prisma is an exploratory research project. Proposed capabilities are research goals, not demonstrated functionality.*

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Research questions](docs/RESEARCH_QUESTIONS.md)
- [Related work and research context](docs/RELATED_WORK.md)
- [PoC-R: possible initial scope](docs/POC_R.md)
- [Research boundaries and terminology](docs/RESEARCH_BOUNDARIES.md)
- [Roadmap](docs/ROADMAP.md)

## License

No license has been selected for Prisma yet. Until a license is added, the repository should be treated as all rights reserved by default. Do not assume that Kairós's license automatically applies to this project.
