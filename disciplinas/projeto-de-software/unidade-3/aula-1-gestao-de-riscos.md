# Aula 1 — Gestão de riscos

## Risco em projetos de software

Nesta aula compreendi risco como o efeito da incerteza sobre os objetivos de um projeto. No desenvolvimento de software, uma incerteza pode afetar prazo, custo, escopo, qualidade, segurança, operação ou a capacidade de atender às necessidades das pessoas usuárias. O risco pode representar uma ameaça — um efeito desfavorável — e, em algumas abordagens, também uma oportunidade. Neste registro, concentro os exemplos nas ameaças para mostrar como a equipe pode se preparar. [1]

Um risco ainda é potencial: pode acontecer, mas não aconteceu necessariamente. Um problema ou impedimento já ocorreu e requer resposta imediata. Por exemplo, “o fornecedor pode atrasar a liberação da integração com o calendário” é um risco. Se a data combinada passou sem a liberação, o atraso tornou-se um problema. A distinção importa porque, diante de um risco, posso planejar ações antes do evento; diante de um problema, preciso também limitar seus efeitos atuais e reorganizar o trabalho. [2] [3]

Para tornar a diferença concreta, imagino um sistema hipotético de agendamento de uma clínica. Antes da implantação, a equipe percebe que ainda não confirmou se o serviço externo de mensagens permite enviar lembretes em volume suficiente. A limitação é incerta e pode atrasar uma entrega: trata-se de um risco. Se o serviço rejeita os envios durante um teste de carga, há um problema observado; a equipe deve tratá-lo e revisar o risco relacionado à capacidade do serviço.

## Mapeamento e identificação de riscos

Mapear riscos é procurar incertezas de forma organizada, registrar o que pode acontecer e relacioná-lo aos objetivos e às partes interessadas afetadas. Não basta criar uma lista genérica de preocupações. Uma identificação útil descreve circunstâncias compreensíveis, possíveis consequências e sinais que ajudem a equipe a acompanhar a situação. A identificação pode começar no início do projeto, mas continua à medida que requisitos, arquitetura, equipe, fornecedores e condições de operação se tornam mais claros. [1] [2]

No início, a equipe pode combinar como fará a gestão: quais objetivos são prioritários, quais escalas serão usadas, quem atualiza o registro, com que frequência os riscos serão revistos e quem pode decidir respostas. Em seguida, investiga fontes de incerteza e formula riscos. Entre as técnicas que podem ser combinadas estão:

- **Brainstorming:** pessoas com diferentes responsabilidades levantam possíveis incertezas sem interromper a geração inicial de ideias. Depois, agrupam e esclarecem os itens, evitando que uma preocupação vaga seja tratada imediatamente como fato.
- **Entrevistas:** conversas estruturadas com pessoas desenvolvedoras, usuárias, responsáveis pela clínica, segurança, operação e fornecedores podem revelar dependências, restrições e expectativas que não aparecem nos documentos.
- **Análise documental:** requisitos, contratos, cronogramas, decisões de arquitetura, relatórios de teste, políticas de segurança e planos de implantação podem apontar lacunas, premissas e dependências.
- **Lições aprendidas e listas de verificação:** revisar registros de projetos anteriores e listas de riscos recorrentes ajuda a lembrar categorias que a equipe poderia deixar passar. Essas referências orientam perguntas; não provam que o mesmo risco existe no projeto atual. [2] [3] [4]

Também considero útil percorrer cada parte do sistema e do trabalho: cadastro de pacientes, disponibilidade de horários, confirmação e cancelamento, notificações, integração com calendário, armazenamento de dados, implantação e suporte. Uma taxonomia pode ajudar a examinar dimensões técnicas, organizacionais e externas de maneira repetível. A taxonomia do SEI, por exemplo, foi concebida para apoiar a identificação sistemática de riscos em projetos dependentes de software. As categorias escolhidas devem se ajustar ao projeto, em vez de substituir a análise do contexto. [4]

