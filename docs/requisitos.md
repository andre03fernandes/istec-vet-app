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

### 3.2 UC2 Gerir urgência

| ID | Requisito | Fonte | Prior. | Critério de aceitação |
|----|-----------|-------|:------:|-----------------------|
| RF11 | O sistema deve permitir à rececionista registar a chegada de uma urgência (animal e motivo). A urgência fica *Aguarda triagem*, com a hora de chegada dada pelo relógio do sistema. | H5, S3 | Must | **Dado** o Bobi registado, **quando** a rececionista regista a urgência às 14h07 com o motivo "vómitos", **então** a urgência fica *Aguarda triagem*, com chegada às 14h07. |
| RF12 | O sistema deve permitir atribuir o nível de triagem só aos perfis enfermeiro e veterinário (a diretora é veterinária). | H6, C3, S4 | Must | **Dada** uma urgência *Aguarda triagem*, **quando** o perfil rececionista tenta atribuir o nível, **então** o sistema recusa; **quando** o enfermeiro atribui o nível 2, **então** o nível fica registado. |
| RF13 | O sistema deve aceitar só os níveis 1, 2 e 3 (D3). | H6, S4 | Must | **Quando** se tenta atribuir o nível 4 ou deixar o nível vazio, **então** o sistema recusa. |
| RF14 | O sistema deve ordenar a fila de urgências por nível (1 primeiro) e, no mesmo nível, por hora de chegada. As que aguardam triagem aparecem à parte, por hora de chegada. | H6, P2 | Must | **Dadas** U1 (nível 2, chegada 10h00), U2 (nível 1, 10h20) e U3 (nível 2, 10h10), **quando** a fila é mostrada, **então** a ordem é U2, U1, U3. |
| RF15 | O sistema deve permitir ao veterinário "atender a próxima": a primeira urgência da fila passa a *Em atendimento* com esse veterinário e sai da fila. | H7, S2 | Must | **Dada** a fila U2 (nível 1), U1 (nível 2), **quando** A escolhe "atender a próxima", **então** U2 fica *Em atendimento* com A. **Dada** a fila vazia, **então** o sistema indica que não há urgências à espera. |
| RF16 | O sistema não deve alterar a hora nem o veterinário de nenhuma consulta quando uma urgência é atendida (D1). | H7, C1 | Must | **Dado** A com uma consulta às 11h00, **quando** A começa a atender uma urgência às 10h50, **então** a consulta continua às 11h00 com A. |
| RF17 | O sistema deve assinalar como *Atrasada* cada consulta *Marcada* cuja hora de início chegue enquanto o seu veterinário tem uma urgência *Em atendimento* (D1). | H7, C1, S3 | Must | **Dados** A em atendimento desde as 10h50 e uma consulta de A às 11h00, **quando** são 11h00, **então** a agenda mostra-a como *Atrasada*; **quando** passa a *Em curso*, **então** deixa de estar assinalada. |

### 3.3 UC3 Registar consulta

| ID | Requisito | Fonte | Prior. | Critério de aceitação |
|----|-----------|-------|:------:|-----------------------|
| RF18 | O sistema deve permitir só ao veterinário da consulta iniciá-la (*Marcada → Em curso*). | H8, S2 | Must | **Dada** uma consulta de A *Marcada*, **quando** A a inicia, **então** fica *Em curso*; **quando** B a tenta iniciar, **então** o sistema recusa. |
| RF19 | O sistema deve permitir abrir uma nota clínica (motivo, observações, diagnóstico, tratamento) só para uma consulta *Em curso* ou uma urgência *Em atendimento*. A nota fica *aberta* e ligada à consulta ou urgência e ao animal. | H8 | Must | **Dada** uma consulta *Marcada*, **quando** A tenta abrir a nota, **então** o sistema recusa. **Dada** a consulta *Em curso*, **então** a nota fica aberta e associada ao Bobi. |
| RF20 | O sistema deve permitir alterar uma nota aberta só ao seu autor. | H8, C2 | Must | **Dada** uma nota aberta de A, **quando** A a altera, **então** a alteração é guardada; **quando** B a tenta alterar, **então** o sistema recusa. |
| RF21 | O sistema deve recusar fechar uma nota sem diagnóstico. Ao fechar, regista o autor e a data e hora, e a consulta ou urgência passa a *Concluída* (D5). | H8, S6 | Must | **Dada** uma nota sem diagnóstico, **quando** A a tenta fechar, **então** o sistema recusa e indica o campo. **Dada** uma nota completa, **quando** A a fecha às 10h28 de 09/03, **então** fica *fechada* com "A, 09/03 10h28" e a consulta fica *Concluída*. |
| RF22 | O sistema não deve permitir a nenhum perfil alterar ou apagar uma nota fechada. | H8, P4, S6, C2 | Must | **Dada** uma nota fechada, **quando** qualquer perfil, incluindo a diretora, a tenta alterar ou apagar, **então** o sistema recusa e indica que as correções se fazem por adenda. |
| RF23 | O sistema deve permitir a qualquer veterinário acrescentar uma adenda a uma nota fechada, com autor e data e hora registados pelo sistema. A adenda também não se altera nem se apaga. | H12, C2 | Should | **Dada** uma nota fechada de A, **quando** B escreve uma adenda às 15h12 de 09/03, **então** a adenda fica com "B, 09/03 15h12" e o texto original da nota não muda. |

