# Prisma: Open Research Questions

**Status:** exploratory questions, not established answers.

Prisma is being developed as an open research direction. The questions below identify uncertainties that should guide investigation rather than assumptions that the architecture has already resolved.

## 1. Representation and memory

- What is the smallest useful typed representation for persistent knowledge and experience?
- How can records retain provenance, context, and temporal scope without making retrieval prohibitively expensive?
- How should the system represent uncertainty, ambiguity, and competing interpretations?
- How can retrieved memories inform decisions without becoming automatic instructions?

## 2. Causal reasoning

- What representation is sufficient for distinguishing causal claims from correlations and temporal sequences?
- How should necessary, sufficient, contributory, and probabilistic relations be represented?
- Under what assumptions can the system evaluate counterfactual questions?
- How can causal models be revised when observations conflict with their predictions?

## 3. Epistemic revision

- How can the system distinguish missing information, contradiction, uncertainty, and prediction error?
- How can hypotheses be revised while preserving the history of earlier evidence and conclusions?
- How should confidence and scope change when new evidence applies only under particular conditions?
- When should the system defer judgment rather than force a single answer?

## 4. Inference and decision

- Which useful inference operations can be performed by deterministic or symbolic mechanisms?
- Where are probabilistic methods necessary?
- How can the system compare actions using context, memory, constraints, and expected consequences?
- How can decision traces remain inspectable without becoming too costly or verbose?

## 5. Internal regulation and execution

- Which internal operational variables improve stability or resource allocation?
- How should regulation influence inference and action without hiding or distorting evidence?
- How can action outcomes be fed back into memory and models while preserving a reliable event history?

## 6. Efficiency and language-model dependence

- Which tasks genuinely require a large language model, and which can be handled by specialized components?
- What are the total operational costs of alternative designs, including memory, retrieval, orchestration, latency, and maintenance?
- Can modular designs reduce dependence on external inference services without sacrificing useful capability?
- Under what workloads would such a trade-off be worthwhile?

## 7. Falsifiability and evaluation

Future work should define narrow tasks, baselines, metrics, and failure conditions before interpreting results. Potential comparisons include:

- retrieval with and without provenance constraints;
- hypothesis revision with and without historical preservation;
- decisions with conflicting memories or changed constraints;
- causal prediction against non-causal baselines;
- cost and latency across equivalent workloads.

A result on one task should not be generalized to the entire architecture. Negative and inconclusive results are also relevant and should be reported.

## Invitation for feedback

We welcome pointers to prior work, critiques of the proposed distinctions, alternative representations, and suggestions for small tests that could falsify or improve the design.
