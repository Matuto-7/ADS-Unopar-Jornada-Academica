# Aula 1 — Introdução a Projeto de Software

## O que compreendi sobre gestão de projetos

Ao estudar esta aula, compreendi que desenvolver software envolve mais do que escrever código. Um projeto transforma uma necessidade em uma solução dentro de limites de escopo, prazo, custo, recursos e qualidade. A gestão ajuda a equipe a combinar esses limites, organizar o trabalho, acompanhar resultados e comunicar decisões às pessoas interessadas. Em software, requisitos podem mudar, a complexidade pode ser difícil de estimar e uma solução tecnicamente funcional ainda pode não resolver o problema certo. Por isso, gerir também é tornar incertezas visíveis e revisar planos com base em evidências. [1, cap. 9, seção 1; 2]

Penso, por exemplo, em um cenário hipotético de agendamento para uma clínica. Antes de construir telas, a equipe precisaria entender quem agenda, quais regras impedem horários duplicados, quais dados são sensíveis e qual necessidade deve ser atendida primeiro. Se a regra de duração do atendimento não estiver alinhada, a interface poderia exibir horários que o serviço de agenda não aceita. A coordenação reduz esse tipo de desencontro, embora não elimine riscos.

Planejar também pode revelar dependências cedo. Se a disponibilidade vier de um serviço externo, a equipe pode validar a integração antes de investir em toda a interface. Isso não garante que não haverá atraso, mas permite discutir alternativas com mais informação. [1, cap. 9, seção 2]

## Equipe e matriz de responsabilidades

Um projeto reúne conhecimentos e interesses diversos, como desenvolvimento, testes, experiência do usuário, operação e representantes do negócio. Os cargos mudam entre organizações; o essencial é que as responsabilidades necessárias estejam cobertas e que as pessoas saibam como colaborar.

Entendi que dividir tarefas não basta: é preciso esclarecer quem executa, quem responde pelo resultado, quem contribui antes da decisão e quem precisa receber informação. A matriz RACI organiza esses papéis. **A — Accountable** é quem responde pelo resultado ou garante que a atividade seja concluída; essa pessoa pode ter autoridade de aprovação, mas *Accountable* não significa simplesmente “aprovador”. É recomendável haver uma pessoa claramente responsável por atividade. **R — Responsible** executa o trabalho; pode haver mais de uma pessoa responsável pela execução. **C — Consulted** contribui com conhecimento antes ou durante a decisão. **I — Informed** recebe atualizações. [2]

Exemplo hipotético para definir a regra de reserva:

| Atividade | Recepção | Produto | Desenvolvimento | Testes | Suporte |
|---|---:|---:|---:|---:|---:|
| Descrever a regra de duração e disponibilidade | C | A/R | C | C | I |
| Implementar a prevenção de reserva duplicada | I | C | A/R | C | I |
| Verificar os cenários de concorrência | C | I | R | A/R | I |
| Preparar instruções para atendimento | C | A | I | C | R |

Esta tabela é somente uma ilustração. Em uma RACI real, a equipe confirmaria os papéis e evitaria atribuir múltiplos “A” sem necessidade. A matriz ajuda a localizar lacunas e sobreposições, mas não substitui conversa, autonomia nem uma forma acordada de resolver impasses.

## Problemas de gestão e conflitos

Objetivos vagos, estimativas tratadas como garantias, comunicação fragmentada, mudanças sem análise de impacto, dependências ignoradas e falta de critérios de aceite podem comprometer um projeto. Uma mudança aparentemente pequena pode afetar interface, dados, testes e integrações. Por isso, uma solicitação precisa ser entendida e avaliada pelo valor esperado, esforço, riscos e impacto nas entregas já planejadas. [1, cap. 9, seções 2–4]

Conflitos podem revelar necessidades diferentes, em vez de serem apenas um problema pessoal. No cenário de agendamento, a recepção poderia querer mostrar horários imediatamente, enquanto a equipe de segurança poderia recomendar autenticação antes de exibir dados associados a pacientes. Para discutir essa divergência, seria preciso distinguir horário livre de informação pessoal, avaliar riscos e usabilidade e registrar a decisão e sua justificativa. O exemplo mostra uma análise possível; não relata uma decisão que eu tenha tomado em projeto real.

## Síntese pessoal

Ao organizar o tema, entendi a gestão como o trabalho que mantém objetivos, responsabilidades, comunicação e decisões conectados. Ela não torna o projeto infalível, mas pode facilitar a identificação de problemas e a negociação de mudanças antes que virem retrabalho.

## Referências

1. IEEE Computer Society. H. Washizaki (ed.). *Guide to the Software Engineering Body of Knowledge (SWEBOK Guide), Version 4.0a*. IEEE Computer Society, 2025. Cap. 9, “Software Engineering Management”, especialmente seções 1–4. [PDF oficial](https://ieeecs-media.computer.org/media/education/swebok/swebok-v4.pdf).
2. Friedman, Sanford. “Roles, responsibilities, and resources: best practices in managing people”. Trabalho apresentado no PMI Global Congress 2008—North America, Denver. Project Management Institute, 2008. [Artigo](https://www.pmi.org/learning/library/2019/04/07/15/30/best-practices-managing-people-quality-management-7012).
