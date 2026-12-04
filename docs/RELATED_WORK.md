# Trabalhos relacionados e contexto de pesquisa

Esta página identifica áreas de pesquisa consolidadas que ajudam a contextualizar as questões investigadas pelo Prisma. Trata-se de uma bibliografia inicial e seletiva, não de uma revisão sistemática da literatura nem de uma afirmação de que o Prisma seja inédito em relação a todos os sistemas citados.

O objetivo é tornar explícito o contexto intelectual do projeto: arquiteturas cognitivas, deliberação de agentes, sistemas de memória, inferência causal e raciocínio neuro-simbólico possuem histórias de pesquisa substanciais. O Prisma deve ser avaliado em relação a esses trabalhos, e não apresentado como se essas áreas tivessem começado com este repositório.

## 1. Arquiteturas cognitivas

### ACT-R

Ritter, F. E., Tehranchi, F., & Oury, J. D. (2019). *ACT-R: A cognitive architecture for modeling cognition*. WIREs Cognitive Science, 10(3), e1488. https://doi.org/10.1002/wcs.1488

ACT-R é uma arquitetura cognitiva híbrida, desenvolvida ao longo de muitos anos, com mecanismos especializados de processamento de informações e componentes de memória. É relevante para o interesse do Prisma em decomposição funcional explícita e interação entre subsistemas especializados. O Prisma não é uma reimplementação do ACT-R, e não se faz aqui nenhuma afirmação de desempenho comparativo.

### Soar

Laird, J. E. (2012). *The Soar Cognitive Architecture*. MIT Press. https://doi.org/10.7551/mitpress/7688.001.0001

Soar integra raciocínio intensivo em conhecimento, execução reativa, raciocínio hierárquico, planejamento e aprendizagem a partir da experiência. É um precedente importante para tratar um agente como uma arquitetura cognitiva integrada, em vez de um único modelo específico para uma tarefa.

### LIDA e abordagens de Espaço Global de Trabalho

Baars, B. J., & Franklin, S. (2007). *An architectural model of conscious and unconscious brain functions: Global Workspace Theory and IDA*. Neural Networks, 20(9), 955–961. https://doi.org/10.1016/j.neunet.2007.09.013

Este trabalho descreve uma arquitetura híbrida integrativa associada à Teoria do Espaço Global de Trabalho e ao modelo LIDA. É relevante como exemplo de pesquisa arquitetural que conecta múltiplas funções de processamento. Suas afirmações e compromissos teóricos não devem ser atribuídos ao Prisma.

## 2. Arquiteturas de agentes e deliberação

Rao, A. S., & Georgeff, M. P. (1995). *BDI Agents: From Theory to Practice*. Proceedings of the First International Conference on Multi-Agent Systems, 312–319. https://cdn.aaai.org/ICMAS/1995/ICMAS95-042.pdf

Arquiteturas Crença–Desejo–Intenção (BDI, do inglês *Belief–Desire–Intention*) distinguem estados informacionais, motivacionais e deliberativos. Isso oferece um precedente útil para separar crenças armazenadas, objetivos e intenções assumidas. A separação proposta pelo Prisma entre memória, avaliação, decisão e execução não é idêntica à BDI e deve ser comparada com cuidado, em vez de tratada como uma descoberta inédita.

## 3. Inferência causal e raciocínio contrafactual

Pearl, J. (2010). *An Introduction to Causal Inference*. The International Journal of Biostatistics, 6(2), Article 7. https://doi.org/10.2202/1557-4679.1203

Pearl apresenta modelos causais estruturais e enfatiza os pressupostos necessários para afirmações causais e contrafactuais. Isso é diretamente relevante para a restrição de projeto do Prisma: ordem temporal e correlação não devem ser tratadas silenciosamente como causalidade. Qualquer componente causal futuro precisará de modelos explícitos, pressupostos declarados e procedimentos de avaliação.

## 4. Raciocínio neuro-simbólico e grafos de conhecimento

DeLong, L. N., Fernández Mir, R., & Fleuriot, J. D. (2025). *Neurosymbolic AI for Reasoning Over Knowledge Graphs: A Survey*. IEEE Transactions on Neural Networks and Learning Systems, 36(5), 7822–7842. https://doi.org/10.1109/TNNLS.2024.3420218

Esta revisão apresenta abordagens que combinam raciocínio simbólico e representações aprendidas sobre grafos de conhecimento. Ela contextualiza o interesse do Prisma em representações estruturadas e inferência explícita, ao mesmo tempo que evidencia que o campo neuro-simbólico já é ativo e diversificado.

Marra, G., Dumančić, S., Manhaeve, R., & De Raedt, L. (2024). *From statistical relational to neurosymbolic artificial intelligence: A survey*. Artificial Intelligence, 328, 104062. https://doi.org/10.1016/j.artint.2023.104062

Esta revisão aborda a relação entre IA relacional estatística e IA neuro-simbólica, outro conjunto relevante de pesquisas para sistemas que combinam conhecimento estruturado, lógica e métodos probabilísticos.

## 5. Mecanismos de memória em agentes baseados em LLMs

Zhang, Z., Bo, X., Ma, C., Li, R., Chen, X., Dai, Q., Zhu, J., Dong, Z., & Wen, J.-R. (2025). *A Survey on the Memory Mechanism of Large Language Model-based Agents*. ACM Transactions on Information Systems, 43(6), Article 155. https://doi.org/10.1145/3748302

Esta revisão organiza mecanismos de memória e abordagens de avaliação para agentes baseados em LLMs. É um contexto útil para as questões do Prisma sobre memória persistente, recuperação, manutenção e avaliação. A direção de pesquisa do Prisma difere ao perguntar quais funções poderiam ser separadas de um ciclo de raciocínio centralizado em um LLM; essa distinção é uma questão a investigar, não uma vantagem demonstrada.

## 6. O que essa literatura significa para o Prisma

Os trabalhos citados estabelecem que arquiteturas cognitivas modulares, raciocínio simbólico e híbrido, estados explícitos de agentes, modelos causais e memória persistente não são temas novos. O Prisma não reivindica ter originado esses campos nem seus mecanismos fundamentais.

A atual direção de pesquisa é uma questão de síntese prática motivada pelas necessidades do Maktub:

- Quais responsabilidades funcionais devem ser separadas e quais devem permanecer acopladas?
- Memória persistente, representações causais, revisão de hipóteses e processos decisórios podem operar por meio de interfaces explícitas?
- Quais dessas operações podem ser realizadas sem um LLM como mecanismo cognitivo central?
- Quais capacidades, custos e modos de falha surgem quando essas escolhas são testadas em tarefas específicas e reproduzíveis?

A combinação proposta e sua utilidade ainda não foram validadas. Qualquer contribuição relevante que venha a surgir precisará ser estabelecida por meio de especificações precisas, implementação, comparação com linhas de base pertinentes e resultados reproduzíveis.

## Nota sobre o escopo

Esta bibliografia é seletiva e precisará ser ampliada antes de qualquer afirmação formal de cobertura abrangente da literatura. As referências devem ser verificadas quanto à sua pertinência para cada afirmação específica sempre que forem utilizadas em artigos ou documentos técnicos futuros.