Ao formular cada risco, procuro conectar **causa**, **evento incerto** e **consequência**. No sistema hipotético: “Como a equipe ainda não validou os limites de envio do provedor de mensagens (causa), o serviço pode não processar todos os lembretes no horário previsto (evento), o que pode reduzir a comunicação com pacientes e exigir uma alternativa de notificação (consequência)”. Essa forma torna o risco verificável e ajuda a pensar em respostas específicas. A causa não é necessariamente uma falha; pode ser uma condição ou premissa ainda incerta.

## Registro de riscos

Uma equipe pode usar uma planilha, um sistema de acompanhamento ou outro repositório, desde que consiga manter informações claras e atualizadas. Um registro básico pode conter:

| Campo | O que registro | Exemplo hipotético |
|---|---|---|
| Identificação | Código e enunciado conciso do risco | R-04: o provedor pode não processar todos os lembretes no horário previsto |
| Causa | Condição que cria ou aumenta a incerteza | Limites de volume do provedor ainda não foram confirmados |
| Evento | O que talvez aconteça | O serviço pode rejeitar ou atrasar mensagens em períodos de pico |
| Consequência | Efeito possível nos objetivos | Pacientes podem não receber lembretes; a equipe pode precisar de alternativa |
| Probabilidade | Chance estimada conforme escala definida | Média, segundo a avaliação inicial da equipe |
| Impacto | Gravidade do efeito caso ocorra | Alto para a comunicação; impacto moderado no prazo se houver alternativa |
| Responsável | Pessoa que acompanha o risco e coordena as ações | Pessoa responsável pela integração |
| Resposta planejada | Ação acordada, prazo e, quando aplicável, contingência | Confirmar limites e testar volume; preparar canal alternativo se o teste falhar |

Além desses elementos, podem ser úteis a data de identificação e da última revisão, o estado, as premissas, os gatilhos, as ações concluídas e a tendência da exposição. O responsável pelo risco não precisa executar sozinho todas as ações: sua função principal é acompanhar, comunicar mudanças e coordenar a resposta combinada. Um registro não elimina incerteza; ele torna a conversa e as decisões mais consistentes. [2] [3]

## Matriz de riscos: análise e priorização

A matriz de riscos compara probabilidade e impacto para apoiar decisões de prioridade. As escalas podem ser qualitativas, quantitativas ou combinadas. Uma escala qualitativa de cinco níveis poderia usar **muito baixa, baixa, média, alta e muito alta**. Para que as classificações sejam coerentes, a equipe precisa definir o significado dos níveis no contexto: por exemplo, estimar probabilidade a partir de evidências, frequência ou intervalo de chance, e definir impacto pelos efeitos em prazo, custo, escopo, qualidade, segurança e operação.

Uma matriz didática de cinco por cinco cruza cada nível de probabilidade com cada nível de impacto. Em uma versão numérica simples, cada dimensão recebe pontuação de 1 a 5 e o produto serve como indicador de exposição para triagem. A equipe poderia definir previamente faixas de prioridade, como baixa, moderada e alta. Esse produto não é uma previsão matemática precisa: duas estimativas subjetivas podem produzir o mesmo resultado apesar de terem consequências muito diferentes. Assim, a matriz orienta a discussão, mas não substitui julgamento, critérios de aceitação ou análise detalhada. Métodos diferentes podem adotar escalas, fórmulas e limiares diferentes. [1] [3]

No exemplo da clínica, a possibilidade de mensagens atrasadas pode receber probabilidade média e impacto alto. Isso a coloca em prioridade maior que uma falha visual em uma tela administrativa com baixo efeito no atendimento. Ainda assim, uma probabilidade baixa não torna automaticamente irrelevante um evento de impacto extremo, como exposição indevida de dados. A equipe deve considerar a gravidade, obrigações aplicáveis, tolerância ao risco e possibilidade de detecção, além da posição na matriz.

