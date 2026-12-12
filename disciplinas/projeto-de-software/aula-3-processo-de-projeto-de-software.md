# Aula 3 — Processo de Projeto de Software

## Processo, grupos de processos e fases

Compreendi processo como um conjunto organizado de atividades, decisões e resultados que orienta o trabalho. No gerenciamento de projetos, iniciação, planejamento, execução, monitoramento e controle e encerramento são **grupos de processos**: agrupam atividades de gestão por sua finalidade. Não são, por si só, fases sequenciais do ciclo de vida. [1, cap. 9] [3]

Uma **fase do ciclo de vida** é uma divisão do projeto relacionada ao produto ou à entrega, como descoberta, construção, validação e implantação. Dentro de uma fase podem ocorrer atividades de planejamento, execução e controle; esses grupos podem se repetir ou se sobrepor. Por exemplo, ao construir uma primeira versão e depois uma segunda, a equipe pode planejar, executar, monitorar e controlar cada ciclo, mesmo que ambos estejam dentro de uma única fase maior de desenvolvimento. Os nomes e a quantidade de fases dependem do projeto; os grupos descrevem funções de gestão, não um cronograma universal. [1] [2] [3]

## Iniciação e planejamento

Na **iniciação**, a equipe esclarece por que o projeto existe, quem será afetado, qual problema pretende resolver e quais limites precisam ser considerados. Também avalia viabilidade inicial: existem tecnologia, competência, tempo, orçamento e acesso às pessoas necessários? A compreensão do propósito e do escopo preliminar ajuda a decidir se vale avançar. [1, cap. 9, seção 1]

No exemplo hipotético de agendamento, “precisamos de um aplicativo” ainda não define o problema. A equipe precisaria investigar se a dificuldade principal é evitar conflitos de horários, reduzir trabalho manual ou permitir marcações fora do expediente. Cada resposta pode levar a prioridades e soluções diferentes.

No **planejamento**, esse entendimento vira um caminho de trabalho. A equipe detalha entregas, requisitos e critérios de aceitação, estima esforço e prazo, identifica dependências, define responsabilidades, planeja qualidade e registra riscos. Estimativas são previsões condicionadas à informação disponível, não garantias. Conforme aprende, a equipe pode revisá-las. [1, cap. 9, seção 2]

## Execução, monitoramento e controle

Na **execução**, a equipe realiza o trabalho e produz resultados: pode especificar requisitos, projetar, programar, testar, documentar e preparar a implantação. A coordenação remove impedimentos e mantém comunicação com as partes interessadas. [1, cap. 9, seção 3]

O monitoramento e o controle acontecem em paralelo à execução. A equipe verifica progresso, qualidade, riscos e aderência aos objetivos, identifica desvios e decide ações. No exemplo, duas pessoas poderiam tentar reservar ao mesmo tempo o último horário disponível. Um teste de concorrência que reproduza essa situação fornece evidência de que a regra de reserva precisa ser protegida também no armazenamento de dados, não apenas na tela. A equipe pode então rever o desenho e os critérios de aceite.

Se uma integração externa atrasar, o controle não consiste apenas em cobrar a data: é preciso avaliar impacto nas dependências e entregas, comunicar uma previsão atualizada e considerar alternativas. Uma mudança também deve ser analisada pelo valor, custo, risco e efeito sobre o que já foi planejado. [1, cap. 9, seção 3]

## Encerramento e avaliação

No **encerramento**, confirma-se o aceite conforme critérios combinados, concluem-se pendências administrativas, organizam-se artefatos e transfere-se o produto para quem vai operá-lo ou mantê-lo. Formalizar o encerramento esclarece o que foi entregue, o que ficou fora do escopo e quem assume as responsabilidades seguintes. [1, cap. 9, seção 5]

A avaliação considera resultados e processo: quais objetivos foram atendidos, quais riscos ocorreram, onde houve retrabalho e o que pode melhorar. Isso não precisa ser uma busca por culpados. No exemplo, a equipe poderia concluir que testar a integração com o calendário durante a iniciação teria revelado mais cedo uma limitação. Essa conclusão é hipotética, não um relato de experiência minha.

| Grupo de processos | Pergunta orientadora | Resultados típicos |
|---|---|---|
| Iniciação | Por que fazer e para quem? | Propósito, partes interessadas e escopo inicial |
| Planejamento | Como organizar e acompanhar o trabalho? | Entregas, estimativas, critérios, responsabilidades e riscos |
| Execução | Como produzir os resultados? | Trabalho realizado e entregas |
| Monitoramento e controle | Como sabemos se precisamos ajustar a rota? | Evidências, decisões, comunicação de desvios e ajustes |
| Encerramento | O que foi aceito e transferido? | Aceite, transição e registro de aprendizados |

Esta tabela resume grupos de processos; não os apresenta como fases obrigatoriamente percorridas uma única vez e em ordem.

## Síntese pessoal

Ao organizar esses processos, compreendi que iniciar conecta o trabalho a uma necessidade, planejar dá forma à resposta, executar produz entregas, monitorar e controlar permite agir com base em evidências, e encerrar formaliza a transição e o aprendizado. Eles podem se repetir em diferentes fases ou ciclos do projeto.

## Referências

1. IEEE Computer Society. H. Washizaki (ed.). *Guide to the Software Engineering Body of Knowledge (SWEBOK Guide), Version 4.0a*. IEEE Computer Society, 2025. Cap. 9, “Software Engineering Management”: seções 1 “Initiation and Scope Definition”, 2 “Software Project Planning”, 3 “Software Project Execution” e 5 “Closure”. [PDF oficial e índice do capítulo](https://ieeecs-media.computer.org/media/education/swebok/swebok-v4.pdf).
2. Project Management Institute. “Projects and The Project Lifecycle”. Página institucional; distingue fases do ciclo de vida dos grupos de processos de gerenciamento. [PMI](https://www.pmi.org/es-es/about/what-is-a-project).
3. Project Management Institute. “Agile project management and the PMBOK® guide”. *PMI Learning Library*. [Artigo](https://www.pmi.org/learning/library/agile-project-management-pmbok-waterfall-7042).
