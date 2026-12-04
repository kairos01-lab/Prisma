# PoC-R — Possível escopo inicial de prova de conceito

**Estado:** experimento futuro proposto. Este documento não indica que uma PoC tenha sido implementada, iniciada ou validada.

## Propósito

Se e quando a pesquisa chegar à etapa de implementação, um pequeno protótipo local poderá testar mecanismos selecionados da proposta do Prisma: memória com proveniência, representações causais simples, revisão de hipóteses e decisões informadas pela memória.

O protótipo deverá operar sem depender de um LLM. O escopo deverá considerar desde o início execução local, previsibilidade, memória disponível e custo computacional. A viabilidade em celular precisará ser testada em hardware real, não presumida a partir de protótipos de desktop.

O protótipo não é um pré-requisito para apresentar esta linha de pesquisa no artigo sobre HDE. Seu escopo deverá ser revisto à luz dos estudos em andamento e dos requisitos que forem esclarecidos.

## Restrições

- Prioridade para execução local.
- Nenhuma dependência obrigatória de LLM ou serviço externo de inferência.
- Módulos pequenos e inspecionáveis.
- Comportamento determinístico sempre que for viável.
- Registros explícitos e transformações rastreáveis.
- Testes reproduzíveis que exponham casos de falha.
- Medição de latência, memória e consumo de recursos.

## Capacidades mínimas

1. **Ingestão tipada:** aceitar registros tipados, validar campos obrigatórios, atribuir identificadores estáveis e preservar a proveniência das fontes.
2. **Memória persistente:** armazenar e recuperar entidades, observações, eventos, hipóteses, decisões e resultados. A recuperação deve retornar evidências e metadados, sem converter silenciosamente um registro em instrução.
3. **Representação de relações:** representar relações semânticas, temporais, causais e de execução com tipos distintos. Rejeitar ou sinalizar tipos de relação inválidos e referências ausentes.
4. **Estado epistêmico:** representar desconhecido/não estabelecido, sustentado por evidências, contradito, erro de predição observado e substituído ou não resolvido. Um estado não deve ser usado como substituto de todos os outros.
5. **Avaliação causal:** oferecer suporte a um modelo causal deliberadamente pequeno, com pressupostos explícitos. Os testes devem demonstrar que a ordem temporal, por si só, não é suficiente para afirmar causalidade. Operações contrafactuais devem declarar o modelo e os pressupostos de intervenção utilizados.
6. **Revisão de hipóteses:** aceitar novas evidências, atualizar o estado de uma hipótese e preservar a versão anterior e seu histórico de evidências.
7. **Decisão informada pela memória:** comparar pelo menos duas ações candidatas usando restrições atuais e contexto recuperado. Uma preferência lembrada pode influenciar a avaliação, mas não deve forçar automaticamente a ação selecionada.
8. **Rastro de execução:** registrar ações propostas separadamente de ações concluídas e resultados observados. O retorno bem-sucedido de uma função não comprova um resultado no mundo real, a menos que esse resultado seja observado de forma independente.

## Limites de módulos sugeridos

Estes são pontos de partida, não nomes finais obrigatórios:

- schemas — registros tipados e validação;
- memory — persistência e recuperação;
- graphs — relações de conhecimento, causais, temporais e de execução;
- inference — regras e avaliação de alternativas;
- epistemics — incerteza, contradição e revisão de hipóteses;
- decision — comparação de ações sob restrições;
- execution — adaptadores de ações e registros de resultados;
- tests — testes funcionais, de regressão e adversariais.

## Testes de aceitação

O primeiro protótipo deverá passar por testes que demonstrem que:

1. um valor desconhecido permanece desconhecido, em vez de ser inventado;
2. afirmações conflitantes permanecem visíveis junto de suas fontes;
3. precedência temporal não cria automaticamente uma relação causal;
4. um contraexemplo altera o estado de uma hipótese sem apagar evidências anteriores;
5. uma memória recuperada pode influenciar uma decisão sem determiná-la automaticamente;
6. ações propostas, executadas e validadas podem ser distinguidas;
7. as mesmas entradas e configurações produzem resultados reproduzíveis nos casos em que se pretende determinismo;
8. o sistema permanece dentro de limites de memória e latência previamente definidos no hardware-alvo.

## Exclusões explícitas

A primeira PoC não pretende implementar consciência subjetiva ou vida biológica, um mecanismo causal universal, aprendizagem autônoma irrestrita, um modelo completo de personalidade, conversação irrestrita em linguagem natural, integração completa com todos os subsistemas do Maktub ou uma alegação de superioridade em benchmarks frente a outras arquiteturas.

## Avaliação

Relate falhas tanto quanto sucessos. Separe correção funcional, medições de execução e consumo de recursos, e qualidade comportamental. Meça o comportamento em hardware-alvo, incluindo dispositivos móveis quando fizerem parte do escopo. Não generalize uma pequena demonstração para afirmações amplas sobre cognição ou eficiência.
