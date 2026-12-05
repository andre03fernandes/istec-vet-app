# Diário de engenharia

> Interações com a IA escolhidas pelo grupo: o que foi pedido, o que veio e se foi aceite, alterado ou rejeitado, e porquê.
> Não é o histórico completo. Nos sprints de construção, o enunciado pede 10 a 20 interações por sprint. No E2 ficam as do workshop de requisitos (sessão 6).

## E2 · Requisitos e casos de uso

### E2-01 · Requisitos: contexto e perguntas

| Campo | Conteúdo |
|-------|----------|
| **Ferramenta** | Claude Code |
| **Pedido** | O prompt em 6 blocos da sessão 6:<br/>• Contexto: a visão do E1 e o que fica fora do âmbito.<br/>• Stakeholders: S1 a S6.<br/>• Regras de negócio, com números: `[início, fim)`, durações, horário, microchip, estados, triagem, notas e adendas.<br/>• Tarefa: requisitos para UC1 a UC5.<br/>• Formato: ID, "O sistema deve…", RF ou RNF, fonte, critério Dado/Quando/Então.<br/>• Restrições: sem palavras vagas e RNF com métrica, mais "antes de responder, faz-me até 5 perguntas". |
| **Resposta (resumo)** | 5 perguntas:<br/>• os veterinários têm horário próprio?<br/>• a urgência mexe na agenda? há retriagem?<br/>• quem escreve adendas?<br/>• que campos são obrigatórios no tutor e no animal?<br/>• que valores usar nos RNF? |
| **Decisão** | Respondemos com as decisões do grupo:<br/>• todos os veterinários estão disponíveis no horário da clínica;<br/>• a urgência não mexe na agenda e as consultas atingidas ficam *Atrasada*;<br/>• qualquer veterinário pode escrever adendas;<br/>• o tutor tem nome e telefone obrigatórios;<br/>• o animal tem tutor, nome e espécie obrigatórios.<br/>Dissemos que a retriagem, os tutores repetidos e o que cada perfil vê ainda não estavam decididos. |
| **Porquê** | As perguntas mostraram o que o E1 deixava em aberto (risco R08). Fechámos essas decisões antes de escrever os requisitos: ficaram como D1 a D7 em [requisitos.md](requisitos.md#2-decisões-fechadas-no-e2). |

### E2-02 · Requisitos: proposta e crítica

| Campo | Conteúdo |
|-------|----------|
| **Ferramenta** | Claude Code |
| **Pedido** | As respostas às 5 perguntas, para a IA gerar os requisitos. |
| **Resposta (resumo)** | 36 RF e 11 RNF no formato pedido. Três vinham marcados como "proposta" (retriagem, tutor repetido, visibilidade por perfil). Seguiam-se 7 pontos em aberto. |
| **Decisão** | **34 aceites**, algumas fundidas (por exemplo, RF-03 e RF-04 deram o RF03). **5 reescritas.** **8 rejeitadas.** Detalhe em [requisitos-rejeitados.md](requisitos-rejeitados.md). |
| **Porquê** | As regras com números vieram certas. As falhas estavam no que o prompt não dizia: a agenda da diretora em vez da do veterinário, funções que ninguém pediu e métricas impossíveis de medir no projeto. A crítica foi proposta com apoio da IA, com a checklist da IEEE 830. Cada decisão foi revista e confirmada pelo grupo. |

### E2-03 · Casos de uso e matriz

| Campo | Conteúdo |
|-------|----------|
| **Ferramenta** | Claude Code |
| **Pedido** | Um rascunho de [casos-de-uso.md](casos-de-uso.md) (atores, diagrama e descrições no modelo da sessão 6) e de [rastreabilidade.md](rastreabilidade.md), a partir dos requisitos aceites. |
| **Resposta (resumo)** | Os rascunhos, com a sugestão de fazer o diagrama em PlantUML, a notação de casos de uso que a sessão 6 mostra. |
| **Decisão** | **Alterado.** Usámos Mermaid, com as convenções da UML num fluxograma (atores, fronteira, «extend», generalização). |
| **Porquê** | O GitHub mostra o Mermaid diretamente e é o que usamos em todos os documentos desde o E1. Confirmámos também que nenhum caso de uso caía nos seis erros frequentes da sessão 6. |
