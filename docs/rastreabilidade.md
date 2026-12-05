# Matriz de rastreabilidade

> E2 · Matriz inicial: requisito → caso de uso (sessão 5).
> As colunas "Componente" e "Caso de teste" ficam preenchidas no E3. Quando chegar o pedido de mudança, é esta matriz que diz o que rever.

## 1. Matriz

| Requisito | Descrição curta | Fonte (E1) | Caso de uso | Componente (E3) | Caso de teste (E3) |
|-----------|-----------------|------------|:-----------:|:---------------:|:------------------:|
| RF01 | Marcar consulta | H1 | UC1 | | |
| RF02 | Fim pela duração do tipo | H1 | UC1 | | |
| RF03 | Recusar sobreposição `[início, fim)` | H1 | UC1 | | |
| RF04 | Recusar fora do horário | H2 | UC1 | | |
| RF05 | Recusar no passado | H2 | UC1 | | |
| RF06 | Agenda do dia do veterinário | H4 | UC1 | | |
| RF07 | Estados permitidos da consulta | H8, H11, H13 | UC1, UC3 | | |
| RF08 | Cancelar consulta | H11 | UC1 | | |
| RF09 | Reagendar consulta | H11 | UC1 | | |
| RF10 | Marcar falta | H13 | UC1 | | |
| RF11 | Registar chegada de urgência | H5 | UC2 | | |
| RF12 | Triagem só por enfermeiro ou veterinário | H6 | UC2 | | |
| RF13 | Níveis 1, 2 e 3 | H6 | UC2 | | |
| RF14 | Fila por nível e chegada | H6 | UC2 | | |
| RF15 | Atender a próxima | H7 | UC2 | | |
| RF16 | Urgência não mexe na agenda | H7 | UC2 | | |
| RF17 | Consulta assinalada como *Atrasada* | H7 | UC2 | | |
| RF18 | Iniciar consulta | H8 | UC3 | | |
| RF19 | Abrir nota clínica | H8 | UC3 | | |
| RF20 | Só o autor altera a nota aberta | H8 | UC3 | | |
| RF21 | Fechar nota (com diagnóstico) | H8 | UC3, UC2 | | |
| RF22 | Nota fechada não se altera nem apaga | H8 | UC3 | | |
| RF23 | Adenda | H12 | UC3 | | |
| RF24 | Histórico cronológico | H9 | UC4 | | |
| RF25 | Alergias antes do histórico | H9 | UC4 | | |
| RF26 | Adenda junto da nota original | H9, H12 | UC4 | | |
| RF27 | Registar tutor | H3 | UC5 | | |
| RF28 | Registar animal | H3 | UC5 | | |
| RF29 | Microchip com 15 dígitos | H3 | UC5 | | |
| RF30 | Microchip único | H3 | UC5 | | |
| RF31 | Registo mínimo na urgência | H5 | UC5 (estende UC2) | | |
| RF32 | Ações por perfil | H10 | UC1–UC5 | | |
| RNF01 | Marcação em 1 s ou menos | S3 | UC1 | | |
| RNF02 | Histórico em 2 s ou menos | S2 | UC4 | | |
| RNF03 | Marcações simultâneas | P1 | UC1 | | |
| RNF04 | Nada se perde ao reiniciar | S6 | UC3, UC4 | | |
| RNF05 | Logs sem dados dos tutores | S6 | UC5 | | |
| RNF06 | Só dados fictícios | S6, R03 | UC5 | | |
| RNF07 | Campos obrigatórios (4 e 2) | S3 | UC1, UC2 | | |
| RNF08 | Português europeu, dd/mm/aaaa, 24 h | S1–S4 | UC1–UC5 | | |

## 2. Cobertura

| Caso de uso | RF | RNF |
|-------------|----|-----|
| UC1 Marcar consulta | RF01–RF10, RF32 | RNF01, RNF03, RNF07, RNF08 |
| UC2 Gerir urgência | RF11–RF17, RF21, RF31, RF32 | RNF07, RNF08 |
| UC3 Registar consulta | RF07, RF18–RF23, RF32 | RNF04, RNF08 |
| UC4 Consultar histórico do animal | RF24–RF26, RF32 | RNF02, RNF04, RNF08 |
| UC5 Registar tutor e animal | RF27–RF32 | RNF05, RNF06, RNF08 |

- Todos os 32 RF e 8 RNF têm um caso de uso.
- Todos os casos de uso têm requisitos.
- As histórias H1 a H13 do backlog estão todas na coluna "Fonte (E1)".
- As histórias H14 a H19 não têm requisitos nesta versão (decisão D7 em [requisitos.md](requisitos.md#2-decisões-fechadas-no-e2)).

## 3. Como usamos a matriz

- **No E3** acrescentamos, em cada linha, o componente do design e os casos de teste. Uma linha sem caso de teste é uma lacuna.
- **No pedido de mudança** procuramos o requisito alterado e a linha diz que caso de uso, componente e testes rever, antes de mexer no código.
