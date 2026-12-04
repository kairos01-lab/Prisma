# Roadmap

This roadmap is provisional and should change in response to implementation evidence.

## Stage 0 — Architecture baseline

- [x] Create a separate public repository for Prisma.
- [x] Define the project's scope and current status.
- [x] Separate Prisma's goals from Kairós and from external theoretical validation.
- [ ] Review the initial architecture and terminology.
- [ ] Decide licensing before accepting contributions or distributing code.

## Stage 1 — Data foundations

- [ ] Define typed schemas and stable identifiers.
- [ ] Define provenance and timestamp conventions.
- [ ] Implement local persistence.
- [ ] Add schema validation and migration strategy.
- [ ] Test malformed, incomplete, and conflicting records.

## Stage 2 — Memory and graph views

- [ ] Implement basic retrieval.
- [ ] Add knowledge and temporal relations.
- [ ] Add a restricted causal representation.
- [ ] Add execution history records.
- [ ] Test that relation types are not silently conflated.

## Stage 3 — Epistemic revision

- [ ] Represent unknowns, contradictions, uncertainty, and prediction errors separately.
- [ ] Implement versioned hypotheses.
- [ ] Preserve evidence and revision history.
- [ ] Test counterexamples and re-evaluation.

## Stage 4 — Decision and action loop

- [ ] Implement constrained candidate comparison.
- [ ] Test memory-informed but non-deterministic-by-memory decisions.
- [ ] Separate proposed actions from executed actions.
- [ ] Record and validate observed outcomes.

## Stage 5 — Maktub integration

- [ ] Define versioned interfaces with Maktub.
- [ ] Connect only the subsystems required by a concrete use case.
- [ ] Keep language generation replaceable and outside the central kernel.
- [ ] Evaluate operational reliability and resource use.

## Stage 6 — Research evaluation

- [ ] Publish reproducible test cases and limitations.
- [ ] Compare against simple baselines.
- [ ] Measure runtime and resource costs under controlled conditions.
- [ ] Invite independent review and adversarial testing.

No stage should be marked complete solely because its documentation exists. Completion requires implementation and evidence appropriate to that stage.
