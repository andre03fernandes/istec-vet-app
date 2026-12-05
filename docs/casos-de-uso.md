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
