# Programação Python — resumo de apoio da apostila

> Resumo feito por assistente de IA a partir da apostila **"Programação Python"** (BRISA/Softex, 60 páginas). Ainda não são anotações do estudante. Os trechos marcados com ⚠️ divergem da apostila: veja os [Pontos de Atenção](#pontos-de-atenção--pegadinhas-de-prova).

## 1. Introdução e ambiente

- Instalação pelo site python.org.
- Editores/ambientes citados: IDLE (vem com o Python), VS Code, PyCharm, Jupyter e Google Colab.
- Arquivos usam a extensão `.py`. No IDLE, **F5** executa (Run Module).

## 2. Sintaxe básica

### Variáveis e tipos

- Não se declara o tipo; ele vem do valor. O mesmo nome pode receber depois um valor de outro tipo (**tipagem dinâmica**).
- Tipos básicos: `int`, `float`, `str`, `bool`.
- Escopo **local** (dentro da função) e **global** (no módulo).

### Operadores

| Grupo | Operadores |
| :--- | :--- |
| Aritméticos | `+` `-` `*` `/` `//` `%` `**` |
| Atribuição | `=` `+=` `-=` `*=` `/=` `//=` `%=` `**=` |
| Comparação | `==` `!=` `<` `>` `<=` `>=` |
| Lógicos | `and` `or` `not` |
| Identidade | `is` `is not` |

- `/` sempre devolve `float`; `//` faz a divisão com arredondamento para baixo; `%` é o resto.
- Precedência (PEMDAS): `10 + 10 / 2` → `15.0`; `(10 + 10) / 2` → `10.0`.

## 3. Estruturas de dados

| Estrutura | Sintaxe | Mutável? | Ordem / índice | Repetidos |
| :--- | :--- | :-: | :-: | :-: |
| Lista | `[1, 2]` | Sim | Sim | Sim |
| Tupla | `(1, 2)` ou `1, 2` | Não | Sim | Sim |
| Conjunto (`set`) | `{1, 2}` / `set()` | **Sim** ⚠️ | Não | Não |
| Dicionário | `{"a": 1}` / `{}` | Sim | Por chave (mantém a ordem de inserção) | Chaves não |

- **Conjuntos:** `|` união, `&` interseção, `-` diferença; `add()`, `remove()` (erro se não existir), `discard()` (não dá erro).
- **Dicionários:** `get()`, `del`, `pop()`, `popitem()`, `keys()`, `values()`.

## 4. Laços

- `for` percorre uma sequência; `while` repete **enquanto** a condição for verdadeira.
- `range(1, 6)` gera 1, 2, 3, 4, 5 (o final não entra).
- `enumerate()` entrega índice e valor.

## 5. Funções

- `def nome(parametros):`; o `return` é opcional e, sem ele, a função devolve `None`.
- Variável criada dentro da função é local e não existe fora dela.
- Ler uma global dentro da função é permitido; para **reatribuir**, usa-se `global`.

## 6. Módulos e pacotes

- `import math`, `import math as matematica`, `from math import sqrt`.
- `from math import *` é desaconselhado por causar conflito de nomes.
- Namespaces: local, global (do módulo) e *built-in* (`len`, `type`, `abs`, `bin`).
- **pip:** `install`, `uninstall`, `install pacote==versao`, `install --upgrade`, `list`, `freeze > requirements.txt`, `install -r requirements.txt`.
- Pacotes citados: NumPy, Matplotlib, Seaborn, Requests, Django, Flask.

## 7. Exceções

```python
try:
    resultado = 10 / int("5")
except ValueError:
    print("valor inválido")
except ZeroDivisionError:
    print("divisão por zero")
else:
    print(resultado)      # só roda se não houve exceção
finally:
    print("fim")          # roda sempre
```

- `raise` lança uma exceção.
- Exemplos embutidos: `SyntaxError`, `TypeError` (`123 + "456"`), `ValueError` (`int("abc")`), `ZeroDivisionError`, `FileNotFoundError`.

## 8. Entrada e arquivos

- `input()` sempre devolve `str`; converta com `int()` ou `float()`.
- Prefira `with open(...)`, que fecha o arquivo sozinho.

| Modo | Efeito |
| :-: | :--- |
| `r` | lê (padrão); erro se não existir |
| `w` | escreve; cria ou **apaga o conteúdo** |
| `a` | acrescenta no fim; cria se não existir |
| `x` | cria; erro se já existir |
| `b` / `t` | binário / texto |
| `+` | leitura e escrita (`w+` apaga; `a+` preserva) |

- `os`: `mkdir`, `path.exists`, `listdir`, `rmdir` (só pasta vazia).
- `shutil`: `copytree`, `move`, `rmtree` (apaga a árvore inteira).
- `csv`: `reader`, `writer`, `writerow` (abrir com `newline=""`). `json`: `dump` grava, `load` lê.

## 9. Orientação a objetos

```python
class Veiculo:
    def __init__(self, marca):
        self.marca = marca

    def descrever(self):
        return f"Veículo {self.marca}"

class Carro(Veiculo):                     # herança
    def __init__(self, marca, portas):
        super().__init__(marca)
        self.portas = portas

    def descrever(self):                  # polimorfismo (sobrescrita)
        return f"Carro {self.marca}, {self.portas} portas"

print(Carro("Fiat", 4).descrever())       # Carro Fiat, 4 portas
```

- Classe é o molde; objeto é a instância; `self` é a própria instância.
- **Encapsulamento:** público (`nome`), "protegido" (`_nome`), "privado" (`__nome`).
- **Abstração:** `from abc import ABC, abstractmethod`; classe com método abstrato não pode ser instanciada.
- Também aparecem *getters* e *setters*.

## 10. Web e banco de dados

- Modelo cliente-servidor, arquitetura em 3 camadas, arquitetura da informação (organização, mapa do site, *wireframe*, foco no usuário).

| | Flask | Django |
| :--- | :--- | :--- |
| Perfil | microframework | framework completo |
| Criar | `app = Flask(__name__)` + `@app.route("/")` | `django-admin startproject nome` |
| Rodar | `flask --app app.py run` | `py manage.py runserver` (Windows) |
| Porta padrão | 5000 | 8000 |

- Arquivos do Django: `manage.py`, `__init__.py`, `settings.py`, `urls.py`, `asgi.py`, `wsgi.py`.
- Ambiente virtual: `python -m venv nome`.
- Templates no Flask: `render_template("listar_estudantes.html")`.

```python
import sqlite3

conexao = sqlite3.connect(":memory:")
cursor = conexao.cursor()
cursor.execute("CREATE TABLE IF NOT EXISTS pessoas (id INTEGER PRIMARY KEY, nome TEXT, idade INTEGER)")
cursor.execute("INSERT INTO pessoas (nome, idade) VALUES (?, ?)", ("Ana", 30))
conexao.commit()
print(cursor.execute("SELECT nome, idade FROM pessoas").fetchall())   # [('Ana', 30)]
conexao.close()
```

## Pontos de Atenção / Pegadinhas de Prova

A prova pode cobrar o texto da apostila. Saiba o que ela diz e o que o Python faz de fato.

### Conceitos com chance maior de cair

| Apostila diz ou sugere | Correto |
| :--- | :--- |
| Conjunto é **imutável** | `set` é **mutável** (`add`, `remove`); o imutável é `frozenset` |
| Conjuntos usam `{}` | `{}` sozinho cria um **dicionário** vazio; conjunto vazio é `set()` |
| `is` compara os itens das listas | `is` compara **identidade** (mesmo objeto); `==` compara conteúdo. `[1, 2] == [1, 2]` é `True`, com `is` é `False` |
| Strings usam aspas duplas | Simples e duplas são equivalentes |
| Reatribuir com outro tipo é "conversão implícita" | É tipagem dinâmica; nada é convertido |
| `_` e `__` impedem o acesso | `_` é só convenção; `__x` sofre *name mangling* e ainda é acessível como `_Classe__x` |
| Objeto é a "classe em execução" | Objeto é uma **instância** da classe |
| `__name__ == "__main__"` verifica se há uma função principal | Verifica se o arquivo foi **executado diretamente**, e não importado |

### Nomes (PEP 8)

A apostila usa exemplos como `NumerosFixos` e `Saldo_CC` para variáveis e classes em minúsculas. A convenção da PEP 8 é:

- variáveis e funções: `snake_case`;
- classes: `CapWords` (`ContaBancaria`);
- constantes: `MAIUSCULAS`.

### Outros erros e imprecisões

- **Atribuição composta (Figura 14):** os resultados 7, 5, 10, 5.0, 2.0, 0.0, 0.0 só saem porque cada operação parte do resultado da anterior.
- **`pip install sqlite3`:** desnecessário, pois `sqlite3` faz parte da biblioteca padrão.
- **SQLAlchemy** é um *toolkit* SQL com ORM, e **SQLiteStudio** é uma interface gráfica; o banco em si é o SQLite ou o MySQL.
- **Pacote não instalado:** instala-se com `pip install pacote`; `pip install --upgrade pip` só atualiza o próprio pip.
- **`raise`** é uma instrução, não uma função.
- **Exceções:** um texto dentro de uma divisão (`10 / "a"`) gera `TypeError`, não `ValueError`.
- **Aviso do Flask sobre servidor de desenvolvimento:** vale em qualquer máquina; em produção usa-se um servidor WSGI.
- **RAM** é *Random Access Memory*.

### Códigos da apostila que falham se copiados

| Onde | Problema |
| :--- | :--- |
| Figura 41 | usa variável local fora da função → `NameError` |
| Figura 82 | apaga uma pasta que já foi movida → `FileNotFoundError` |
| Figura 95 | métodos usam nomes não definidos (ex.: `nome_pessoa`) → `NameError` ao chamar |
| Figura 100 | método sem `()` imprime a referência do método, não o resultado |
| Figura 102 | acessa `_saldo_conta`, mas o atributo é `__saldo_conta` → `AttributeError` |
| Figuras 124–126 | tabela criada com a coluna `name`, inserção usa `nome` → `OperationalError` |
| Figura 130 | consulta `estudantes`, mas a tabela criada foi `pessoas` → `no such table` |

## Fontes

- Apostila "Programação Python" (BRISA/Softex), material do curso.
- [Tipos embutidos: `set` e `frozenset`](https://docs.python.org/3/library/stdtypes.html#set-types-set-frozenset)
- [`sqlite3`](https://docs.python.org/3/library/sqlite3.html)
- [`__main__`](https://docs.python.org/3/library/__main__.html)
- [Classes e *name mangling*](https://docs.python.org/3/tutorial/classes.html)
- [PEP 8](https://peps.python.org/pep-0008/)
- [Servidor de desenvolvimento do Flask](https://flask.palletsprojects.com/en/stable/server/)
- Testes locais com Python 3.14.4 (`is`/`==`, `{}`, modo `a`, exceções, *name mangling* e os casos das figuras 82, 95, 102 e 124–126).
