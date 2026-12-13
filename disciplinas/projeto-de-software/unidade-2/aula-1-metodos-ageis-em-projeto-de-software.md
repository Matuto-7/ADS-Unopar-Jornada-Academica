# Aula 1 — Métodos Ágeis em Projeto de Software

## O surgimento do Manifesto Ágil

Ao estudar métodos ágeis, compreendi que o Manifesto para Desenvolvimento Ágil de Software não surgiu como uma receita única nem como uma ferramenta específica. Em 11 a 13 de fevereiro de 2001, dezessete profissionais de software se reuniram em Snowbird, Utah, para encontrar pontos em comum entre diferentes abordagens de desenvolvimento. Entre elas estavam Extreme Programming (XP), Scrum, DSDM, Adaptive Software Development, Crystal e Feature-Driven Development. O grupo buscava expressar uma alternativa aos processos pesados e muito orientados à documentação que alguns participantes consideravam inadequados para lidar com mudanças e produzir software útil. [1] [2]

O resultado foi uma declaração curta de valores e princípios para orientar o desenvolvimento de software. Ela não eliminou métodos, planejamento, documentação ou ferramentas. Em vez disso, propôs um equilíbrio que dá mais atenção às pessoas, à colaboração, à entrega de software funcional e à adaptação. O Manifesto também não define, por si só, um processo completo de gestão: práticas e métodos específicos podem interpretar seus valores de maneiras diferentes. [1] [3]

## Os quatro valores do Manifesto

O Manifesto apresenta **quatro valores**, cada um expresso como uma comparação entre dois elementos. Entendi que a comparação indica uma preferência, não uma escolha de tudo ou nada: os elementos à direita continuam tendo valor, mas, diante de uma tensão entre eles, os elementos à esquerda recebem maior prioridade. [3]

### Indivíduos e interações acima de processos e ferramentas

Processos e ferramentas ajudam a coordenar o trabalho, mas não resolvem sozinhos problemas de entendimento, colaboração ou decisão. O valor destaca as pessoas que usam os processos e as conversas que permitem esclarecer dúvidas, compartilhar conhecimento e ajustar o trabalho. Um processo deve apoiar a equipe, em vez de impedir que ela responda ao que está acontecendo.

**Exemplo didático:** numa equipe que desenvolve um sistema de agendamento, um quadro de tarefas pode mostrar o andamento, mas uma conversa entre desenvolvimento, testes e atendimento pode revelar que a regra de cancelamento foi entendida de formas diferentes. A ferramenta organiza o trabalho; a interação ajuda a corrigir o entendimento.

### Software em funcionamento acima de documentação abrangente

Documentar decisões, requisitos e operação continua sendo importante. O valor enfatiza que documentação extensa, por si só, não demonstra que a solução atende a uma necessidade. Software que pode ser executado e avaliado permite observar resultados e obter feedback. A documentação deve ser útil para construir, manter, operar e compreender a solução.

**Exemplo didático:** em vez de considerar concluído um recurso de reserva apenas porque sua especificação foi aprovada, a equipe pode entregar uma versão funcional que permita consultar horários e testar a regra com pessoas usuárias. Uma descrição da regra e instruções de operação ainda podem acompanhar o recurso.

### Colaboração com o cliente acima de negociação contratual

Contratos e acordos ajudam a definir responsabilidades e limites. O valor dá prioridade à colaboração contínua com quem representa as necessidades do cliente para esclarecer objetivos, examinar resultados e tomar decisões informadas. O contrato não precisa ser ignorado; ele não deve impedir conversas que ajudem a entregar o que é mais valioso.

**Exemplo didático:** após avaliar uma versão de agendamento, uma representante da clínica percebe que pacientes precisam distinguir horários disponíveis de horários já solicitados. Uma conversa com a equipe pode esclarecer a necessidade e permitir revisar a solução, respeitando os acordos e restrições do projeto.

### Responder a mudanças acima de seguir um plano

Um plano oferece direção, previsões e coordenação, mas pressupostos podem mudar quando a equipe aprende mais sobre o problema, a tecnologia ou as pessoas usuárias. Este valor favorece avaliar novas informações e adaptar o plano quando isso criar mais valor do que manter uma decisão apenas porque foi prevista. Planejar continua necessário; a prioridade é não tratar o plano como imutável.