Priorizar significa decidir onde concentrar atenção e recursos primeiro. A equipe pode tratar riscos de alta exposição com urgência, observar os moderados e aceitar alguns de baixa exposição, desde que a aceitação seja consciente e autorizada por quem tem responsabilidade para isso. Também pode revisar prioridades quando surgirem evidências novas, dependências mudarem ou o projeto se aproximar de uma etapa crítica. [1] [2]

## Respostas: prevenção, mitigação, transferência, aceitação e contingência

As respostas não são sinônimos, e o vocabulário pode variar entre métodos. Para este estudo, diferencio as ações da seguinte forma:

- **Prevenção (ou evitação):** altera o plano ou as condições para eliminar a causa do risco ou evitar que o evento se torne possível. No exemplo, a equipe poderia não depender do provedor externo e optar por um mecanismo já disponível e validado, se isso for viável.
- **Mitigação:** reduz a probabilidade de o evento ocorrer ou diminui seu impacto, sem necessariamente eliminá-lo. A equipe poderia testar antecipadamente o volume de mensagens e limitar envios em lotes para reduzir a chance de atraso.
- **Transferência:** desloca para outra parte uma parcela da responsabilidade ou das consequências, por meio de contrato, seguro ou serviço contratado. Isso não apaga o risco e nem transfere automaticamente toda responsabilidade. Contratar um provedor com compromisso de nível de serviço pode transferir algumas consequências financeiras, mas a equipe ainda precisa avaliar a dependência, a privacidade e a continuidade.
- **Aceitação:** reconhece o risco e decide não agir preventivamente, por exemplo porque sua exposição é tolerável ou porque o custo da resposta supera o benefício esperado. A aceitação deve registrar justificativa, autoridade, responsável e condições para reavaliação; não é ignorar o risco.
- **Plano de contingência:** define o que fazer se o risco se concretizar. Pode ser preparado junto a uma resposta preventiva ou mitigadora. Se o provedor falhar, a clínica poderia usar temporariamente um canal alternativo previamente aprovado, comunicar a equipe de atendimento e registrar quais pacientes precisam ser contatados.

Uma resposta pode combinar estratégias. Testar o serviço é mitigação; escolher uma alternativa para evitar dependência pode ser prevenção; negociar compensações contratuais pode ser transferência parcial; registrar conscientemente um risco residual pode ser aceitação; e preparar um procedimento para o caso de falha é contingência. Depois de executar uma resposta, a equipe deve reavaliar a exposição: o risco residual pode diminuir, permanecer ou dar origem a novos riscos. [1] [2] [3]

## Natureza dos riscos em software

Classificar riscos por natureza facilita a busca e a comunicação, mas não há uma única lista universal. Taxonomias variam conforme o método, a organização, o domínio e o objetivo da análise. Um risco também pode pertencer a mais de uma categoria. Em um sistema de clínica, por exemplo, uma integração é técnica e externa; se afetar dados pessoais, também envolve segurança e privacidade. [1] [4]

Categorias relevantes para projetos de software incluem:

| Categoria | Exemplos de incertezas |
|---|---|
| Requisitos e escopo | Necessidades ambíguas, mudanças frequentes ou regras de cancelamento não acordadas |
| Tecnologia e arquitetura | Desempenho insuficiente, incompatibilidade, dívida técnica ou dificuldade de integração |
| Segurança, privacidade e conformidade | Acesso indevido, exposição de dados, retenção inadequada ou controles insuficientes |
| Pessoas e organização | Indisponibilidade de competências, dependência de uma pessoa-chave ou demora em decisões |
| Estimativas e cronograma | Esforço maior que o previsto, dependências atrasadas ou pouco tempo para validação |
| Qualidade e operação | Defeitos, indisponibilidade, recuperação inadequada, observabilidade ou suporte insuficientes |
| Fornecedores e fatores externos | Mudanças de preço, indisponibilidade de serviço, alteração de contrato ou restrições externas |

