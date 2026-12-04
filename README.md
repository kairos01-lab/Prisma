# Prisma
### Uma linha de pesquisa exploratória em arquiteturas cognitivas alternativas

**Estado atual: pesquisa arquitetural e exploração contínua do projeto. Não se afirma que exista uma implementação integrada do Prisma nem validação experimental.**

Prisma é uma linha de pesquisa que explora como um sistema artificial poderia organizar memória persistente, inferência, representações causais, regulação de estado interno, tomada de decisão e ação sem exigir que um grande modelo de linguagem (LLM) atue como seu mecanismo cognitivo central.

A pergunta prática por trás do projeto é:

> Funções cognitivas úteis podem ser organizadas em subsistemas explícitos e inspecionáveis, deixando os modelos de linguagem como interfaces opcionais ou ferramentas especializadas, em vez de fazer deles todo o núcleo de raciocínio do sistema?

Essa é uma questão de pesquisa em aberto — não um resultado estabelecido.

## Por que explorar essa direção?

Muitas arquiteturas de agentes dependem fortemente de modelos de linguagem para interpretar contexto, recuperar e resumir informações, planejar e selecionar ações. Isso é útil, mas levanta questões de engenharia sobre memória persistente, rastreabilidade do raciocínio, modelos causais, revisão de crenças, custo operacional e dependência de serviços externos de inferência.

O Prisma explora uma divisão diferente de responsabilidades. Memória, inferência, representação causal, regulação interna e execução devem ser distinguíveis e capazes de interagir por meio de interfaces explícitas.

O objetivo não é rejeitar os LLMs. É investigar quais funções se beneficiam deles, quais podem ser executadas por outros mecanismos e como esses componentes devem cooperar.

## Direção arquitetural proposta

A exploração atual separa as seguintes responsabilidades funcionais:

- **Kernel cognitivo:** inferência ativa, interpretação, abstração, avaliação de hipóteses e processos decisórios.
- **Memória persistente:** conhecimento, experiências, trajetórias temporais e proveniência.
- **Representações causais:** causas e efeitos candidatos, mecanismos e pressupostos contrafactuais.
- **Regulação de estado interno:** variáveis de estado operacional que podem influenciar o comportamento do sistema sem implicar experiência subjetiva.
- **Execução:** ferramentas, ações, observações e registros de resultados.
- **Interface linguística:** comunicação e transformação linguística, possivelmente apoiadas por LLMs, mas sem pressupor que eles sejam a base cognitiva central.

Essas são fronteiras funcionais propostas. Sua melhor implementação e suas formas de interação continuam sendo questões em aberto.

## Questões de pesquisa

O projeto investiga questões como:

- Qual é a representação mínima útil para uma memória persistente com proveniência?
- Como um sistema pode distinguir informação ausente, contradição, incerteza e erro de predição?
- Como hipóteses podem ser revisadas sem apagar as evidências e o histórico por trás de conclusões anteriores?
- O que é necessário para realizar raciocínio causal além de sequência temporal ou correlação?
- Como a memória pode influenciar uma decisão sem determiná-la automaticamente?
- Quais funções podem operar sem um LLM no centro, e quais são as consequências dessa escolha?

Consulte [Questões de pesquisa](docs/RESEARCH_QUESTIONS.md) para ver a lista atual.

## Relação com o Kairós e o artigo sobre HDE

Prisma é uma linha de pesquisa separada do [Kairós](https://github.com/kairos01-lab/kairos). O Kairós possui uma base experimental de código voltada ao controle auditável de estados internos em agentes. Seu estágio de implementação e suas limitações devem ser avaliados com base em suas próprias evidências; ele não comprova que a arquitetura proposta pelo Prisma funcione.

O artigo sobre HDE discute a possibilidade de que pressões por eficiência estimulem a diversificação entre arquiteturas de sistemas de IA. O Prisma é mencionado como uma possível direção futura de pesquisa relacionada a essa questão mais ampla. **O Prisma não é evidência da HDE, e a HDE não valida o Prisma.**

## Estado atual: o que existe e o que ainda não existe

**Disponível atualmente:** uma proposta arquitetural pública, fronteiras funcionais, questões de pesquisa, uma direção preliminar de desenvolvimento e limitações explicitadas.

**Ainda não disponível:** uma implementação completa do Prisma, um kernel cognitivo validado, um sistema integrado ou evidências experimentais de que a arquitetura proposta seja mais capaz ou eficiente que as alternativas.

O documento [PoC-R](docs/POC_R.md) descreve um possível primeiro protótipo restrito. É um documento de planejamento, não uma afirmação de que o protótipo exista nem um pré-requisito para apresentar esta linha de pesquisa. A arquitetura poderá mudar conforme a investigação avance.

## Como o progresso deve ser avaliado

O progresso deve vir de testes específicos e reproduzíveis — não de afirmações amplas sobre inteligência ou consciência. Investigações possíveis incluem ingestão tipada de informações, memória que preserve proveniência, tratamento explícito de evidências contraditórias, representação causal sob pressupostos declarados e revisão de hipóteses baseada em evidências.

Implementações e resultados futuros devem ser documentados separadamente da proposta conceitual. Resultados negativos e inconclusivos também fazem parte do registro de pesquisa.

## Convite

Pesquisadores e desenvolvedores interessados em arquiteturas cognitivas, sistemas de memória, inferência causal, projeto de agentes e sistemas de IA eficientes são convidados a examinar a proposta, questionar seus pressupostos, indicar trabalhos anteriores relevantes e sugerir testes falseáveis.

Críticas são bem-vindas. O objetivo é descobrir se essa direção é útil e tecnicamente viável — não defendê-la independentemente das evidências.

---

*Prisma é um projeto de pesquisa exploratória. As capacidades propostas são objetivos de pesquisa, não funcionalidades demonstradas.*

## Documentação

- [Arquitetura](docs/ARCHITECTURE.md)
- [Questões de pesquisa](docs/RESEARCH_QUESTIONS.md)
- [Trabalhos relacionados e contexto de pesquisa](docs/RELATED_WORK.md)
- [PoC-R: possível escopo inicial](docs/POC_R.md)
- [Limites de pesquisa e terminologia](docs/RESEARCH_BOUNDARIES.md)
- [Roteiro](docs/ROADMAP.md)

## Licença

Ainda não foi escolhida uma licença para o Prisma. Até que uma licença seja adicionada, o repositório deve ser considerado protegido por todos os direitos autorais, por padrão. Não presuma que a licença do Kairós se aplica automaticamente a este projeto.
