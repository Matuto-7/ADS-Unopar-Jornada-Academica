# Aula 3 — Abordagens inovadoras em Projeto de Software

## Design Thinking em projetos de TI

Ao estudar Design Thinking, compreendi que se trata de uma abordagem de resolução de problemas que começa pelas pessoas e pelas necessidades que elas procuram atender. Em projetos de TI, isso ajuda a equipe a investigar o problema antes de escolher uma tecnologia ou construir funcionalidades. A intenção é combinar compreensão das pessoas, geração de alternativas e experimentação para desenvolver soluções úteis. Não é apenas uma técnica para criar telas atraentes: envolve entender o contexto de uso e testar se a solução responde a uma necessidade real. [1] [2]

Um modelo bastante conhecido organiza o processo em cinco modos: **empatia, definição, ideação, prototipação e teste**. Esses modos ajudam a estruturar o trabalho, mas não formam uma sequência rígida e universal. Diferentes instituições e equipes organizam o Design Thinking de maneiras distintas; na prática, é possível voltar a uma etapa anterior quando as observações ou os testes revelam que a compreensão do problema precisa ser revista. [1] [2]

### Empatia e definição do problema

A **empatia** consiste em procurar compreender as pessoas em seu contexto: o que tentam fazer, quais obstáculos encontram, que necessidades têm e como as soluções atuais afetam sua experiência. Isso pode envolver observação, conversas e análise do contexto de uso. A equipe deve evitar presumir que já conhece a causa do problema apenas porque recebeu um pedido de funcionalidade.

Na **definição**, as informações reunidas são organizadas para formular o problema de modo claro e centrado nas pessoas. Uma boa definição delimita uma necessidade que possa orientar a exploração de soluções, sem antecipar uma resposta técnica. Se a definição for estreita demais, pode esconder a necessidade mais importante; se for ampla demais, fica difícil decidir o que investigar ou testar.

**Exemplo didático:** em um sistema hipotético de agendamento, uma solicitação inicial poderia ser “adicionar mais filtros de horário”. Ao conversar com pessoas usuárias e observar como procuram vagas, a equipe talvez descubra que a dificuldade principal é saber quais horários ainda estão realmente disponíveis. A formulação do problema muda de “falta um filtro” para “as pessoas precisam identificar rapidamente opções de horário confiáveis”.

### Ideação, prototipação e testes

A **ideação** é a exploração de diferentes maneiras de responder ao problema definido. Em vez de se prender à primeira ideia, a equipe gera alternativas e depois as compara considerando a necessidade, a viabilidade técnica e as restrições do contexto. A variedade de perspectivas ajuda a evitar que uma solução familiar seja tratada como a única possível.

A **prototipação** torna uma ideia suficientemente concreta para ser examinada. Um protótipo pode ser um esboço, uma sequência de telas clicáveis, uma simulação ou uma implementação simples. Ele não precisa ter todos os recursos do produto: deve permitir investigar uma dúvida relevante com esforço proporcional ao que se quer aprender.

Nos **testes**, pessoas representativas do público podem experimentar o protótipo ou uma versão do sistema, enquanto a equipe observa o que funciona, o que causa dificuldade e quais hipóteses precisam ser revistas. O teste não serve apenas para confirmar que a ideia estava certa. Resultados inesperados também ajudam a redefinir o problema, criar novas alternativas e melhorar a solução. Por isso, empatia, definição, ideação, prototipação e teste podem se repetir de forma iterativa. [1] [2]

**Exemplo didático:** para investigar como apresentar horários de consulta, uma equipe hipotética pode desenhar duas versões simples da tela e pedir a pessoas usuárias que encontrem um horário em uma situação simulada. Se elas confundirem horários livres com solicitações já realizadas, a equipe obtém evidência para revisar os rótulos e a organização antes de investir na implementação completa.

Em projetos de software, essa abordagem pode apoiar desde a descoberta de necessidades até a avaliação de funcionalidades. Design Thinking se conecta ao desenvolvimento iterativo porque ambos podem usar ciclos de construção e aprendizagem. Também se relaciona ao MVP: um protótipo ajuda a testar a compreensão e a interação, enquanto um MVP busca testar hipóteses de produto com algo viável para produzir aprendizagem junto a usuários. Os dois podem contribuir, em momentos diferentes ou combinados, para reduzir incertezas antes de ampliar o investimento. [2] [3]

## MVP — Minimum Viable Product

O **Produto Mínimo Viável** (MVP, da expressão *Minimum Viable Product*) é uma versão de um produto planejada para testar uma hipótese importante e gerar aprendizagem validada sobre clientes ou usuários, com o menor esforço que ainda permita obter evidências úteis. O que é “mínimo” depende da hipótese: pode ser necessário construir uma parte funcional do software, enquanto outra pergunta pode ser investigada com um protótipo ou uma experiência controlada. O MVP não é definido por uma quantidade fixa de telas ou funcionalidades. [3] [4]

