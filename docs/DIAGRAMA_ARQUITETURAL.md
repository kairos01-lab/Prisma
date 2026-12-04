# Diagrama conceitual da arquitetura Prisma

**Estado:** representação conceitual da direção de pesquisa. Não representa módulos implementados, conexões validadas ou um sistema integrado.

```mermaid
flowchart TB
    ENV["Ambiente e fontes de informação"] --> IO["Entrada e saída<br/>normalização e representação"]
    IO --> K["KERNEL COGNITIVO<br/>interpretação · inferência · abstração<br/>avaliação · revisão · decisão"]

    K <--> M["MEMÓRIA PERSISTENTE<br/>episódios · conhecimento<br/>trajetórias · proveniência"]
    K <--> C["REPRESENTAÇÕES CAUSAIS<br/>mecanismos · condições<br/>efeitos candidatos · contrafactuais"]
    K <--> R["REGULAÇÃO INTERNA<br/>estado operacional<br/>recursos · estabilidade"]
    K --> X["EXECUÇÃO<br/>planejamento de ação<br/>autorização · validação"]
    X --> ENV
    ENV --> OBS["Observações de resultado"]
    OBS --> M
    OBS --> K
    R -. "restrições de recursos" .-> X
    M -. "contexto recuperado" .-> K
```

## Como interpretar

- O **kernel cognitivo** é o centro de processamento e decisão da arquitetura proposta.
- A **memória persistente** fornece contexto e preserva a proveniência e o histórico; recuperar uma informação não significa obedecê-la.
- As **representações causais** organizam hipóteses sobre mecanismos e efeitos, com pressupostos explícitos.
- A **regulação interna** representa condições operacionais e disponibilidade de recursos; não implica sentimento ou experiência subjetiva.
- A **execução** transforma decisões autorizadas em ações e devolve observações ao sistema.
- A **entrada e saída** adapta informações ao sistema e apresenta resultados, sem substituir o processamento do kernel.

## Princípio arquitetural

O Prisma é concebido para operar sem depender de grandes modelos de linguagem (LLMs). O processamento cognitivo essencial deve pertencer aos próprios mecanismos da arquitetura, com prioridade para execução local e avaliação em dispositivos com recursos limitados, incluindo celulares.

Essa independência é uma meta de projeto. Desempenho, consumo energético, latência, memória e comportamento em operação prolongada ainda precisam ser medidos.

**Importante:** o diagrama expressa fronteiras funcionais pretendidas. Não deve ser interpretado como prova de implementação, autonomia, eficiência ou capacidade cognitiva já alcançada.
