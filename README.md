# Prisma
### Uma linha de pesquisa exploratória em arquiteturas cognitivas independentes de LLMs

**Estado atual: pesquisa arquitetural e exploração contínua. Não se afirma que exista uma implementação integrada do Prisma nem validação experimental da arquitetura.**

Prisma investiga uma arquitetura cognitiva modular, projetada para operar sem depender de grandes modelos de linguagem (LLMs). A direção pretendida é um sistema com processamento próprio, memória persistente, inferência, representações causais, regulação de estado interno, tomada de decisão e execução.

Um requisito central de projeto é a **independência de LLMs**: o funcionamento cognitivo do Prisma não deve exigir a execução local ou remota de um modelo de linguagem. Essa escolha também considera a possibilidade de operação em dispositivos móveis, nos quais latência, consumo de energia, memória disponível e aquecimento são restrições concretas. A viabilidade dessa meta ainda precisa ser demonstrada por implementação e medições.

A pergunta prática por trás do projeto é:

> É possível construir um sistema cognitivo modular, inspecionável e útil, capaz de operar localmente sem depender de um LLM como núcleo ou serviço externo de inferência?

Essa é uma questão de pesquisa em aberto — não um resultado estabelecido.

## Por que explorar essa direção?

Arquiteturas contemporâneas de agentes frequentemente concentram interpretação, planejamento e seleção de ações em modelos de linguagem de grande porte. Embora essa abordagem seja útil em muitos contextos, ela pode impor custos de execução, latência, consumo energético e dependência de infraestrutura incompatíveis com determinados cenários locais e móveis.

O Prisma explora outra direção: distribuir responsabilidades entre componentes explícitos, com representações e contratos de dados próprios. Memória, inferência, causalidade, regulação interna, decisão e execução devem ser distinguíveis, testáveis e capazes de operar sem um LLM.

A independência não é tratada como vantagem presumida. Ela é um requisito arquitetural cuja viabilidade, limitações e custos precisam ser medidos.

## Direção arquitetural proposta

A exploração atual separa as seguintes responsabilidades funcionais:

- **Kernel cognitivo:** interpretação de representações, inferência, abstração, avaliação de hipóteses, revisão epistêmica e decisão.
- **Memória persistente:** conhecimento, experiências, trajetórias temporais e proveniência.
- **Representações causais:** causas e efeitos candidatos, mecanismos, condições e pressupostos contrafactuais.
- **Regulação de estado interno:** variáveis operacionais que influenciam o comportamento e a alocação de recursos, sem implicar experiência subjetiva.
- **Execução:** ações, observações, validações e registros de resultados.
- **Entrada e saída:** mecanismos próprios para receber informações e apresentar resultados em formatos adequados às tarefas e aos dispositivos.

Essas são fronteiras funcionais propostas. Sua melhor implementação e suas formas de interação continuam sendo questões em aberto.

## Diagrama conceitual

O diagrama apresenta a separação funcional pretendida. Ele não representa módulos já implementados nem comprova que o fluxo completo funcione.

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
```

Consulte [o diagrama e sua descrição](docs/DIAGRAMA_ARQUITETURAL.md).

## Questões de pesquisa

O projeto investiga questões como:

- Qual é a representação mínima útil para uma memória persistente com proveniência?
- Como distinguir informação ausente, contradição, incerteza e erro de predição?
- Como revisar hipóteses sem apagar as evidências e o histórico de conclusões anteriores?
- O que é necessário para realizar raciocínio causal além de sequência temporal ou correlação?
- Como a memória pode influenciar uma decisão sem determiná-la automaticamente?
- Quais mecanismos permitem realizar essas funções dentro de limites rigorosos de memória, processamento, energia e latência?

Consulte [Questões de pesquisa](docs/RESEARCH_QUESTIONS.md).

## Relação com o Kairós e o artigo sobre HDE

Prisma é uma linha de pesquisa separada do [Kairós](https://github.com/kairos01-lab/kairos). O Kairós possui uma base experimental de código voltada ao controle auditável de estados internos em agentes. Seu estágio de implementação e suas limitações devem ser avaliados com base em suas próprias evidências; ele não comprova que a arquitetura proposta pelo Prisma funcione.

O artigo sobre HDE discute a possibilidade de que pressões por eficiência estimulem a diversificação entre arquiteturas de sistemas de IA. O Prisma é mencionado como uma possível direção futura de pesquisa relacionada a essa questão mais ampla. **O Prisma não é evidência da HDE, e a HDE não valida o Prisma.**

## Estado atual: o que existe e o que ainda não existe

**Disponível atualmente:** uma proposta arquitetural pública, fronteiras funcionais, questões de pesquisa, uma direção preliminar de desenvolvimento e limitações explicitadas.

**Ainda não disponível:** uma implementação completa do Prisma, um kernel cognitivo validado, um sistema integrado ou evidências experimentais de que a arquitetura proposta seja mais capaz ou eficiente que as alternativas.

O documento [PoC-R](docs/POC_R.md) descreve um possível primeiro protótipo restrito. É um documento de planejamento, não uma afirmação de que o protótipo exista nem um pré-requisito para apresentar esta linha de pesquisa. A arquitetura poderá mudar conforme a investigação avance.

## Como o progresso deve ser avaliado

O progresso deve vir de testes específicos e reproduzíveis — não de afirmações amplas sobre inteligência ou consciência. Investigações possíveis incluem ingestão tipada de informações, memória com proveniência, tratamento explícito de evidências contraditórias, representação causal sob pressupostos declarados, revisão de hipóteses e decisões sob restrições reais de recursos.

A avaliação deverá incluir medições em hardware-alvo, especialmente dispositivos móveis: tempo de resposta, uso de memória, consumo energético, temperatura e comportamento sob operação prolongada. Não se deve presumir eficiência apenas por evitar LLMs; a arquitetura completa também tem custos que precisam ser medidos.

Implementações e resultados futuros devem ser documentados separadamente da proposta conceitual. Resultados negativos e inconclusivos também fazem parte do registro de pesquisa.

## Convite

Pesquisadores e desenvolvedores interessados em arquiteturas cognitivas, sistemas de memória, inferência causal, sistemas locais e computação eficiente são convidados a examinar a proposta, questionar seus pressupostos, indicar trabalhos anteriores relevantes e sugerir testes falseáveis.

Críticas são bem-vindas. O objetivo é descobrir se essa direção é útil e tecnicamente viável — não defendê-la independentemente das evidências.

---

*Prisma é um projeto de pesquisa exploratória. As capacidades propostas são objetivos de pesquisa, não funcionalidades demonstradas.*

## Documentação

- [Arquitetura](docs/ARCHITECTURE.md)
- [Diagrama conceitual](docs/DIAGRAMA_ARQUITETURAL.md)
- [Questões de pesquisa](docs/RESEARCH_QUESTIONS.md)
- [Trabalhos relacionados e contexto de pesquisa](docs/RELATED_WORK.md)
- [PoC-R: possível escopo inicial](docs/POC_R.md)
- [Limites de pesquisa e terminologia](docs/RESEARCH_BOUNDARIES.md)
- [Roteiro](docs/ROADMAP.md)

## Licença

Ainda não foi escolhida uma licença para o Prisma. Até que uma licença seja adicionada, o repositório deve ser considerado protegido por todos os direitos autorais, por padrão. Não presuma que a licença do Kairós se aplica automaticamente a este projeto.
