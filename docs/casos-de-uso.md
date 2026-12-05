# Casos de uso

> E2 · Diagrama de casos de uso e descrição dos 5 casos de uso a implementar.
> Os casos de uso são os propostos no [backlog](backlog.md#8-candidatos-aos-3-a-5-casos-de-uso-a-implementar) do E1 e cobrem as três dificuldades do domínio: agenda por veterinário (UC1), urgências (UC2) e histórico (UC3 e UC4). O UC5 é pré-condição dos outros.
> Os requisitos estão em [requisitos.md](requisitos.md). A ligação requisito → caso de uso está na [rastreabilidade](rastreabilidade.md).

## 1. Atores

Os atores são papéis, não pessoas (sessão 6). Saem dos stakeholders que usam o sistema ([stakeholders.md](stakeholders.md#1-identificação)).

| Ator | Stakeholder | Casos de uso |
|------|-------------|--------------|
| **Rececionista** | S3 | UC1, UC2 (regista a chegada), UC5 |
| **Enfermeiro** | S4 | UC2 (faz a triagem), UC4 |
| **Veterinário** | S2 | UC1 (recebe a agenda do dia), UC2 (atende), UC3, UC4 |
| **Diretora clínica** | S1 | É uma especialização do Veterinário: também dá consultas e faz tudo o que ele faz. |

O **tutor** (S5) não é ator: pede a consulta por telefone ou ao balcão, e quem interage com o sistema é a rececionista. Não há sistemas externos nesta versão ([visão](visao.md#62-fora-do-âmbito)).

## 2. Diagrama

O Mermaid, que usamos em todos os documentos, não tem um diagrama de casos de uso próprio. Seguimos as convenções da UML com um fluxograma:

- os atores ficam fora da fronteira do sistema;
- os casos de uso ficam dentro da fronteira;
- a linha simples é uma associação;
- a seta tracejada é o «extend», do caso que estende para o caso base;
- a seta cheia é a generalização, do filho para o pai.

```mermaid
flowchart LR
    REC["«ator»<br/>Rececionista"]
    ENF["«ator»<br/>Enfermeiro"]
    VET["«ator»<br/>Veterinário"]
    DIR["«ator»<br/>Diretora clínica"]

    subgraph SIS["istec-vet-app"]
        UC1(["UC1 Marcar consulta"])
        UC2(["UC2 Gerir urgência"])
        UC3(["UC3 Registar consulta"])
        UC4(["UC4 Consultar histórico do animal"])
        UC5(["UC5 Registar tutor e animal"])
    end

    REC --- UC1
    REC --- UC2
    REC --- UC5
    ENF --- UC2
    ENF --- UC4
    VET --- UC1
    VET --- UC2
    VET --- UC3
    VET --- UC4
    DIR -->|generalização| VET
    UC5 -.->|"«extend»<br/>animal não registado"| UC2
```

Só há uma relação entre casos de uso, porque só esta tem sentido. Quando chega uma urgência de um animal sem registo, o registo mínimo (UC5) entra no UC2, no ponto de extensão "animal não registado". Não usámos «include»: nenhum comportamento se repete em mais do que um caso de uso.

## 3. Descrições

### UC1 · Marcar consulta

| Campo | Conteúdo |
|-------|----------|
| **Objetivo** | Marcar uma consulta numa hora em que o veterinário está livre, sem sobreposições. |
| **Atores** | Principal: Rececionista. Secundário: Veterinário (recebe a agenda do dia). |
| **Pré-condições** | Perfil rececionista. O animal está registado (UC5). |
| **Fluxo principal** | 1. A rececionista abre a agenda do dia do veterinário (RF06).<br/>2. Indica o animal, o veterinário, o tipo e a data e hora de início (RF01).<br/>3. O sistema calcula a hora de fim pela duração do tipo (RF02).<br/>4. O sistema verifica o horário da clínica, se a hora já passou e se há sobreposição (RF03–RF05).<br/>5. O sistema regista a consulta como *Marcada* e mostra-a na agenda. |
| **Fluxos alternativos** | 4a. Há sobreposição: o sistema recusa e indica a consulta em conflito; volta ao passo 2.<br/>4b. Fora do horário ou no passado: o sistema recusa e explica porquê; volta ao passo 2.<br/>2a. Reagendar: a rececionista escolhe uma consulta *Marcada* e indica a nova data, hora ou veterinário; segue no passo 3 (RF09).<br/>2b. Cancelar: a consulta passa a *Cancelada*, fica assinalada na agenda e liberta a vaga (RF08).<br/>2c. Falta: depois da hora de início, a consulta passa a *Falta* (RF10). |
| **Pós-condições** | A consulta está *Marcada*, dentro do horário e sem sobreposição com outra do mesmo veterinário. |
| **Requisitos** | RF01–RF10, RF32 · RNF01, RNF03, RNF07, RNF08 |

### UC2 · Gerir urgência

| Campo | Conteúdo |
|-------|----------|
| **Objetivo** | Atender primeiro os casos mais graves, sem desorganizar a agenda. |
| **Atores** | Rececionista (regista a chegada), Enfermeiro ou Veterinário (triagem), Veterinário (atende). |
| **Pré-condições** | O animal está registado, ou é registado no momento (extensão do UC5). |
| **Ponto de extensão** | "Animal não registado", no passo 1. |
| **Fluxo principal** | 1. A rececionista regista a chegada, com o animal e o motivo. O sistema guarda a hora e o estado *Aguarda triagem* (RF11).<br/>2. O enfermeiro atribui o nível de triagem, de 1 a 3 (RF12, RF13).<br/>3. O sistema coloca a urgência na fila, por nível e hora de chegada (RF14).<br/>4. Um veterinário livre escolhe "atender a próxima". A primeira da fila passa a *Em atendimento* com ele (RF15).<br/>5. O veterinário regista a nota da urgência (como no UC3). Quando a fecha, a urgência fica *Concluída* (RF21). |
| **Fluxos alternativos** | 1a. O animal não está registado: o UC5 estende com o registo mínimo (RF31) e o fluxo continua no passo 1.<br/>2a. O perfil rececionista tenta atribuir o nível: o sistema recusa (RF12).<br/>4a. A fila está vazia: o sistema indica que não há urgências à espera (RF15).<br/>4b. Chega a hora de uma consulta *Marcada* do veterinário durante o atendimento: a consulta fica assinalada como *Atrasada*. Nenhuma consulta muda de hora nem de veterinário (RF16, RF17). |
| **Pós-condições** | A urgência está *Em atendimento* ou *Concluída*, com o veterinário que a atendeu. A agenda não foi alterada. |
| **Requisitos** | RF11–RF17, RF21, RF31, RF32 · RNF07, RNF08 |

### UC3 · Registar consulta

| Campo | Conteúdo |
|-------|----------|
| **Objetivo** | Deixar no histórico do animal o registo clínico da consulta, sem que possa ser apagado. |
| **Atores** | Veterinário. |
| **Pré-condições** | Uma consulta *Marcada* com este veterinário. |
| **Fluxo principal** | 1. O veterinário inicia a consulta, que passa a *Em curso* (RF18).<br/>2. Abre a nota e regista o motivo, as observações, o diagnóstico e o tratamento. A nota fica *aberta* (RF19).<br/>3. Enquanto está aberta, só ele a pode alterar (RF20).<br/>4. Fecha a nota. O sistema verifica o diagnóstico e regista o autor e a data e hora (RF21).<br/>5. A nota fica *fechada* e a consulta fica *Concluída*. |
| **Fluxos alternativos** | 1a. Outro veterinário tenta iniciar a consulta: o sistema recusa (RF18).<br/>3a. Outro veterinário tenta alterar a nota aberta: o sistema recusa (RF20).<br/>4a. Falta o diagnóstico: o sistema recusa e indica o campo; volta ao passo 3.<br/>5a. Mais tarde, é preciso corrigir: a nota fechada não se altera (RF22); qualquer veterinário acrescenta uma adenda, e o texto original fica igual (RF23). |
| **Pós-condições** | A nota está fechada, com autor e data, e não pode ser alterada nem apagada. A consulta está *Concluída*. |
| **Requisitos** | RF07, RF18–RF23, RF32 · RNF04, RNF08 |

### UC4 · Consultar histórico do animal

| Campo | Conteúdo |
|-------|----------|
| **Objetivo** | Decidir o tratamento com toda a informação do animal, com as alergias à vista. |
| **Atores** | Veterinário, Enfermeiro. |
| **Pré-condições** | O animal está registado. |
| **Fluxo principal** | 1. O utilizador escolhe o animal.<br/>2. O sistema mostra as alergias, antes de qualquer registo (RF25).<br/>3. Mostra as consultas e urgências, da mais recente para a mais antiga, com data, veterinário, tipo e nota (RF24).<br/>4. Mostra cada adenda por baixo da nota original (RF26). |
| **Fluxos alternativos** | 2a. O animal não tem alergias registadas: o sistema mostra "Alergias: não registadas" (RF25).<br/>1a. O perfil é rececionista: a ação não está disponível (RF32). |
| **Pós-condições** | Nada muda: o caso de uso é só de leitura. |
| **Requisitos** | RF24–RF26, RF32 · RNF02, RNF04, RNF08 |

### UC5 · Registar tutor e animal

| Campo | Conteúdo |
|-------|----------|
| **Objetivo** | Ter o tutor e o animal registados, para poder marcar consultas e registar urgências. |
| **Atores** | Rececionista. |
| **Pré-condições** | Perfil rececionista. |
| **Fluxo principal** | 1. A rececionista regista o tutor, com nome e telefone (RF27).<br/>2. Regista o animal, com nome, espécie e os dados opcionais (RF28).<br/>3. Se indicar um microchip, o sistema verifica que tem 15 dígitos e que não pertence a outro animal (RF29, RF30).<br/>4. O animal fica associado ao tutor. |
| **Fluxos alternativos** | 1a. O tutor já está registado: a rececionista escolhe-o e segue para o passo 2.<br/>2a. Falta um campo obrigatório: o sistema recusa e indica o campo.<br/>3a. O microchip é inválido ou já existe: o sistema recusa e, se existir, indica o animal que o tem. |
| **Como extensão do UC2** | No ponto "animal não registado", só se pede o registo mínimo: nome e telefone do tutor, nome e espécie do animal (RF31). |
| **Pós-condições** | O animal está registado, com um tutor. |
| **Requisitos** | RF27–RF32 · RNF05, RNF06, RNF08 |

## 4. Verificação feita

Confrontámos o modelo com os seis erros frequentes da sessão 6:

- **Nenhum caso de uso é só um passo.** Por exemplo, "verificar sobreposição" é o passo 4 do UC1, e não um caso de uso.
- **Todos os nomes têm verbo e objeto.**
- **Não há um caso de uso por operação de base de dados.**
- **Os atores são papéis.**
- **O diagrama não mostra a ordem dos passos.** A ordem está nas descrições.
- **As descrições não falam de botões nem de ecrãs.**

Cada caso de uso entrega algo de valor a um ator e tem uma pós-condição que diz quando terminou com sucesso.
