# Resumo de apoio – Banco de Dados com Python

> Resumo gerado por IA a partir da apostila do curso (BRISA/Softex, 52 páginas), em 17/12/2026. **Não são anotações do estudante.** Itens marcados como *complemento* não estão na apostila.

## 1. Conceitos

- **Dado** (fato sem contexto) → **informação** (dado com contexto) → **conhecimento** (interpretação que apoia decisões).
- **Banco de dados:** conjunto organizado de dados inter-relacionados. **SGBD:** software que cria, manipula e administra (MySQL, PostgreSQL, Oracle, SQL Server). **Sistema de BD:** banco + SGBD.
- **Vantagens:** organização, acesso eficiente, segurança, concorrência e transações **ACID** (atomicidade, consistência, isolamento, durabilidade).
- **Desvantagens:** complexidade, custo, limites de escala horizontal (aí entra o **NoSQL**: MongoDB, Redis, Cassandra).

## 2. Modelagem

Requisitos → **conceitual** (entidades, atributos, relacionamentos; independe de SGBD) → **lógico** (tabelas, colunas, PK e FK) → **físico** (tipos, índices, restrições, armazenamento).

### Modelo ER (Peter Chen, 1976)

| Elemento | Símbolo |
|---|---|
| Entidade | retângulo |
| Entidade fraca | retângulo duplo |
| Atributo | elipse |
| Atributo multivalorado | elipse dupla |
| Atributo derivado | elipse tracejada |
| Chave primária | nome sublinhado |
| Relacionamento | losango |
| Especialização/generalização | triângulo (**t** total, **p** parcial) |

- **Atributos:** simples × composto; monovalorado × multivalorado; derivado (calculado, ex.: idade).
- **Grau:** binário, ternário, n-ário. **Autorrelacionamento:** entidade ligada a ela mesma (supervisor).
- **Cardinalidade:** 1:1, 1:N, N:N; com mínimo e máximo, ex.: (0,1), (1,N).
- **Entidade fraca:** sem chave própria; identificada pela chave da proprietária + chave parcial.
- **ER estendido:** herança e **agregação** (relacionamento tratado como entidade).

### Modelo relacional (Codd, 1970)

- Tabela = relação; linha = **tupla**; coluna = atributo; **domínio** = valores permitidos (atômicos). A ordem das tuplas não importa.
- **Chaves:** primária, candidata, estrangeira.
- **Integridade:** de entidade, referencial, de domínio, *check*, *default*, *not null*, *unique*.

### Mapeamento ER → relacional (8 etapas)

1. Entidade → tabela.
2. Entidade fraca → PK = chave parcial + PK da proprietária.
3. **1:1** → FK em um dos lados (de preferência no de participação total).
4. **1:N** → PK do lado **1** vira FK no lado **N**.
5. **N:N** → **nova tabela**, com PK composta.
6. N-ário → nova tabela.
7. Multivalorado → colunas extras ou tabela separada.
8. Especialização → tabela única, genérica + especializadas, ou só especializadas.

### Álgebra relacional (procedural)

| Símbolo | Operação | Faz |
|:-:|---|---|
| σ | seleção | filtra **linhas** |
| π | projeção | escolhe **colunas** |
| ∪ | união | junta sem duplicar |
| ∩ | interseção | o que está nas duas |
| − | diferença | está em R e não em S |
| × | produto cartesiano | todas as combinações |
| ⋈ | junção | combina pela condição |

## 3. SQL

- Declarativa; IBM, anos 1970 (**SEQUEL**); padrão ANSI em **1986**.
- **DDL:** `CREATE`, `ALTER`, `DROP`, `RENAME`. **DML:** `SELECT`, `INSERT`, `UPDATE`, `DELETE`.
- **Transações:** `COMMIT` (confirma) e `ROLLBACK` (desfaz).

```sql
CREATE DATABASE LojaDeGames;  SHOW DATABASES;  USE LojaDeGames;

CREATE TABLE Pedidos (
  id INT AUTO_INCREMENT PRIMARY KEY,
  cliente_id INT NOT NULL,
  total DECIMAL(10,2) NOT NULL,
  status VARCHAR(50) DEFAULT 'Em Processamento',
  CONSTRAINT fk_pedidos FOREIGN KEY (cliente_id) REFERENCES Clientes(id)
);

ALTER TABLE Clientes ADD COLUMN telefone VARCHAR(15);
ALTER TABLE Pedidos MODIFY COLUMN quantidade INT;        -- muda o tipo
ALTER TABLE Produtos CHANGE COLUMN descricao detalhe TEXT; -- renomeia
ALTER TABLE Pedidos DROP COLUMN data_entrega;

SELECT departamento, AVG(salario) AS media
FROM Funcionarios
GROUP BY departamento
HAVING AVG(salario) > 5000
ORDER BY media DESC;
```