A finalidade do MVP é aprender antes de investir em uma solução mais ampla. A equipe explicita uma hipótese — por exemplo, que determinado público precisa de um recurso e conseguirá utilizá-lo —, prepara uma forma viável de testá-la, observa o uso e recolhe feedback ou outras medidas pertinentes. Com esses dados, pode manter a direção, melhorar a solução ou rever a hipótese. Esse ciclo liga experimentação, feedback e melhoria contínua; lançar uma versão, por si só, não garante aprendizagem se a equipe não souber que pergunta está tentando responder nem como avaliar o resultado. [3] [4]

Um MVP não é um produto simplesmente incompleto, defeituoso ou feito sem cuidado. “Mínimo” significa limitar o escopo ao necessário para testar a hipótese escolhida; “viável” significa que a experiência é suficientemente funcional e adequada para que o teste produza informação significativa. Cortar segurança, acessibilidade, confiabilidade ou qualidade essencial pode prejudicar usuários e invalidar o experimento. A equipe precisa selecionar o que pode ser simplificado sem comprometer a pergunta nem os requisitos necessários ao uso responsável. [4]

**Exemplo didático:** suponha que uma equipe queira verificar se pacientes preferem marcar consultas pelo celular em vez de telefonar. Um MVP poderia permitir consultar alguns horários e solicitar uma reserva, com confirmação clara do pedido. A equipe acompanha se as pessoas conseguem concluir o fluxo e conversa com elas sobre as dificuldades. Se a hipótese for sobre a demanda por lembretes, talvez o teste precise incluir um mecanismo de notificação; construir prontuário, pagamento e relatórios antes de testar essa hipótese não acrescentaria necessariamente evidência relevante.

O MVP também se diferencia de um protótipo, embora os dois possam se relacionar. Um protótipo costuma ser usado para explorar ou testar aspectos de uma ideia, como compreensão de uma tela ou viabilidade de uma interação. Um MVP é uma estratégia experimental orientada a hipóteses de produto e aprendizagem com usuários; sua forma pode incluir software funcional, mas não precisa ser uma versão reduzida convencional do produto. O critério central é a aprendizagem que o experimento pode produzir, não a aparência de um lançamento. [3] [4]

## Lean e Six Sigma em projetos de TI

### Pensamento Lean

O pensamento **Lean** busca criar valor conforme percebido pelo cliente usando os recursos com atenção e reduzindo atividades que não contribuem para esse valor. Sua origem moderna é geralmente relacionada ao desenvolvimento do Sistema Toyota de Produção no Japão, especialmente no período posterior à Segunda Guerra Mundial. A partir dessas práticas, ideias Lean passaram a ser aplicadas também a serviços, processos administrativos e trabalho do conhecimento, incluindo atividades de desenvolvimento e operação de software. [5] [6]

Para aplicar Lean, é necessário compreender o que tem valor para quem recebe o produto ou serviço e observar o fluxo de trabalho completo. Esperas, retrabalho, transferências desnecessárias, funcionalidades sem uso e defeitos podem consumir tempo sem aproximar o resultado da necessidade. Reduzir desperdício não significa simplesmente pressionar as pessoas a trabalhar mais rápido ou eliminar qualquer atividade que não apareça diretamente para o usuário. Testes, documentação necessária, segurança e manutenção podem ser essenciais para entregar valor de forma sustentável. Lean também enfatiza a melhoria contínua: as pessoas observam o processo, identificam obstáculos e experimentam mudanças para melhorar o fluxo e a qualidade. [5] [6]

**Exemplo didático:** em um fluxo hipotético de correção de falhas, a equipe pode perceber que chamados aguardam muitos dias entre triagem, aprovação e encaminhamento. Mapear o percurso do chamado ajuda a localizar esperas e transferências que não acrescentam análise técnica. A equipe pode testar uma forma mais simples de priorização e observar se o tempo de resposta melhora sem reduzir a qualidade da correção.

### Six Sigma e o ciclo DMAIC

**Six Sigma** é uma abordagem de melhoria da qualidade que utiliza dados e métodos sistemáticos para compreender e reduzir variações e defeitos em processos. Sua origem como iniciativa formal é associada à Motorola, na década de 1980. Enquanto Lean destaca a geração de valor, o fluxo e a redução de desperdícios, Six Sigma enfatiza medir o desempenho, entender as causas de variação e controlar os resultados. As duas abordagens têm pontos em comum, inclusive o foco no cliente e na melhoria, e podem ser combinadas quando o problema exige olhar tanto para desperdício quanto para defeitos ou inconsistência. [7] [8]

Um método conhecido de Six Sigma para melhorar um processo existente é o **DMAIC**, sigla em inglês para *Define, Measure, Analyze, Improve, Control*. Em português, as fases são **Definir, Medir, Analisar, Melhorar e Controlar**. Cada uma prepara a seguinte, orientando a equipe a delimitar o problema, estabelecer evidências do desempenho atual, investigar causas, testar melhorias e acompanhar se os ganhos se mantêm. [8]

