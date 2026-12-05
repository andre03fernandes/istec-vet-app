# Requisitos rejeitados

> E2 · Requisitos propostos pela IA que o grupo rejeitou ou reescreveu, com a razão.
> As razões usam as categorias do enunciado: ambíguo, não verificável, fora do âmbito ou errado.

## 1. Como os obtivemos

Seguimos o método da sessão 6:

1. **Contexto.** Demos à IA (Claude Code) o prompt em 6 blocos, com a visão, os stakeholders, as regras de negócio e o âmbito do E1.
2. **Gerar.** A IA fez primeiro 5 perguntas. Respondemos com as decisões do grupo e dissemos que três pontos ainda não estavam decididos. Depois propôs 36 RF e 11 RNF.
3. **Criticar.** Cada proposta passou pela checklist da IEEE 830 e por duas perguntas: está dentro do âmbito do E1? Algum stakeholder ou história a pede?
4. **Decidir.** Aceitar, reescrever ou rejeitar.

O prompt, as perguntas e a resposta estão resumidos no [diário de engenharia](diario-engenharia.md).

**Resultado:**
- **34 propostas aceites**, algumas fundidas com outras;
- **5 reescritas**;
- **8 rejeitadas**.

## 2. Rejeitados e reescritos

| # | Proposta da IA | Decisão | Razão | Versão final |
|---|----------------|---------|-------|--------------|
| 1 | RF-10: "mostrar à diretora clínica a agenda de um dia com as consultas de todos os veterinários" | Rejeitado | **Fora do âmbito.** É a história H18, *Could*, que não entra nesta versão. Ao mesmo tempo, a IA **não** propôs a agenda do próprio veterinário (H4), que é *Must*. Só demos pela falta ao comparar com o backlog. | Nenhuma. A agenda do veterinário entrou como RF06. |
| 2 | RF-15: "permitir que um veterinário passe uma urgência triada para «Em atendimento» … e depois para «Concluída»" | Reescrito | **Errado:** deixa o veterinário escolher qualquer urgência, o que contraria a H7 (atender primeiro os mais graves). **Ambíguo:** não diz quando a urgência passa a *Concluída*. | RF15 ("atender a próxima") e RF21 (fica concluída ao fechar a nota). |
| 3 | RF-18: "permitir que um enfermeiro ou veterinário altere o nível de uma urgência que ainda aguarda atendimento" (retriagem) | Rejeitado | **Fora do âmbito.** Nenhuma história nem stakeholder a pede, e a regra das urgências foi fechada mais simples (D1). Se a clínica a pedir, entra como história nova no backlog. | Nenhuma. |
| 4 | RF-24: "encontrar um animal pelo nome do animal, pelo nome ou telefone do tutor, ou pelo microchip", com o exemplo "telefone 912345678" | Rejeitado | **Fora do âmbito:** é a H14 (*Should*), que fica no backlog nesta versão (D7). **Errado:** o exemplo usa um telefone com formato de número móvel real, contra a regra dos dados fictícios (risco R03). | Nenhuma. Os telefones fictícios estão em RNF06. |
| 5 | RF-34: "permitir que um enfermeiro ou veterinário acrescente uma alergia à ficha do animal" | Rejeitado | **Fora do âmbito.** As alergias entram no registo do animal (H3, RF28). Alterar a ficha depois do registo não tem história. | Nenhuma. |
| 6 | RF-35: "avisar, sem bloquear, quando se regista um tutor com um telefone que já existe" | Rejeitado | **Fora do âmbito.** O tratamento de tutores repetidos não está decidido e nenhuma história o pede. A própria IA o marcou como "por decidir". | Nenhuma. |
| 7 | RF-36: tabela de visibilidade, em que "a rececionista … não [vê] o texto nem o diagnóstico das notas" | Reescrito | **Errado.** A H10 pede que cada perfil veja as **ações** que pode fazer, não que os dados fiquem escondidos. A própria IA admite que, sem autenticação, a separação não protege nada. | RF32: tabela de ações por perfil. |
| 8 | RNF-01: "≤ 1 s em 95 % dos pedidos, com 6 postos em uso e 1 ano de agenda" | Reescrito | **Fora do âmbito**, na parte dos "6 postos": o projeto não instala o sistema numa clínica com vários postos ([visão](visao.md#63-âmbito-do-projeto)). A medida com 1 ano de dados mantém-se. | RNF01 |
| 9 | RNF-03: "mostrar qualquer alteração na fila de urgências em todos os postos ≤ 5 s" | Rejeitado | **Fora do âmbito**, pela mesma razão do n.º 8. Além disso, decide a arquitetura (como se sincronizam vários postos), o que é design e não requisito. | Nenhuma. |
| 10 | RNF-05 e RNF-06: "uma rececionista com 10 min de formação marque uma consulta … em ≤ 60 s (mediana)" e a urgência em 30 s, cronometrados com 5 rececionistas | Reescrito | **Não verificável:** não temos rececionistas reais para cronometrar. O que a S3 pede ("com o telefone na mão") verifica-se contando os campos. | RNF07: no máximo 4 campos e 2 campos. |
| 11 | RNF-07: "mostrar até 5 alergias sem deslocar o ecrã, num ecrã de 1366×768, … com cor e ícone diferentes" | Rejeitado | **Errado:** é uma decisão de interface (design), não um requisito. O que importa, as alergias antes de qualquer registo, já está no RF25. | Nenhuma. |
| 12 | RNF-10: "disponível ≥ 99 % do horário de funcionamento … registo de 4 semanas" | Rejeitado | **Não verificável** no projeto: o sistema não funciona 4 semanas numa clínica real. | Nenhuma. |

## 3. O que a IA não propôs

A comparação com o backlog mostrou requisitos *Must* e *Should* que faltavam na resposta da IA e que o grupo escreveu:

| Requisito | Fonte | Falta na resposta da IA |
|-----------|-------|-------------------------|
| RF06 | H4 | A agenda do dia do veterinário (n.º 1). |
| RF09 | H11 | Reagendar uma consulta. |
| RF10 | H13 | Marcar falta só depois da hora de início. |
| RF18 | H8 | Iniciar a consulta. Sem isto, a nota do RF19 nunca pode ser aberta. |
| RF31 | H5 | O registo mínimo quando chega uma urgência de um animal sem registo. A IA assumiu que se fazia o UC5 completo antes. |
| RNF06 | S6, R03 | Os dados de demonstração só fictícios. |

## 4. O que aprendemos

- **A IA respeita as regras que estão no prompt.** As regras com números (durações, `[início, fim)`, 15 dígitos, níveis 1 a 3) vieram corretas.
- **A IA falha no que não está escrito.**
  - Trocou a agenda do veterinário pela da diretora, porque o prompt dizia que a S1 "quer ver a agenda de todos".
  - Propôs funções que ninguém pediu (retriagem, aviso de tutor repetido).
  - Pôs métricas que não conseguimos medir (rececionistas cronometradas, 99% de disponibilidade).
- **O critério que mais rejeitou foi "algum stakeholder ou história pede isto?".** Por isso a coluna Fonte de [requisitos.md](requisitos.md) é obrigatória.
