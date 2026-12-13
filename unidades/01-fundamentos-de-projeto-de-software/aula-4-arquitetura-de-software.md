# Aula 4 — Arquitetura de Software

## O que entendi por arquitetura

Aprendi que arquitetura de software reúne decisões sobre a estrutura e o comportamento de um sistema, seus elementos, suas relações e os princípios que orientam sua construção e evolução. Ela trata de escolhas que afetam o sistema como um todo, como fronteiras entre componentes, fluxo de dados, integrações e atributos de qualidade. Um diagrama pode comunicar parte da arquitetura, mas não substitui as decisões e justificativas que o desenho representa. Arquitetura também não elimina o projeto detalhado de classes, funções e algoritmos; ela o orienta. [1, cap. 2; 2, cap. 1; 3]

Essas escolhas influenciam desempenho, segurança, disponibilidade, modificabilidade e operação. Num sistema de agendamento, por exemplo, a arquitetura precisa deixar claro qual componente é responsável pela disponibilidade e onde se garante que duas solicitações concorrentes não confirmem o mesmo horário. Se a regra existir somente na interface, dois dispositivos diferentes poderiam enviar reservas ao mesmo tempo e ambas parecerem válidas. [1, cap. 2; 2, cap. 3]

## Estilos, padrões e formas de implantação

Um **estilo arquitetônico** descreve uma família de estruturas e relações entre componentes. Um **padrão arquitetônico** apresenta uma solução recorrente para um problema em certo contexto, junto de consequências e compromissos. Os termos têm usos que se sobrepõem na literatura; por isso, considero mais importante entender a estrutura proposta e seus efeitos do que classificar cada rótulo rigidamente. [1, cap. 2, seção 2] [2, caps. 1–3] [3]

| Estilo ou padrão | Estrutura | Pode favorecer | Custos e cuidados |
|---|---|---|---|
| Camadas | Organiza responsabilidades em níveis, como apresentação, domínio e persistência | Separação de responsabilidades e compreensão de dependências | Chamadas atravessando camadas sem necessidade e dependências invertidas de forma inconsistente |
| Orientado a eventos | Componentes publicam e consomem eventos para comunicar mudanças | Desacoplamento temporal e processamento assíncrono | Rastreamento do fluxo, duplicidade, ordenação e consistência eventual |
| Microsserviços | Decompõe o sistema em serviços implantáveis e operáveis de forma independente, comunicados por interfaces | Evolução e escala independentes quando há fronteiras de domínio adequadas | Operação distribuída, observabilidade, rede, segurança e consistência mais complexas |

Essas linhas são estilos ou padrões de organização; a implantação é uma dimensão relacionada, mas diferente. Um **monólito modular** é uma unidade implantável com módulos internamente separados. **Microsserviços** são várias unidades independentes que se comunicam pela rede. **Cliente-servidor** descreve uma relação de interação em que clientes solicitam serviços a servidores; não é necessariamente uma alternativa ao estilo em camadas, pois uma aplicação cliente-servidor pode também organizar cada lado em camadas. [1, cap. 2; 2, cap. 1]

No cenário hipotético de agendamento, uma aplicação pequena poderia ser um monólito modular com módulos de agenda, clientes e notificações, mantendo implantação simples. Se a equipe precisasse escalar notificações sem escalar o restante, ou tivesse equipes e fronteiras de domínio que justificassem evolução independente, poderia avaliar extraí-las como serviço. Esse ganho viria acompanhado de chamadas de rede, monitoramento distribuído e tratamento de falhas. A escolha depende dos requisitos e da capacidade operacional, não de uma preferência por tecnologias populares. [2, cap. 2]

## Decisões arquitetônicas

Decisões arquitetônicas têm impacto amplo e orientam outras escolhas. Exemplos incluem definir limites de componentes, selecionar um mecanismo de persistência ou escolher comunicação síncrona ou por eventos. Para avaliá-las, relaciono requisitos funcionais e atributos de qualidade, restrições técnicas, experiência disponível, custo de operação, riscos e possibilidade de evolução. [1, cap. 2, seções 2–4]

Registrar uma decisão ajuda a preservar seu contexto: problema, pressupostos, alternativas consideradas, critérios, escolha e consequências. Imagine que a equipe compare uma chamada síncrona à agenda com uma fila de eventos para enviar notificações. A chamada síncrona pode ser mais simples para o primeiro desenho, mas torna a confirmação dependente da disponibilidade do serviço de notificação; a fila pode reduzir esse acoplamento, mas exige lidar com atraso, repetição e monitoramento das mensagens. A justificativa permite revisar a escolha quando os requisitos mudarem. Este é um exemplo conceitual, não uma implementação minha. [1, cap. 2, seção 2.2; 2, cap. 1]

## Síntese pessoal

Ao estudar arquitetura, compreendi que ela orienta a construção por meio de decisões estruturais e explicita compromissos entre qualidades. Estilos e padrões oferecem possibilidades recorrentes, mas não são receitas. Registrar motivos e consequências torna mais fácil comunicar a estrutura e avaliar mudanças futuras.

## Referências

1. IEEE Computer Society. H. Washizaki (ed.). *Guide to the Software Engineering Body of Knowledge (SWEBOK Guide), Version 4.0a*. IEEE Computer Society, 2025. Cap. 2, “Software Architecture”, especialmente seções 1 “Fundamental Concepts”, 2 “Architecture Description” e 3 “Software Architecture Process”. [PDF oficial](https://ieeecs-media.computer.org/media/education/swebok/swebok-v4.pdf#page=67).
2. Bass, Len; Clements, Paul; Kazman, Rick. *Software Architecture in Practice*. 4. ed. Addison-Wesley Professional, 2021. Caps. 1–3. ISBN 978-0-13-688609-9. [Página da editora Pearson](https://www.pearson.com/en-us/subject-catalog/p/software-architecture-in-practice/P200000000111/9780136886099).
3. Carnegie Mellon University, Software Engineering Institute. “Software Architecture”. [Visão geral institucional](https://www.sei.cmu.edu/software-architecture/).