Essas categorias são uma lente de análise, não uma classificação oficial única. No cenário hipotético, a incerteza sobre o serviço de mensagens pode ser registrada como risco de fornecedor e integração; caso faltem testes de carga, também há uma dimensão de qualidade e desempenho. O importante é descrever o evento e seus efeitos com precisão, evitando que um rótulo genérico esconda o que precisa ser decidido. [2] [4]

## Acompanhamento contínuo no ciclo de vida

A gestão de riscos acompanha o projeto, não acontece apenas em uma reunião inicial. Em revisões periódicas, a equipe verifica se as causas continuam presentes, se houve sinais de que o evento está mais próximo, se as respostas foram realizadas e se a probabilidade ou o impacto mudaram. Também procura riscos novos, encerra itens que deixaram de ser relevantes e converte riscos ocorridos em problemas a tratar. A NASA recomenda identificar, analisar, planejar, acompanhar, controlar e comunicar riscos de software ao longo do ciclo; o artigo do PMI também apresenta a gestão como processo iterativo. [2] [3]

No sistema hipotético, cada mudança pode alterar o mapa: selecionar outro provedor, introduzir pagamentos, aumentar o número de clínicas atendidas ou mudar a política de lembretes cria novas dependências e pode modificar impactos. A equipe pode revisar riscos em reuniões de planejamento, revisões de arquitetura, testes, análise de mudanças e preparação para implantação. Indicadores como falhas em testes, mudanças no prazo de fornecedores e incidentes de segurança servem como gatilhos para reavaliar riscos, desde que sejam interpretados no contexto.

Comunicar os riscos com clareza ajuda as pessoas envolvidas a entenderem as incertezas e a tomarem decisões. Um registro atualizado pode apoiar a priorização, mas a conversa continua necessária para explicar premissas, limites e escolhas. O objetivo não é prever tudo: é reduzir surpresas evitáveis, preparar respostas proporcionais e adaptar o projeto à medida que surgem evidências. [1] [2]

## Síntese pessoal

Ao estudar gestão de riscos, compreendi que mapear incertezas ajuda a equipe a agir antes que elas se transformem em problemas, enquanto a matriz oferece uma forma prática de comparar probabilidade e impacto. Também aprendi que uma categoria ou pontuação não decide sozinha a resposta: é preciso considerar objetivos, consequências, evidências e responsabilidades. No exemplo hipotético da clínica, identificar cedo a dependência do serviço de mensagens permite testar alternativas e planejar uma contingência sem afirmar que qualquer evento já aconteceu. Levo desta aula a ideia de que o acompanhamento contínuo transforma o registro de riscos em apoio real às decisões durante todo o projeto.

## Referências

1. International Organization for Standardization (ISO). *ISO 31000:2018 — Risk management — Guidelines*. 2. ed. Genebra: ISO, 2018. A página oficial informa que a edição foi confirmada em 2023 e permanece atual. [ISO](https://www.iso.org/standard/31000).
2. NASA. *NASA Software Engineering Handbook*, SWE-086: “Continuous Risk Management”. [Página do SWEHB, versão atual](https://swehb.nasa.gov/spaces/7150/pages/16449808/SWE-086%2B-%2BContinuous%2BRisk%2BManagement). O endereço legado indicado para a mesma seção é [pageId=35717815](https://swehb.nasa.gov/pages/viewpage.action?pageId=35717815).
3. Lavanya, N.; Malarvizhi, T. “Risk analysis and management: a vital key to effective project management”. Paper presented at PMI® Global Congress 2008—Asia Pacific, Sydney, on 3 March 2008. [Project Management Institute](https://www.pmi.org/learning/library/risk-analysis-project-management-7070).
4. Carr, Marvin; Konda, Suresh; Monarch, Ira; Walker, Clay; Ulrich, F. Carol. *Taxonomy-Based Risk Identification*. SEI Report CMU/SEI-93-TR-006. Pittsburgh: Software Engineering Institute, Carnegie Mellon University, 1993. [SEI](https://www.sei.cmu.edu/library/taxonomy-based-risk-identification/).
