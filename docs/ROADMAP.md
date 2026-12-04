# Roteiro de desenvolvimento

Este roteiro é provisório e deve mudar em resposta às evidências obtidas durante a implementação.

## Etapa 0 — Base arquitetural

- [x] Criar um repositório público separado para o Prisma.
- [x] Definir o escopo e o estado atual do projeto.
- [x] Separar os objetivos do Prisma dos objetivos do Kairós e de validações teóricas externas.
- [ ] Revisar a arquitetura inicial e a terminologia.
- [ ] Decidir a licença antes de aceitar contribuições ou distribuir código.

## Etapa 1 — Fundamentos de dados

- [ ] Definir schemas tipados e identificadores estáveis.
- [ ] Definir convenções de proveniência e registro temporal.
- [ ] Implementar persistência local.
- [ ] Adicionar validação de schemas e estratégia de migração.
- [ ] Testar registros malformados, incompletos e conflitantes.

## Etapa 2 — Memória e visões de grafo

- [ ] Implementar recuperação básica.
- [ ] Adicionar relações de conhecimento e temporais.
- [ ] Adicionar uma representação causal restrita.
- [ ] Adicionar registros do histórico de execução.
- [ ] Testar se os tipos de relação permanecem distintos.

## Etapa 3 — Revisão epistêmica

- [ ] Representar separadamente desconhecimento, contradições, incertezas e erros de predição.
- [ ] Implementar hipóteses versionadas.
- [ ] Preservar evidências e histórico de revisões.
- [ ] Testar contraexemplos e reavaliações.

## Etapa 4 — Ciclo de decisão e ação

- [ ] Implementar comparação de alternativas sob restrições.
- [ ] Testar decisões influenciadas pela memória, mas não determinadas por ela.
- [ ] Separar ações propostas de ações executadas.
- [ ] Registrar e validar resultados observados.

## Etapa 5 — Operação local e integração com o Maktub

- [ ] Definir interfaces versionadas com o Maktub.
- [ ] Conectar apenas os subsistemas necessários a um caso de uso concreto.
- [ ] Implementar mecanismos próprios de entrada, saída e representação de informações.
- [ ] Avaliar funcionamento sem rede e sem serviços externos de inferência.
- [ ] Medir latência, memória, consumo energético e temperatura em hardware-alvo, incluindo celulares.

## Etapa 6 — Avaliação de pesquisa

- [ ] Publicar casos de teste reproduzíveis e limitações.
- [ ] Comparar com linhas de base simples.
- [ ] Medir tempo de execução e custos de recursos em condições controladas.
- [ ] Convidar avaliações independentes e testes adversariais.

Nenhuma etapa deve ser marcada como concluída apenas porque sua documentação existe. A conclusão exige implementação e evidências adequadas àquela etapa.
