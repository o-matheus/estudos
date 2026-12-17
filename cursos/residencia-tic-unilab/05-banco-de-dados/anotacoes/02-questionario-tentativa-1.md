# Questionário de Banco de Dados com Python — 1ª tentativa

Registro a partir da revisão oficial da tentativa no LMS BRISA. Os enunciados foram resumidos.

## Resultado oficial

| Item | Valor |
| :--- | :--- |
| Data | 17/12/2026, 14:44 às 15:01 |
| Tempo | 16 min 22 s |
| Acertos | 43 de 52 |
| Nota | 8,27 de 10 (82,69%) |

## O que errei

| # | Pergunta | Marquei | Correto | Como lembrar |
| :-: | :--- | :--- | :--- | :--- |
| 8 | Pares de clientes que compraram o mesmo produto | `FROM Compras A, Compras B WHERE` só pelo produto | `JOIN` da tabela com ela mesma e `A.ID_Cliente < B.ID_Cliente` | O `<` tira o par consigo mesmo e o par invertido |
| 10 | SQL declarativa | Como os dados são armazenados | O usuário declara **o que** quer fazer | Declarativa: o quê, não o como |
| 16 | SQLAlchemy × PyMySQL | Persistem da mesma forma | PyMySQL persiste **direto** (SQL); SQLAlchemy, **por objetos** | Driver × ORM |
| 27 | Django é para que tipo de aplicação | Banco de dados | **Web** | Django é framework web que tem ORM |
| 30 | Biblioteca que mapeia objetos para tabelas | Django | **SQLAlchemy** | Django é framework; o Django ORM também mapeia, mas não é uma "biblioteca" só de dados |
| 35 | Atributo composto no ER | Retângulo com subatributos | **Elipse** com subatributos | Atributo é sempre elipse |
| 36 | Relacionamento no ER | Elipses | **Losangos** | Retângulo = entidade, losango = relacionamento |
| 41 | Criador do modelo relacional (1970) | Richard Stallman | **Ted Codd** | Codd = relacional; Chen = ER; Stallman = software livre |
| 46 | Etapa que cria tabela por entidade | Etapa 2 | **Etapa 1** | 1 = entidade comum; 2 = entidade fraca |

## Demais respostas corretas

| # | Resposta | # | Resposta |
| :-: | :--- | :-: | :--- |
| 1 | Python | 29 | `JOIN` combina linhas de tabelas |
| 2 | "Integração com outras ferramentas" não é vantagem citada | 31 | MySQL |
| 3 | `Email VARCHAR(100) UNIQUE` | 32 | Dado sem contexto × informação com contexto |
| 4 | Chaves estrangeiras | 33 | ER é representação visual |
| 5, 28 | `WHERE` filtra resultados | 34 | Capturar requisitos de dados |
| 6 | `DROP DATABASE` exclui o banco | 37 | 2:2 não é cardinalidade |
| 7 | `ORDER BY Salario DESC LIMIT 3` | 38 | Agregação: entidade de nível superior |
| 9 | Década de 1970 | 39 | 1:N: uma se relaciona com várias |
| 11 | `CREATE DATABASE` | 40 | Modelo lógico "independente da plataforma" |
| 12 | Interagir com bancos de dados | 42 | PK identifica cada tupla |
| 13 | `pip` | 43 | Asserção I falsa, II verdadeira |
| 14 | MongoDB não é relacional | 44, 26 | FK referencia a PK de outra tabela |
| 15 | 127.0.0.1 | 45 | Domínio: valores permitidos |
| 17 | Mapeamento objeto-tabela | 47 | `DEFAULT`: valor quando nada é informado |
| 18 | PyMySQL acessa o MySQL direto | 48 | Físico: estruturas tangíveis |
| 19 | `cursor()` executa SQL e obtém resultados | 49 | Físico fiel ao lógico |
| 20 | Complexidade de implementação | 50 | Entidade vira tabela |
| 21 | Associar os números a idades | 51 | Índices aceleram consultas |
| 22 | Administrar dados corporativos | 52 | Otimização melhora o desempenho |
| 23 | Consistência, integridade e eficiência | 24 | Entidades: retângulos |
| 25 | σ seleciona tuplas | | |

## Atenção para a prova

A questão 40 dá como certo que o modelo lógico é **independente da plataforma**, mas a apostila diz que ele se adapta a um **SGBD específico** (o próprio comentário do gabarito repete isso). Na literatura, quem independe totalmente do SGBD é o **conceitual**.