### 3.4 UC4 Consultar histórico do animal

| ID | Requisito | Fonte | Prior. | Critério de aceitação |
|----|-----------|-------|:------:|-----------------------|
| RF24 | O sistema deve mostrar o histórico do animal (consultas e urgências, com data, veterinário, tipo e nota), do mais recente para o mais antigo. | H9, P3, S2 | Must | **Dado** o Bobi com uma consulta a 03/02, uma urgência a 10/05 e uma consulta a 20/09, **quando** o veterinário abre o histórico, **então** a ordem é 20/09, 10/05, 03/02. |
| RF25 | O sistema deve mostrar as alergias do animal antes de qualquer registo do histórico. Sem alergias, mostra "Alergias: não registadas". | H9, S2 | Must | **Dado** o Bobi com a alergia "penicilina", **quando** o veterinário abre o histórico, **então** "penicilina" aparece antes do primeiro registo. |
| RF26 | O sistema deve mostrar cada adenda junto da nota original, com o autor e a data de cada uma. | H9, H12, S1 | Must | **Dada** uma nota de 01/03 com uma adenda de B de 02/03, **quando** se abre o histórico, **então** aparecem o texto original e, por baixo, a adenda com "B, 02/03". |

### 3.5 UC5 Registar tutor e animal

| ID | Requisito | Fonte | Prior. | Critério de aceitação |
|----|-----------|-------|:------:|-----------------------|
| RF27 | O sistema deve registar um tutor com nome e telefone obrigatórios; o telefone tem 9 dígitos. | H3, S3 | Must | **Quando** se grava um tutor sem telefone ou com "90000", **então** o sistema recusa e indica o campo. |
| RF28 | O sistema deve registar um animal com um tutor, nome e espécie obrigatórios, e raça, data de nascimento, sexo, microchip e alergias opcionais. A data de nascimento não pode ser posterior a hoje. | H3, S3 | Must | **Dado** um tutor registado, **quando** se grava a Mia só com nome, espécie e tutor, **então** é aceite; **quando** falta o tutor, o nome ou a espécie, **então** é recusada com o campo indicado. **Dado** que hoje é 09/03/2027, **quando** se indica o nascimento a 10/03/2027, **então** é recusada. |
| RF29 | O sistema deve aceitar o microchip só com exatamente 15 dígitos. | H3 | Must | **Quando** se indica um microchip com 14 ou 16 dígitos, ou com uma letra, **então** o sistema recusa. |
| RF30 | O sistema deve recusar um microchip que já pertença a outro animal, indicando esse animal. | H3 | Must | **Dado** o Bobi com o microchip `900000000000001`, **quando** se regista a Mia com o mesmo número, **então** o sistema recusa e indica o Bobi. |
| RF31 | Ao registar uma urgência de um animal não registado, o sistema deve permitir um registo mínimo: nome e telefone do tutor, nome e espécie do animal. | H5, S3 | Must | **Dado** um animal sem registo, **quando** a rececionista regista a urgência com esses quatro dados, **então** o tutor e o animal ficam registados e a urgência fica *Aguarda triagem*. |

### 3.6 Transversal

| ID | Requisito | Fonte | Prior. | Critério de aceitação |
|----|-----------|-------|:------:|-----------------------|
| RF32 | O sistema deve pedir o perfil à entrada (rececionista, enfermeiro, veterinário, diretora) e permitir só as ações desse perfil, segundo a tabela abaixo. | H10, S1, S4 | Should | **Dado** o perfil rececionista, **quando** abre uma urgência, **então** a ação "atribuir nível" não aparece; se for pedida, o sistema recusa. |

