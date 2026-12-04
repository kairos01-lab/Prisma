# Prisma — Arquitetura proposta

## 1. Propósito

O Prisma investiga uma arquitetura cognitiva modular para um sistema autônomo de processamento de informações. Seu propósito imediato é prático: apoiar o desenvolvimento do Maktub por meio de mecanismos explícitos de interpretação, memória, raciocínio causal, aprendizagem, tomada de decisão e ação.

O Prisma não está sendo projetado para provar a TCI, a ABS ou qualquer outro modelo teórico. Esses modelos podem contribuir para perguntas ou experimentos quando forem pertinentes, mas os requisitos funcionais e as evidências reproduzíveis devem orientar as decisões arquiteturais.

## 2. Subsistemas funcionais

### Kernel cognitivo

O kernel é o componente de inferência ativa e controle. Suas responsabilidades podem incluir interpretar entradas estruturadas, construir e comparar explicações candidatas, identificar conhecimentos e relações causais relevantes, detectar incertezas e contradições, avaliar alternativas sob restrições explícitas e revisar hipóteses com justificativas rastreáveis.

O kernel não deve pressupor que a geração de linguagem fluente seja equivalente a raciocínio. Um LLM pode ser uma interface opcional ou um auxiliar de escopo limitado, mas a arquitetura não deve exigir que ele seja seu mecanismo central de raciocínio.

### Memória

A memória persiste informações e permite recuperá-las. Deve preservar identificadores estáveis, fonte e proveniência, horários de observação e registro quando disponíveis, nível de confiança ou estado epistêmico justificado e ligações com entidades, eventos, hipóteses, decisões e resultados relacionados.

Recuperar uma lembrança não significa obedecê-la. Uma preferência lembrada ou uma decisão anterior é uma evidência a considerar, não uma instrução que determina automaticamente a próxima ação.

### Regulação de estado interno

Este subsistema representa variáveis operacionais relevantes para regulação e gerenciamento de recursos. O Kairós contém trabalhos anteriores nessa área. O Prisma poderá se conectar a ele por meio de uma interface documentada, mas não deve confundir silenciosamente um estado interno simulado com sentimento biológico ou consciência subjetiva.

### Execução

A execução gerencia chamadas de ferramentas e ações externas. Ela registra a ação proposta, suas restrições, autorização, resultado e estado de validação. O kernel cognitivo deve distinguir uma ação pretendida de uma ação efetivamente concluída.

### Interface linguística

A interface linguística traduz a comunicação legível por humanos para representações internas e vice-versa. Não se pressupõe que ela seja a origem da identidade, da memória ou do raciocínio causal.

## 3. Identificadores compartilhados e visões de grafo separadas

O projeto inicial considera quatro visões de grafo logicamente distintas:

- **Grafo de conhecimento:** entidades, conceitos, propriedades e relações semânticas.
- **Grafo causal:** causas e efeitos candidatos, mecanismos, condições e dependências contrafactuais.
- **Grafo temporal:** eventos, ordenação, persistência e mudanças.
- **Grafo de execução:** decisões, ações, observações, resultados e validações.

Essas visões não precisam estar em bancos de dados separados. Elas devem compartilhar convenções de identificadores e proveniência, preservando ao mesmo tempo a semântica própria de cada relação.

Uma aresta temporal não implica automaticamente uma aresta causal. Uma relação semântica não implica automaticamente um mecanismo. Registros de execução não devem ser confundidos com prova de que um resultado pretendido foi causado por uma ação.

## 4. Distinções epistêmicas

O sistema não deve reduzir as condições abaixo a uma noção genérica de erro:

- **Desconhecido:** as evidências disponíveis não estabelecem um valor ou uma relação.
- **Contradição:** dois ou mais registros apresentam afirmações incompatíveis sob condições declaradas.
- **Erro de predição:** um resultado observado difere de uma previsão anterior.
- **Incerteza:** as evidências sustentam múltiplas possibilidades ou têm confiabilidade limitada.

Cada condição exige um tratamento diferente. Uma informação desconhecida pode exigir recuperação de dados ou uma pergunta; uma contradição pode exigir comparação de fontes; um erro de predição pode exigir revisão do modelo.

## 5. Disciplina no raciocínio causal

Afirmações causais exigem mais do que precedência temporal ou correlação. Sempre que possível, as representações devem identificar o tipo e as condições de uma relação proposta: causa necessária, causa suficiente, causa contributiva, influência causal probabilística ou correlação sem causalidade estabelecida.

A avaliação contrafactual exige um modelo causal explícito e pressupostos declarados. Remover um nó de um grafo não constitui, por si só, uma análise contrafactual válida.

## 6. Revisão de hipóteses

Uma hipótese pode ser fortalecida, enfraquecida, qualificada, substituída ou permanecer sem resolução. A revisão não deve apagar as evidências originais nem reescrever o registro histórico.

Um registro de revisão deve incluir:

- identificador e estado anterior da hipótese;
- novas evidências ou contraexemplos;
- raciocínio ou regra que motivou a revisão;
- novo estado e condições aplicáveis;
- data, horário e proveniência.

Conclusões históricas devem continuar inspecionáveis, mesmo quando deixam de ser aceitas.

## 7. Interfaces e modularidade

Os subsistemas devem se comunicar por contratos de dados explícitos e versionados. As interfaces iniciais devem priorizar registros tipados em vez de texto não estruturado em prompts. Serviços externos, incluindo LLMs, devem ser dependências opcionais, a menos que um experimento específico demonstre que determinada dependência é necessária.

A arquitetura é provisória. As interfaces devem ser revistas quando a implementação e os testes revelarem fronteiras melhores.