- **Tipos:** `INT`, `VARCHAR(n)` (variável), `CHAR(n)` (fixo), `DATE`, `TIME`, `DATETIME`, `DECIMAL(p,s)`, `BOOLEAN`.
- `UPDATE` e `DELETE` **sem `WHERE`** afetam a tabela inteira.
- `BETWEEN` inclui os extremos; nulos se testam com `IS NULL` / `IS NOT NULL`.
- **`WHERE` filtra linhas; `HAVING` filtra grupos.**
- **Agregadas:** `SUM`, `AVG`, `COUNT`, `MIN`, `MAX`. *Complemento:* `COUNT(*)` conta linhas; `COUNT(coluna)` ignora nulos.

## 4. Python e banco de dados

| Biblioteca | O que é |
|---|---|
| `mysql-connector-python` | driver oficial da Oracle (DB API 2.0) |
| `MySQLdb` | antiga, extensão em C, rápida |
| `PyMySQL` | driver em Python puro |
| `SQLAlchemy` | ORM, com modos *Core* e ORM; vários SGBDs |
| Django ORM | ORM do framework Django, com migrações |
| `sqlite3` | já vem com o Python |

- Fluxo: `connect()` → `cursor()` → `execute()` → `commit()` → `close()`. Resultados com `fetchall()`.
- **SQLAlchemy:** `create_engine` → classes que herdam de `Base` → `session.add()` → `session.commit()`.
- **Django:** `startproject` → configurar `settings.py` → modelos → `makemigrations` → `migrate`; `save()`, `delete()`, `objects.all()`, `objects.filter()`.

## Pontos de Atenção / Pegadinhas de Prova

Na prova do curso, a referência é a apostila. Estes pontos estão errados ou imprecisos nela.

### Conceitos e SQL

1. **Diferença na álgebra:** o exemplo subtrai relações com colunas diferentes. As duas precisam ser compatíveis: `π IDCliente (Cliente) − π Cliente (Pedido)`.
2. **`GROUP BY`:** o quadro de sintaxe mostra `ORDER BY`. O certo é `SELECT ... FROM ... GROUP BY coluna`.
3. **Total/parcial × sobreposição:** total/parcial diz se o genérico **precisa** ter subtipo. Se pode ter os dois ao mesmo tempo é outra restrição (disjunta/sobreposta).
4. **Aspas:** exemplos de `UPDATE`/`DELETE` usam aspas curvas e não fechadas. Use `'Pirapozinho'`.
5. **Exemplo de mapeamento:** `PECA_PROJETO` recebe uma PK própria, mas a regra da etapa 5 diz PK composta. Para prova, **composta**.

### Python

6. **`INSERT` com 4 colunas e 2 `%s` falha.** São necessários quatro: `VALUES (%s, %s, %s, %s)`.
7. **Parâmetros `%s` não são concatenação.** Passar os dados separados protege contra *SQL injection*.
8. **`pymysql.connector` não existe.** É `pymysql.connect(...)`.
9. **SQLAlchemy:** o construtor precisa de argumentos nomeados (`Jogo(nome=..., ...)`); `filter(id=1)` deve ser `filter_by(id=1)`.
10. **`datetime("2017","11","13")` dá `TypeError`** (testado). Use inteiros.
11. **Django:** porta do MySQL é **3306** (5432 é do PostgreSQL), host é `localhost`, o comando é `django-admin` (não `python-admin`), o campo é `data_lancamento` e a instalação é `pip install django`. O driver recomendado pela documentação é o `mysqlclient`.
12. **`pickle` não é banco NoSQL**; é serialização, e não deve ler dados não confiáveis.

## Fontes consultadas

- [Django – Databases](https://docs.djangoproject.com/en/6.0/ref/databases/) (driver recomendado)
- Item 10: testado localmente. Demais itens: conhecimento geral e leitura do código; os outros scripts não foram executados.