**Exemplo didático:** se uma regra nova da clínica exigir confirmação antes de reservar, a equipe avalia o impacto e reorganiza o trabalho. Ela atualiza o plano e comunica as consequências, em vez de implementar uma regra que já não atende à necessidade.

## Os doze princípios por trás do Manifesto

Os quatro valores apresentam prioridades amplas; os **doze princípios** desenvolvem orientações mais específicas para colocá-las em prática. Portanto, valores e princípios se relacionam, mas não são a mesma lista: há quatro valores e doze princípios. Abaixo, registro o sentido de cada princípio com paráfrases e exemplos hipotéticos. [4]

1. **Satisfazer o cliente por meio de entregas antecipadas e contínuas de software valioso.** O trabalho deve produzir resultados úteis cedo e continuar entregando valor, em vez de deixar toda a validação para o final. *Exemplo didático:* disponibilizar primeiro a consulta de horários e, depois, acrescentar cancelamento.

2. **Receber mudanças nos requisitos, inclusive em etapas avançadas.** Mudanças podem revelar uma oportunidade ou uma necessidade importante; a equipe avalia como incorporá-las de modo que beneficiem o cliente. Isso não significa aceitar toda solicitação sem analisar custo, risco e impacto. *Exemplo didático:* revisar a prioridade da confirmação de reserva depois que testes mostram que a pessoa usuária não sabe se o pedido foi registrado.

3. **Entregar software funcional com frequência, preferindo intervalos menores.** Ciclos curtos reduzem o tempo entre construir uma solução e observar seu resultado. O princípio apresenta como referência entregas de algumas semanas a alguns meses, com preferência pelo período mais curto. *Exemplo didático:* demonstrar uma versão executável do fluxo de reserva ao fim de um ciclo curto.

4. **Manter pessoas de negócio e desenvolvedores trabalhando juntas diariamente durante o projeto.** A colaboração frequente aproxima o conhecimento do problema das decisões técnicas e ajuda a resolver dúvidas enquanto o trabalho avança. *Exemplo didático:* uma pessoa responsável pelas regras de atendimento esclarece diariamente dúvidas sobre duração e disponibilidade dos horários.

5. **Construir projetos em torno de pessoas motivadas, oferecendo apoio e confiança.** A equipe precisa de condições, recursos e autonomia compatíveis com suas responsabilidades. Confiança não elimina prestação de contas; favorece que as pessoas organizem o trabalho e assumam compromisso com os resultados. *Exemplo didático:* a equipe recebe acesso a um ambiente de testes e pode decidir como dividir uma funcionalidade dentro dos objetivos acordados.

6. **Usar a conversa face a face como forma eficiente de compartilhar informação dentro e com a equipe.** O princípio destaca a riqueza do diálogo direto, em que perguntas e respostas ajudam a corrigir mal-entendidos rapidamente. Em equipes distribuídas, ferramentas de comunicação podem facilitar essa interação, embora o princípio original destaque a conversa presencial como referência. O essencial é permitir uma comunicação clara e efetiva. *Exemplo didático:* uma conversa rápida entre produto e desenvolvimento resolve uma ambiguidade que uma longa troca de mensagens poderia prolongar.

7. **Usar software funcionando como principal medida de progresso.** Tarefas concluídas e documentos produzidos podem informar o andamento, mas não substituem a verificação de uma solução executável que atende a critérios relevantes. *Exemplo didático:* medir o avanço por reservas que passam pelo fluxo completo de teste, em vez de contar apenas telas desenhadas.

8. **Promover desenvolvimento sustentável, mantendo um ritmo que possa continuar.** Patrocinadores, desenvolvedores e usuários devem conseguir sustentar o trabalho por tempo indeterminado, sem depender continuamente de jornadas excessivas. Um ritmo estável favorece qualidade e previsibilidade. *Exemplo didático:* planejar ciclos de acordo com a capacidade real da equipe, incluindo tempo para testes e correções.

9. **Manter atenção contínua à excelência técnica e ao bom design.** Qualidade interna, arquitetura adequada e código compreensível tornam mais seguro evoluir o produto. Entregar rapidamente não deve significar acumular defeitos e fragilidade técnica que dificultem mudanças futuras. *Exemplo didático:* a equipe automatiza testes da regra que impede duas reservas para o mesmo horário, reduzindo o risco ao alterar o fluxo.

