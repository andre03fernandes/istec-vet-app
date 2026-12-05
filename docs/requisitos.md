# Requisitos

> E2 · Requisitos funcionais (RF) e não funcionais (RNF), numerados, cada um com critério de aceitação.
> Partem das histórias do [backlog](backlog.md#4-backlog-ordenado) e respeitam o âmbito da [visão](visao.md#6-âmbito). Todos os dados são fictícios.

## 1. Como ler

- **Modelo** (sessão 5): ID, requisito ("O sistema deve…"), **fonte** (história H#, stakeholder S#, conflito C#), prioridade MoSCoW (a da história no backlog) e critério **Dado / Quando / Então**.
- **De onde vieram:** o primeiro rascunho foi pedido à IA com o método da sessão 6. O que rejeitámos ou reescrevemos, e porquê, está em [requisitos-rejeitados.md](requisitos-rejeitados.md). As interações estão no [diário de engenharia](diario-engenharia.md).
- **Casos de uso:** descritos em [casos-de-uso.md](casos-de-uso.md). A ligação requisito → caso de uso está na [matriz de rastreabilidade](rastreabilidade.md).
- **Dados dos exemplos:** veterinários A e B, animais Bobi e Mia. 09/03/2027 é uma terça-feira, 13/03 um sábado e 14/03 um domingo. A "hora atual" é a do relógio do sistema.

## 2. Decisões fechadas no E2

O E1 deixou estes pontos em aberto. Ficaram decididos assim, antes de escrever os requisitos:

| # | Ponto em aberto | Decisão | Requisitos |
|---|-----------------|---------|------------|
| D1 | Regra de encaixe das urgências (risco R08, conflito C1) | A urgência **não mexe na agenda**. O veterinário que fica livre atende a próxima da fila. As consultas dele cuja hora chega durante o atendimento ficam assinaladas como *Atrasada*. Os blocos reservados (H16) continuam *Could*. | RF15–RF17 |
| D2 | Duração das consultas | Consulta geral: 30 min. Vacinação: 20 min. | RF02 |
| D3 | Escala de triagem | 1 emergente, 2 urgente, 3 pouco urgente. O 1 é o mais grave. | RF13, RF14 |
| D4 | Consultas canceladas na agenda | Aparecem assinaladas como *Cancelada* e não contam para a sobreposição. | RF06, RF08 |
| D5 | Quando uma consulta fica concluída | Só quando a nota clínica é fechada. | RF21 |
| D6 | Horário de cada veterinário | Nesta versão todos estão disponíveis em todo o horário da clínica (H17 é *Could*). Os consultórios não são controlados (gestão de salas fora do âmbito). | RF03, RF04 |
| D7 | Que histórias passam a requisitos | H1 a H13 (as 9 *Must* e as 4 *Should* de que estas dependem). H14 a H19 ficam no backlog, sem requisitos nesta versão. | — |

## 3. Requisitos funcionais

### 3.1 UC1 Marcar consulta

| ID | Requisito | Fonte | Prior. | Critério de aceitação |
|----|-----------|-------|:------:|-----------------------|
| RF01 | O sistema deve permitir à rececionista marcar uma consulta indicando o animal, o veterinário, o tipo (geral ou vacinação) e a data e hora de início. | H1, S3 | Must | **Dado** o Bobi registado e o veterinário A livre, **quando** a rececionista marca uma consulta geral com A às 11h00 de 09/03, **então** a consulta fica *Marcada*. Sem veterinário, a marcação é recusada e o campo é indicado. |
| RF02 | O sistema deve calcular a hora de fim pela duração do tipo de consulta (D2). | H1 | Must | **Dada** uma marcação às 9h00, **quando** o tipo é vacinação, **então** o fim é 9h20; **quando** é geral, **então** o fim é 9h30. |
| RF03 | O sistema deve recusar uma consulta cujo intervalo `[início, fim)` se sobreponha a outra consulta *Marcada* ou *Em curso* do mesmo veterinário, e indicar a consulta em conflito. | H1, P1, S3 | Must | **Dado** A com uma consulta das 10h00 às 10h30: geral com A às 10h15 → recusada, com a indicação "10h00–10h30, Bobi"; vacinação com A às 10h05 → recusada; geral com A às 10h30 → aceite; geral com B às 10h00 → aceite. |
| RF04 | O sistema deve recusar consultas ao domingo, que comecem antes das 9h00 ou que acabem depois das 20h00, e explicar o motivo. | H2, S1 | Must | **Dado** o sábado 13/03: geral às 19h45 → recusada (acabaria às 20h15); geral às 19h30 → aceite (acaba às 20h00); qualquer consulta às 8h50 → recusada; qualquer consulta no domingo 14/03 → recusada. |
| RF05 | O sistema deve recusar consultas com início anterior à hora atual. | H2 | Must | **Dado** que são 11h00 de 09/03, **quando** a rececionista marca para as 10h00 de 09/03, **então** o sistema recusa. |
| RF06 | O sistema deve mostrar a agenda de um dia de um veterinário, por ordem de hora, com as consultas canceladas assinaladas (D4). | H4, S2 | Must | **Dado** A com consultas às 15h00, 9h30 e 11h00 de 09/03 e às 10h00 de 10/03, e B com uma às 10h00 de 09/03, **quando** se abre a agenda de A de 09/03, **então** aparecem só as 9h30, 11h00 e 15h00, por esta ordem. Se a das 11h00 for cancelada, aparece assinalada como *Cancelada*. |
| RF07 | O sistema deve permitir só estas mudanças de estado da consulta: *Marcada → Em curso → Concluída*, *Marcada → Cancelada* e *Marcada → Falta*. | H8, H11, H13 | Must | **Dada** uma consulta *Concluída*, **quando** alguém a tenta cancelar, **então** o sistema recusa e o estado continua *Concluída*. |
| RF08 | O sistema deve permitir à rececionista cancelar uma consulta *Marcada*. A consulta cancelada deixa de contar para a sobreposição. | H11, S3, S5 | Should | **Dada** a consulta de A das 10h00 às 10h30, cancelada, **quando** se marca outra com A às 10h00, **então** o sistema aceita. |
| RF09 | O sistema deve permitir à rececionista reagendar uma consulta *Marcada* (nova data, hora ou veterinário), com as mesmas validações de RF03 a RF05. | H11, S5 | Should | **Dadas** a consulta do Bobi com A às 10h00 e outra de A às 11h00, **quando** a rececionista a reagenda para as 11h15 com A, **então** o sistema recusa (conflito 11h00–11h30); **quando** a reagenda para as 11h30, **então** aceita e a vaga das 10h00 fica livre. |
| RF10 | O sistema deve permitir à rececionista marcar falta numa consulta *Marcada* só depois da hora de início. | H13, S1 | Should | **Dada** uma consulta *Marcada* para as 10h00, **quando** se marca falta às 9h50, **então** o sistema recusa; **quando** se marca às 10h20, **então** a consulta passa a *Falta*. |