1. **Definir:** esclarecer o problema, quem é afetado, o escopo e o objetivo da melhoria. Em TI, isso pode significar especificar quais falhas de um serviço serão investigadas, em vez de tentar “melhorar tudo” sem delimitação.
2. **Medir:** entender o processo atual e coletar dados confiáveis para estabelecer uma linha de base. Por exemplo, a equipe pode medir a frequência de falhas e o tempo entre a abertura e a resolução de incidentes, definindo com cuidado como cada medida será registrada.
3. **Analisar:** examinar os dados e o processo para identificar causas prováveis do desempenho insatisfatório. A equipe distingue causas sustentadas por evidências de suposições; encontrar uma correlação, por si só, não prova que um fator causou o problema.
4. **Melhorar:** propor e testar mudanças dirigidas às causas identificadas, comparando os resultados com a linha de base e avaliando efeitos indesejados. Uma alteração pode ser experimentada em um escopo controlado antes de ser ampliada.
5. **Controlar:** acompanhar o processo após a melhoria para verificar se o resultado se mantém. Isso pode incluir indicadores, responsáveis, alertas e procedimentos de resposta caso o desempenho volte a se deteriorar.

**Exemplo didático:** imagine que um serviço de software apresente tempos de resposta muito diferentes em horários de pico. Em DMAIC, a equipe delimitaria quais operações e usuários são afetados, mediria os tempos atuais, analisaria registros e condições de carga, testaria uma otimização e acompanharia os indicadores depois da mudança. O objetivo não seria apenas obter uma melhora pontual, mas entender o problema com dados e manter o desempenho desejado.

### Como Lean e Six Sigma se complementam

Lean e Six Sigma partem de ênfases diferentes, mas podem trabalhar juntos. Lean ajuda a perguntar quais etapas, esperas ou entregas não criam valor e como melhorar o fluxo. Six Sigma ajuda a investigar variação e defeitos com medidas e análise de causas. Em um projeto de TI, uma equipe pode usar o olhar Lean para reduzir filas na revisão de código e ferramentas de Six Sigma para identificar por que certas classes de defeito continuam escapando para produção. A escolha dos métodos deve acompanhar a natureza do problema e a disponibilidade de evidências; DMAIC não é necessário para toda melhoria pequena, e eliminar desperdício sem compreender seus efeitos pode prejudicar atividades essenciais. [6] [7] [8]

Essas ideias também se conectam aos tópicos anteriores. Design Thinking ajuda a compreender a necessidade antes de definir uma solução; MVP permite testar hipóteses com um escopo deliberado; e Lean e Six Sigma ajudam a melhorar o fluxo e a consistência dos processos que produzem e sustentam o software. Em conjunto, podem apoiar decisões baseadas em observação, feedback e dados, mantendo o foco em valor para as pessoas usuárias.

## Síntese pessoal

Ao estudar estas abordagens, compreendi que inovar em projetos de software não significa apenas adotar uma tecnologia nova. Design Thinking ajuda a investigar necessidades humanas e explorar soluções; MVP organiza experimentos para aprender com usuários sem construir de imediato tudo o que foi imaginado; Lean orienta a concentrar o esforço em valor e melhorar o fluxo; e Six Sigma oferece uma maneira estruturada de analisar variação e defeitos. Vejo uma conexão entre elas: compreender o problema, formular uma hipótese, testar uma resposta e usar evidências para decidir o próximo passo. Os exemplos desta aula são hipotéticos e servem para explicar os conceitos, não para relatar atividades que realizei.

## Referências

1. Stanford d.school. *Design Thinking Bootleg*. Stanford University, 2018. [Ferramentas e modos do Design Thinking](https://dschool.stanford.edu/tools/design-thinking-bootleg).
2. IBM. “What is Design Thinking?”. *IBM Think*. [Visão geral das etapas e da abordagem centrada nas pessoas](https://www.ibm.com/think/topics/design-thinking).
3. Ries, Eric. “What Is an MVP? Eric Ries Explains”. *Lean Startup Co.* [Definição de MVP e aprendizagem validada](https://leanstartup.co/resources/articles/what-is-an-mvp/).
4. Ries, Eric. “MVPs and Excellence”. *Startup Lessons Learned*, 14 jan. 2015. [MVP como experimento sem abandono da qualidade](https://www.startuplessonslearned.com/2015/01/mvps-and-excellence.html).
5. Lean Enterprise Institute. “What Is Lean?”. [Valor, desperdício e experimentação contínua](https://www.lean.org/explore-lean/what-is-lean/).
6. Lean Enterprise Institute. “A Brief History of Lean”. [Contexto histórico do Sistema Toyota de Produção](https://www.lean.org/explore-lean/a-brief-history-of-lean/).
7. American Society for Quality (ASQ). “Six Sigma Definition”. [Foco de Lean e Six Sigma e relação entre as abordagens](https://asq.org/quality-resources/six-sigma).
8. Godfrey, A. Blanton. “In the Beginning”. *Six Sigma Forum Magazine*, maio 2002, v. 1, n. 3, p. 46–49. American Society for Quality. [Entrevista sobre o início do Six Sigma na Motorola](https://asq.org/quality-resources/articles/in-the-beginning?id=cc3752925d8b4af1be0b90cc09fca449).
9. American Society for Quality (ASQ). “DMAIC Process: Define, Measure, Analyze, Improve, Control”. [Fases e finalidade do DMAIC](https://asq.org/quality-resources/dmaic).