10. **Buscar simplicidade, maximizando o trabalho que não precisa ser feito.** Simplicidade significa concentrar esforço no que é necessário para alcançar o objetivo e evitar funcionalidades ou etapas sem valor claro. Não equivale a descuido ou baixa qualidade. *Exemplo didático:* validar a necessidade de notificações antes de criar vários tipos de aviso que ninguém solicitou.

11. **Permitir que boas arquiteturas, requisitos e designs emerjam de equipes auto-organizáveis.** Pessoas próximas do trabalho podem descobrir soluções melhores ao colaborar e organizar como executar os objetivos acordados. Auto-organização não significa ausência de propósito, limites ou responsabilidade. *Exemplo didático:* a equipe compara opções para separar a regra de disponibilidade da interface e escolhe em conjunto uma estrutura que possa testar e manter.

12. **Refletir regularmente sobre como trabalhar melhor e ajustar o comportamento.** A equipe examina sua forma de colaborar, identifica obstáculos e experimenta mudanças para se tornar mais eficaz. A reflexão só produz aprendizagem quando pode influenciar o trabalho seguinte. *Exemplo didático:* depois de um ciclo, a equipe percebe que dúvidas sobre critérios de aceite surgem tarde e passa a esclarecê-los antes de iniciar cada funcionalidade.

## Como valores e princípios se conectam ao desenvolvimento

Ao relacionar as duas listas, compreendi que os valores indicam a direção e os princípios ajudam a reconhecer comportamentos coerentes com ela. Colaboração com o cliente se conecta à entrega contínua de valor, à comunicação diária e à abertura a mudanças. Valorizar software em funcionamento aparece na entrega frequente e na avaliação de progresso por resultados executáveis. Dar prioridade a indivíduos e interações se relaciona à confiança, à conversa e à auto-organização. Responder a mudanças se apoia em ciclos curtos, qualidade técnica e reflexão contínua. [3] [4]

Essas ideias são aplicadas por meio de decisões contextualizadas, não por uma lista fixa de cerimônias. Uma equipe pode usar práticas diferentes e ainda se orientar pelos mesmos valores. Da mesma forma, chamar um processo de “ágil” ou realizar reuniões frequentes não garante que haja colaboração efetiva, feedback útil, qualidade sustentável ou entregas de valor. [5]

**Exemplo didático integrado:** numa iniciativa hipotética para criar um sistema de agendamento, a equipe começa entregando uma forma simples de consultar horários. Pessoas que representam o atendimento e a equipe de desenvolvimento avaliam juntas o resultado. O retorno mostra que é necessário explicar a confirmação da reserva, então a prioridade muda. A equipe ajusta o plano, implementa a confirmação, testa a regra contra reservas duplicadas e revisa ao final do ciclo como melhorar o próximo. O exemplo ilustra os princípios; não descreve uma atividade ou projeto que eu tenha realizado.

## Síntese pessoal

Ao estudar o Manifesto Ágil, entendi que agilidade não significa abandonar planejamento, documentação, contratos ou ferramentas. Significa reconhecer o valor desses elementos e, ao mesmo tempo, priorizar pessoas e interação, software funcional, colaboração com o cliente e resposta a mudanças. Os doze princípios detalham essa orientação por meio de entrega frequente de valor, comunicação, qualidade técnica, ritmo sustentável, simplicidade, auto-organização e aprendizagem contínua. Para mim, a ideia central é usar feedback e colaboração para ajustar o trabalho sem perder de vista o valor que o software deve entregar.

## Referências

1. Highsmith, Jim. “History: The Agile Manifesto”. Agile Alliance, 2001. [Histórico do encontro de Snowbird](https://agilemanifesto.org/history).
2. Agile Manifesto Authors. “Manifesto para Desenvolvimento Ágil de Software”. 2001. Tradução para português brasileiro. [Manifesto e os quatro valores](https://agilemanifesto.org/iso/ptbr/manifesto.html).
3. Agile Alliance. “What is the Agile Manifesto?”. *Agile Essentials: Agile 101*. [Explicação dos valores e do Manifesto](https://agilealliance.org/agile101/the-agile-manifesto/).
4. Agile Manifesto Authors. “Princípios por trás do Manifesto Ágil”. 2001. Tradução para português brasileiro. [Os doze princípios](https://agilemanifesto.org/iso/ptbr/principles.html).
5. Agile Alliance. “What is Agile?”. *Agile 101*. [Agilidade como conjunto de métodos e práticas orientados pelos valores e princípios](https://agilealliance.org/agile101/).