| Ação | Rececionista | Enfermeiro | Veterinário e diretora |
|------|:---:|:---:|:---:|
| Marcar, reagendar, cancelar, marcar falta (RF01, RF08–RF10) | ● | | |
| Registar tutor, animal e chegada de urgência (RF11, RF27–RF31) | ● | | |
| Ver a agenda (RF06) | ● | ● | ● |
| Atribuir nível de triagem (RF12) | | ● | ● |
| Atender urgência, iniciar consulta, nota e adenda (RF15, RF18–RF23) | | | ● |
| Ver o histórico (RF24–RF26) | | ● | ● |

Sem autenticação real (fora do âmbito, ver [visão](visao.md#62-fora-do-âmbito)), o perfil organiza o trabalho mas não impede alguém de escolher outro perfil à entrada.

## 4. Requisitos não funcionais

A origem segue a classificação de Sommerville (sessão 5). Cada RNF tem uma métrica e mede-se nos dados de demonstração fictícios (item T02 do backlog).

| ID | Requisito | Origem | Fonte | Critério de aceitação |
|----|-----------|--------|-------|-----------------------|
| RNF01 | O sistema deve responder a uma marcação, incluindo a verificação de sobreposição, em 1 segundo ou menos em 95% dos pedidos, com 1 ano de agenda (cerca de 11 000 consultas). | Produto · eficiência | S3 (marca ao telefone) | Em 200 marcações sobre os dados de 1 ano, pelo menos 190 respondem em 1 s ou menos. |
| RNF02 | O sistema deve abrir o histórico de um animal com 100 registos em 2 segundos ou menos em 95% dos pedidos. | Produto · eficiência | S2 (abre o histórico antes de chamar o tutor) | Em 50 aberturas do histórico de um animal com 100 registos, pelo menos 48 demoram 2 s ou menos. |
| RNF03 | O sistema deve aceitar só uma de duas marcações feitas ao mesmo tempo para o mesmo veterinário e a mesma hora. | Produto · fiabilidade | P1, S3 (duas rececionistas a marcar ao mesmo tempo) | Em 100 repetições de 2 pedidos simultâneos para A às 10h00, fica exatamente 1 consulta gravada nas 100. |
| RNF04 | O sistema não deve perder nenhuma consulta, nota fechada ou adenda quando é reiniciado. | Produto · fiabilidade | S6, P4 | Com 30 consultas, 50 notas fechadas e 20 adendas, depois de reiniciar o sistema os 100 registos estão iguais. |
| RNF05 | O sistema não deve escrever o nome nem o telefone dos tutores nos registos técnicos (logs). | Externo · legislativo (RGPD) | S6 | Depois de uma sessão de teste com 20 tutores, a pesquisa dos 20 nomes e telefones nos logs dá 0 resultados. |
| RNF06 | Os dados de demonstração devem ser só fictícios: nomes inventados e telefones no intervalo 900 000 000 a 900 000 999, reservado pelo grupo para dados fictícios. | Externo · ético (risco R03) | S6 | Todos os telefones do ficheiro de demonstração estão no intervalo, e o ficheiro foi revisto no pull request por um elemento que não o escreveu. |
| RNF07 | Marcar uma consulta para um animal registado deve pedir no máximo 4 campos obrigatórios (animal, veterinário, tipo, data e hora); registar a chegada de uma urgência de um animal registado, no máximo 2 (animal, motivo). | Produto · usabilidade | S3 ("com o telefone na mão") | A contagem dos campos obrigatórios nos dois formulários dá 4 e 2, ou menos. |
| RNF08 | O sistema deve apresentar os ecrãs em português europeu, com datas no formato dd/mm/aaaa e horas no formato de 24 horas. | Organizacional · operacional | S1 a S4 | Na revisão dos ecrãs de UC1 a UC5, 100% cumprem. |

## 5. Verificação feita

- Cada requisito foi passado pela checklist da IEEE 830 (sessão 6): correto, não ambíguo, completo, consistente, classificado, verificável, modificável e rastreável.
- Procurámos as palavras vagas da sessão 5 ("rápido", "fácil", "intuitivo", "amigável", "eficiente", "robusto", "seguro", "flexível", "adequado", "sempre", "etc.", "e/ou", "se possível"). Não há nenhuma nos requisitos.
- Os 32 RF e os 8 RNF têm uma fonte e um caso de uso na [matriz](rastreabilidade.md).
