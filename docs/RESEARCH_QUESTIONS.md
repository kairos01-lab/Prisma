# Prisma: questões de pesquisa em aberto

**Estado:** perguntas exploratórias, não respostas estabelecidas.

O Prisma está sendo desenvolvido como uma linha de pesquisa em aberto. As perguntas abaixo identificam incertezas que devem orientar a investigação, e não pressupostos que a arquitetura já tenha resolvido.

## 1. Representação e memória

- Qual é a menor representação tipada útil para conhecimento e experiências persistentes?
- Como os registros podem preservar proveniência, contexto e escopo temporal sem tornar a recuperação proibitivamente cara?
- Como o sistema deve representar incerteza, ambiguidade e interpretações concorrentes?
- Como memórias recuperadas podem informar decisões sem se transformarem em instruções automáticas?

## 2. Raciocínio causal

- Qual representação é suficiente para distinguir afirmações causais de correlações e sequências temporais?
- Como relações necessárias, suficientes, contributivas e probabilísticas devem ser representadas?
- Sob quais pressupostos o sistema pode avaliar questões contrafactuais?
- Como modelos causais podem ser revisados quando observações entram em conflito com suas previsões?

## 3. Revisão epistêmica

- Como o sistema pode distinguir informação ausente, contradição, incerteza e erro de predição?
- Como hipóteses podem ser revisadas preservando o histórico de evidências e conclusões anteriores?
- Como a confiança e o escopo devem mudar quando novas evidências se aplicam apenas sob condições específicas?
- Quando o sistema deve suspender o julgamento em vez de forçar uma resposta única?

## 4. Inferência e decisão

- Quais operações úteis de inferência podem ser realizadas por mecanismos determinísticos ou simbólicos?
- Em quais situações métodos probabilísticos são necessários?
- Como o sistema pode comparar ações usando contexto, memória, restrições e consequências esperadas?
- Como os rastros de decisão podem permanecer inspecionáveis sem se tornarem excessivamente caros ou extensos?

## 5. Regulação interna e execução

- Quais variáveis operacionais internas melhoram a estabilidade ou a alocação de recursos?
- Como a regulação deve influenciar a inferência e a ação sem ocultar ou distorcer evidências?
- Como os resultados das ações podem retornar à memória e aos modelos preservando um histórico confiável de eventos?

## 6. Independência de LLMs e eficiência local

- Quais mecanismos próprios são necessários para que o kernel execute interpretação, inferência, revisão e decisão sem depender de LLMs?
- Quais representações e algoritmos oferecem o melhor equilíbrio entre capacidade, previsibilidade e custo computacional?
- Como limitar memória residente, latência, consumo energético e aquecimento em dispositivos móveis?
- Como o sistema deve se comportar quando recursos computacionais estiverem escassos ou degradados?
- Quais capacidades ficam limitadas ou indisponíveis ao adotar uma arquitetura independente de LLMs?

## 7. Falseabilidade e avaliação

Trabalhos futuros devem definir tarefas específicas, linhas de base, métricas e condições de falha antes de interpretar os resultados. Comparações possíveis incluem:

- recuperação de informações com e sem restrições de proveniência;
- revisão de hipóteses com e sem preservação histórica;
- decisões diante de memórias conflitantes ou restrições alteradas;
- previsões causais comparadas a linhas de base não causais;
- latência, memória, energia e temperatura em cargas de trabalho equivalentes;
- operação local com e sem conexão de rede, quando aplicável.

Um resultado em uma tarefa não deve ser generalizado para toda a arquitetura. Resultados negativos e inconclusivos também são relevantes e devem ser relatados.

## Convite para contribuições

São bem-vindas indicações de trabalhos anteriores, críticas às distinções propostas, representações alternativas e sugestões de pequenos testes capazes de refutar ou aprimorar o projeto.
