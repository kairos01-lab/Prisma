# Prisma — Arquitetura proposta

## 1. Propósito

O Prisma investiga uma arquitetura cognitiva modular para um sistema autônomo de processamento de informações. Seu propósito imediato é prático: apoiar o desenvolvimento do Maktub por meio de mecanismos próprios de interpretação, memória, raciocínio causal, aprendizagem, tomada de decisão e ação.

O Prisma é concebido para ser **independente de grandes modelos de linguagem (LLMs)**. O kernel cognitivo e os demais subsistemas essenciais não devem depender de inferência por LLM, seja local ou remota. A direção de engenharia considera operação local e, como cenário-alvo importante, dispositivos móveis com limites de processamento, memória, energia, latência e dissipação térmica.

Essa independência é um requisito de projeto, não uma capacidade já demonstrada. A viabilidade deverá ser avaliada com implementações e medições em hardware real.

O Prisma não está sendo projetado para provar a TCI, a ABS ou qualquer outro modelo teórico. Esses modelos podem contribuir para perguntas ou experimentos quando forem pertinentes, mas os requisitos funcionais e as evidências reproduzíveis devem orientar as decisões arquiteturais.

## 2. Subsistemas funcionais

### Kernel cognitivo

O kernel é o componente de inferência ativa e controle. Suas responsabilidades podem incluir interpretar representações estruturadas, construir e comparar explicações candidatas, identificar conhecimentos e relações causais relevantes, detectar incertezas e contradições, avaliar alternativas sob restrições explícitas e revisar hipóteses com justificativas rastreáveis.

O kernel deve possuir mecanismos próprios de processamento e decisão. Fluência linguística não é critério suficiente para inferência, e a execução de um modelo de linguagem não é pressuposto para o funcionamento cognitivo do sistema.

### Memória

A memória persiste informações e permite recuperá-las. Deve preservar identificadores estáveis, fonte e proveniência, horários de observação e registro quando disponíveis, nível de confiança ou estado epistêmico justificado e ligações com entidades, eventos, hipóteses, decisões e resultados relacionados.

Recuperar uma lembrança não significa obedecê-la. Uma preferência lembrada ou uma decisão anterior é uma evidência a considerar, não uma instrução que determina automaticamente a próxima ação.

### Regulação de estado interno

Este subsistema representa variáveis operacionais relevantes para regulação e gerenciamento de recursos. O Kairós contém trabalhos anteriores nessa área. O Prisma poderá se conectar a ele por meio de uma interface documentada, mas não deve confundir silenciosamente um estado interno simulado com sentimento biológico ou consciência subjetiva.

### Representações causais

As representações causais organizam relações candidatas entre condições, mecanismos e efeitos. Devem manter explícitos os pressupostos e as condições de validade, sem converter sequência temporal ou correlação em causalidade automaticamente.

### Execução

A execução gerencia ações e interações com o ambiente. Ela registra a ação proposta, suas restrições, autorização, resultado e estado de validação. O kernel cognitivo deve distinguir uma ação pretendida de uma ação efetivamente concluída.

### Entrada e saída

Os mecanismos de entrada e saída recebem observações e solicitações e apresentam resultados em formatos adequados às tarefas e aos dispositivos. Eles não constituem o núcleo cognitivo: devem transformar dados para contratos internos explícitos, sem concentrar memória, inferência, causalidade ou decisão em uma camada de geração de linguagem.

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

Os subsistemas devem se comunicar por contratos de dados explícitos e versionados. As interfaces devem priorizar registros tipados, mensagens compactas e estruturas adequadas à execução local. Dependências essenciais de processamento cognitivo não devem exigir serviços externos de inferência ou modelos de linguagem.

A arquitetura é provisória. As interfaces devem ser revistas quando a implementação e os testes revelarem fronteiras melhores.

## 8. Restrições de execução local e móvel

A operação em dispositivos móveis é um cenário-alvo de projeto, não uma capacidade já comprovada. A arquitetura deverá ser avaliada considerando:

- latência de resposta e previsibilidade do tempo de execução;
- memória residente e crescimento do armazenamento persistente;
- consumo energético em tarefas curtas e prolongadas;
- temperatura e redução de desempenho por aquecimento;
- funcionamento sem conexão com serviços externos;
- degradação controlada quando recursos estiverem limitados.

Evitar dependência de LLM não garante, por si só, baixo consumo ou boa resposta. Estruturas de memória, grafos, inferência e execução também podem se tornar custosas. A avaliação deve medir o sistema completo em dispositivos representativos.
