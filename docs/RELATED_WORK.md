# Related Work and Research Context

This page identifies established research areas that inform the questions being explored in Prisma. It is a selective starting bibliography, not a systematic literature review and not a claim that Prisma is novel relative to every cited system.

The purpose is to make the project's intellectual context legible: cognitive architectures, agent deliberation, memory systems, causal inference, and neuro-symbolic reasoning all have substantial prior histories. Prisma should be evaluated against that work rather than presented as if these fields began with this repository.

## 1. Cognitive architectures

### ACT-R

Ritter, F. E., Tehranchi, F., & Oury, J. D. (2019). *ACT-R: A cognitive architecture for modeling cognition*. WIREs Cognitive Science, 10(3), e1488. https://doi.org/10.1002/wcs.1488

ACT-R is a long-running hybrid cognitive architecture with specialized information-processing mechanisms and memory components. It is relevant to Prisma's interest in explicit functional decomposition and interaction among specialized subsystems. Prisma is not a reimplementation of ACT-R, and no comparative performance claim is made.

### Soar

Laird, J. E. (2012). *The Soar Cognitive Architecture*. MIT Press. https://doi.org/10.7551/mitpress/7688.001.0001

Soar integrates knowledge-intensive reasoning, reactive execution, hierarchical reasoning, planning, and learning from experience. It is an important precedent for treating an agent as an integrated cognitive architecture rather than a single task-specific model.

### LIDA and Global Workspace approaches

Baars, B. J., & Franklin, S. (2007). *An architectural model of conscious and unconscious brain functions: Global Workspace Theory and IDA*. Neural Networks, 20(9), 955–961. https://doi.org/10.1016/j.neunet.2007.09.013

This work describes an integrative hybrid architecture associated with Global Workspace Theory and the LIDA model. It is relevant as an example of architecture-level research connecting multiple processing functions. Its claims and theoretical commitments should not be attributed to Prisma.

## 2. Agent architectures and deliberation

Rao, A. S., & Georgeff, M. P. (1995). *BDI Agents: From Theory to Practice*. Proceedings of the First International Conference on Multi-Agent Systems, 312–319. https://cdn.aaai.org/ICMAS/1995/ICMAS95-042.pdf

Belief–Desire–Intention (BDI) architectures distinguish informational, motivational, and deliberative states. This provides a useful precedent for separating stored beliefs from goals and committed intentions. Prisma's proposed separation of memory, evaluation, decision, and execution is not identical to BDI and should be compared carefully rather than treated as a new discovery.

## 3. Causal inference and counterfactual reasoning

Pearl, J. (2010). *An Introduction to Causal Inference*. The International Journal of Biostatistics, 6(2), Article 7. https://doi.org/10.2202/1557-4679.1203

Pearl presents structural causal models and emphasizes the assumptions required for causal and counterfactual claims. This is directly relevant to Prisma's design constraint that temporal order and correlation must not be silently treated as causation. Any future causal component will need explicit models, assumptions, and evaluation procedures.

## 4. Neuro-symbolic reasoning and knowledge graphs

DeLong, L. N., Fernández Mir, R., & Fleuriot, J. D. (2025). *Neurosymbolic AI for Reasoning Over Knowledge Graphs: A Survey*. IEEE Transactions on Neural Networks and Learning Systems, 36(5), 7822–7842. https://doi.org/10.1109/TNNLS.2024.3420218

This survey reviews approaches combining symbolic reasoning and learned representations over knowledge graphs. It provides context for Prisma's interest in structured representations and explicit inference, while making clear that the broader neuro-symbolic field is already active and diverse.

Marra, G., Dumančić, S., Manhaeve, R., & De Raedt, L. (2024). *From statistical relational to neurosymbolic artificial intelligence: A survey*. Artificial Intelligence, 328, 104062. https://doi.org/10.1016/j.artint.2023.104062

This survey reviews the relationship between statistical relational AI and neuro-symbolic AI, another relevant body of work for systems that combine structured knowledge, logic, and probabilistic methods.

## 5. Memory mechanisms in LLM-based agents

Zhang, Z., Bo, X., Ma, C., Li, R., Chen, X., Dai, Q., Zhu, J., Dong, Z., & Wen, J.-R. (2025). *A Survey on the Memory Mechanism of Large Language Model-based Agents*. ACM Transactions on Information Systems, 43(6), Article 155. https://doi.org/10.1145/3748302

This survey organizes memory mechanisms and evaluation approaches for LLM-based agents. It is useful context for Prisma's question about persistent memory, retrieval, maintenance, and evaluation. Prisma's research direction differs in asking which functions might be separated from an LLM-centered reasoning loop; this distinction is a question to investigate, not a demonstrated advantage.

## 6. What this literature means for Prisma

The cited work establishes that modular cognitive architectures, symbolic and hybrid reasoning, explicit agent state, causal models, and persistent memory are not new topics. Prisma does not claim to originate those fields or their foundational mechanisms.

The current research direction is a practical synthesis question motivated by the needs of Maktub:

- Which functional responsibilities should be separated, and which should remain coupled?
- Can persistent memory, causal representations, hypothesis revision, and decision processes operate through explicit interfaces?
- Which of these operations can be performed without an LLM as the central cognitive engine?
- What capabilities, costs, and failure modes emerge when these choices are tested on narrow, reproducible tasks?

The proposed combination and its usefulness remain unvalidated. A meaningful contribution, if one emerges, will need to be established through precise specifications, implementation, comparison with relevant baselines, and reproducible results.

## Scope note

This bibliography is selective and will need expansion before any formal claim of comprehensive coverage. References should be checked for relevance to each specific claim whenever they are used in future papers or technical documents.
