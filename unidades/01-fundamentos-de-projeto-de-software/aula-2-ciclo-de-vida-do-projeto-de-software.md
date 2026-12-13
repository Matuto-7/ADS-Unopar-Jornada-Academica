# Aula 2 — Ciclo de Vida do Projeto de Software

## O que é um ciclo de vida

Nesta aula, organizei ciclo de vida como a forma pela qual o projeto estrutura o trabalho desde sua definição até a entrega e o encerramento. O ciclo descreve como planejamento, construção, avaliação e entrega se relacionam. A escolha depende da estabilidade dos requisitos, dos riscos, das restrições externas, da possibilidade de obter feedback e da necessidade de disponibilizar partes do produto cedo. Não existe um ciclo ideal para todos os contextos. [1, seção 3.1]

Também distingui o ciclo de vida do projeto do ciclo de vida do produto. O projeto é o esforço temporário que busca uma mudança ou entrega; o produto pode seguir em operação, manutenção e evolução depois que aquele projeto termina. [3]

## Ciclo de vida clássico

O modelo clássico, frequentemente associado ao modelo em cascata, organiza o trabalho em etapas predominantemente sequenciais, como requisitos, análise e projeto, implementação, testes, implantação e manutenção. Os resultados de uma etapa orientam a seguinte. Isso favorece planejamento antecipado, documentação, rastreabilidade e marcos de revisão. [3]

Essa organização pode ser adequada quando o problema e as exigências são relativamente estáveis, ou quando contratos e normas exigem evidências e aprovações formais. Imagine uma migração de dados com formatos conhecidos e uma janela de interrupção previamente definida: detalhar etapas e critérios antes da execução pode ajudar a coordenar a mudança. Ainda assim, a equipe precisa validar premissas. Se descobrir tarde que a regra de conversão estava errada, corrigir dados já migrados pode custar mais.

“Sequencial” não quer dizer que seja impossível retornar a uma etapa. Defeitos, mudanças e novas evidências podem exigir revisão. O risco está em planejar como se uma etapa concluída jamais precisasse ser revisitada, mesmo quando há incerteza.

## Abordagens preditiva e adaptativa

Uma abordagem **preditiva** define grande parte do escopo e do plano com antecedência. A equipe compara o realizado com uma referência planejada e avalia mudanças por seus impactos. Ela é útil quando há conhecimento para estimar e previsibilidade contratual ou regulatória tem peso.

Uma abordagem **adaptativa** planeja em ciclos curtos e revê prioridades à medida que aprende com feedback e mudanças no contexto. É útil quando requisitos e solução ainda estão sendo descobertos. Adaptativa não significa ausência de plano: há planejamento contínuo, com mais detalhe próximo do trabalho e revisão frequente. As abordagens podem ser combinadas — por exemplo, manter orçamento e marcos de governança definidos e desenvolver a experiência do usuário em ciclos adaptativos. [1, seção 3.1] [2] [3]

| Aspecto | Preditiva | Adaptativa |
|---|---|---|
| Escopo | Grande parte é definida cedo | É refinado conforme o aprendizado |
| Mudanças | Analisadas em relação ao plano e seus impactos | Consideradas na priorização dos ciclos seguintes |
| Feedback | Em marcos planejados | Frequente durante o desenvolvimento |
| Exemplo ilustrativo | Migração com formato e janela de mudança conhecidos | Serviço novo cuja experiência precisa ser validada com usuários |

Essas características são tendências, não regras absolutas. Uma equipe preditiva ainda pode receber feedback e uma equipe adaptativa ainda precisa cuidar de prazo, custo e riscos.

## Ciclos incrementais e iterativos

Entendi que **incremental** e **iterativo** descrevem aspectos diferentes do desenvolvimento. Incremental significa acrescentar capacidades em partes; iterativo significa revisar e melhorar uma solução com base em feedback ou aprendizado. Um ciclo pode ser incremental, iterativo ou combinar ambos. [1, seção 3.1]

No cenário hipotético de agendamento, um primeiro incremento poderia permitir consultar e reservar horários. Um segundo acrescentaria cancelamento e remarcação. Depois de observar que pessoas usuárias não percebem a confirmação da reserva, uma iteração poderia alterar a mensagem e a hierarquia visual dessa mesma funcionalidade. Assim, o incremento ampliou o produto, enquanto a iteração refinou algo existente.

Também é possível combinar os dois no mesmo ciclo: entregar a consulta de horários e, durante a construção, iterar sobre sua apresentação com feedback. A entrega precisa continuar integrada e testada. Partes pequenas reduzem o tempo até obter feedback, mas, se forem construídas sem considerar limites e dependências do sistema, podem acumular inconsistências. [1, seção 3.1] [4]

## Síntese pessoal

Ao estudar os ciclos, compreendi que a escolha depende do contexto. A abordagem preditiva dá mais ênfase à definição antecipada; a adaptativa revisa prioridades conforme aprende. Incrementos acrescentam capacidades, enquanto iterações refinam soluções. Essas características podem coexistir em uma mesma iniciativa.

## Referências

1. Project Management Institute e Agile Alliance. *Agile Practice Guide*. Newtown Square, PA: Project Management Institute, 2017. Seção 3.1, “Characteristics of Project Life Cycles”. ISBN 978-1-62825-199-9. [Registro oficial do PMI](https://www.pmi.org/shop/p-/book/agile-practice-guide-%28english%29/00101602301).
2. Project Management Institute. “A Spectrum of Approaches”. *Thought Leadership Series on Achieving Greater Agility*, novembro de 2017. [Página oficial do material e PDF](https://www.pmi.org/learning/thought-leadership/series/achieving-greater-agility/spectrum-of-approaches).
3. Burgan, Stephen C.; Burgan, Diana S. “One size does not fit all: Choosing the right project approach”. Trabalho apresentado no PMI Global Congress 2014—North America, Phoenix. Project Management Institute, 2014. [Artigo](https://www.pmi.org/learning/library/choosing-right-project-approach-9346).
4. IEEE Computer Society. H. Washizaki (ed.). *SWEBOK Guide, Version 4.0a*. 2025, cap. 11, “Software Engineering Models and Methods”. [PDF oficial](https://ieeecs-media.computer.org/media/education/swebok/swebok-v4.pdf).
