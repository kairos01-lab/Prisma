# Prisma — Proposed Architecture

## 1. Purpose

Prisma investigates a modular cognitive architecture for an autonomous information-processing system. Its immediate purpose is practical: support the development of Maktub through explicit mechanisms for interpretation, memory, causal reasoning, learning, decision-making, and action.

Prisma is not being designed to prove TCI, ABS, or any other theoretical framework. Those frameworks may inform questions or experiments when relevant, but functional requirements and reproducible evidence govern architecture decisions.

## 2. Functional subsystems

### Cognitive kernel
The kernel is the active inference and control component. Its responsibilities may include interpreting structured inputs, constructing and comparing candidate explanations, identifying relevant knowledge and causal relations, detecting uncertainty and contradictions, evaluating alternatives under explicit constraints, and revising hypotheses with traceable reasons.

The kernel should not assume that fluent language generation is equivalent to reasoning. An LLM may be an optional interface or bounded helper, but the architecture should not require one as its central reasoning engine.

### Memory
Memory persists information and makes it retrievable. It should preserve stable identifiers, source and provenance, observation and recording times where available, justified confidence or epistemic status, and links to related entities, events, hypotheses, decisions, and outcomes.

Retrieval is not obedience. A remembered preference or prior decision is evidence to consider, not an instruction that automatically determines the next action.

### Internal-state regulation
This subsystem represents operational variables relevant to regulation and resource management. Kairós contains prior work in this area. Prisma may connect to it through a documented interface, but must not silently conflate a simulated internal state with biological feeling or subjective consciousness.

### Execution
Execution handles tool calls and external actions. It records the proposed action, constraints, authorization, result, and validation status. The cognitive kernel should distinguish an intended action from an action actually completed.

### Language interface
The language interface translates between human-readable communication and internal representations. It is not assumed to be the source of identity, memory, or causal reasoning.

## 3. Shared identifiers, separate graph views

The initial design considers four logically distinct graph views: a knowledge graph (entities, concepts, properties, semantic relations); a causal graph (candidate causes, effects, mechanisms, conditions, counterfactual dependencies); a temporal graph (events, ordering, persistence, change); and an execution graph (decisions, actions, observations, outcomes, validations).

These views need not be separate databases. They should share identifiers and provenance conventions while preserving different relation semantics.

A temporal edge does not automatically imply a causal edge. A semantic relation does not automatically imply a mechanism. Execution records should not be mistaken for proof that an intended outcome was caused by an action.

## 4. Epistemic distinctions

The system should not collapse the following into one generic notion of error:

- **Unknown:** available evidence does not establish a value or relation.
- **Contradiction:** two or more records make incompatible claims under stated conditions.
- **Prediction error:** an observed result differs from a prior prediction.
- **Uncertainty:** evidence supports multiple possibilities or has limited reliability.

Each condition requires different handling. Unknown information may call for retrieval or a question; contradiction may call for source comparison; prediction error may call for model revision.

## 5. Causal reasoning discipline

Causal claims require more than temporal precedence or correlation. Representations should identify the type and conditions of a proposed relation where possible: necessary cause, sufficient cause, contributory cause, probabilistic causal influence, or correlation without established causal status.

Counterfactual evaluation requires an explicit causal model and stated assumptions. Removing a node from a graph is not, by itself, a valid counterfactual analysis.

## 6. Hypothesis revision

A hypothesis may be strengthened, weakened, qualified, superseded, or left unresolved. Revision must not erase the original evidence or rewrite the historical record.

A revision record should include the hypothesis identifier and prior status; new evidence or counterexample; the reasoning or rule that motivated revision; the new status and applicable conditions; and timestamp and provenance.

Historical conclusions remain inspectable even when no longer accepted.

## 7. Interfaces and modularity

Subsystems should communicate through explicit, versioned data contracts. Initial interfaces should favor typed records over unstructured prompt text. External services, including LLMs, should be optional dependencies unless a specific experiment demonstrates that a dependency is necessary.

The architecture is provisional. Interfaces should be revised when implementation and testing expose better boundaries.
