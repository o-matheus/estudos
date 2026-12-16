# Questionário de Programação Python — 1ª tentativa

Respostas marcadas pelo estudante, registradas antes do resultado oficial.

## Resultado oficial

| Item | Valor |
| :--- | :--- |
| Data | 16/12/2026, 14:21 às 14:34 |
| Tempo | 12 min 47 s |
| Acertos | 17 de 19 |
| Nota | 8,95 de 10 (89,47%) |

Questões erradas: **4** e **8** (confirmado pelo estudante, assim como as alternativas corretas). Veja [O que errei](#o-que-errei).

## Respostas

### 1. Qual das seguintes afirmações sobre a sintaxe básica de Python está correta?

- a. As variáveis em Python são declaradas usando a palavra-chave var.
- b. Os comentários em Python são indicados pelo símbolo //.
- c. Python usa chaves {} para delimitar blocos de código.
- d. A indentação é usada em Python para definir a estrutura e os blocos de código.

**Marquei:** d

### 2. Qual é a diferença entre parâmetros e argumentos em Python?

- a. Parâmetros os são nomes das variáveis dentro da função, enquanto argumentos são valores passados para a função.
- b. Não há diferença; os termos são usados de forma intercambiável.
- c. Parâmetros são valores passados para uma função, enquanto argumentos são nomes das variáveis dentro da função.
- d. Parâmetros são usados apenas em funções definidas pelo usuário, enquanto argumentos são usados em funções incorporadas.

**Marquei:** a

### 3. O que faz a instrução return em uma função Python?

- a. Define o nome da função.
- b. Declara uma variável.
- c. Encerra imediatamente a execução da função.
- d. Retorna um valor da função.

**Marquei:** d

### 4. O que são módulos em Python?

- a. Estruturas de controle em Python.
- b. Nomes de variáveis locais em funções.
- c. Arquivos que contêm código Python reutilizável.
- d. Funções incorporadas em Python.

**Marquei:** d

### 5. Qual é a principal diferença entre um módulo e um pacote em Python?

- a. Módulos contêm funções, enquanto pacotes contêm variáveis.
- b. Módulos são mais eficientes em termos de desempenho do que pacotes.
- c. Módulos são arquivos únicos, enquanto pacotes são diretórios que contêm módulos relacionados.
- d. Módulos são usados apenas em programas grandes, enquanto pacotes são usados em programas pequenos.

**Marquei:** c

### 6. O que é uma exceção em Python?

- a. Uma condição anormal ou erro durante a execução do programa.
- b. Um bloco de código que sempre é executado.
- c. Uma mensagem de erro.
- d. Um comportamento normal do programa.

**Marquei:** a

### 7. Como você captura e lida com uma exceção em Python usando a estrutura try...except?

- a. Coloque o código propenso a erros no bloco try e especifique como lidar com a exceção no bloco except.
- b. Use uma instrução raise para gerar uma exceção.
- c. Use uma instrução finally para encerrar o programa.
- d. Use uma instrução break para sair do bloco try.

**Marquei:** a

### 8. Qual função em Python é usada para abrir um arquivo em modo de leitura?

- a. open()
- b. write()
- c. input()
- d. read()

**Marquei:** d

### 9. Como você fecha um arquivo corretamente após ler ou escrever dados em Python?

- a. O arquivo é fechado automaticamente quando o programa termina.
- b. Use a função close() no arquivo.
- c. Use a função exit() no arquivo.
- d. Use a função end() no arquivo.

**Marquei:** b

### 10. Qual é a principal diferença entre herança simples e múltipla em Python?

- a. Na herança simples, uma classe pode herdar de apenas uma classe base, enquanto na herança múltipla, uma classe pode herdar de várias classes base.
- b. Na herança simples, uma classe pode herdar de várias classes base, enquanto na herança múltipla, uma classe pode herdar de apenas uma classe base.
- c. Herança simples é usada apenas em Python 2, enquanto herança múltipla é usada apenas em Python 3.
- d. Não há diferença entre herança simples e múltipla em Python.

**Marquei:** a

### 11. O que é polimorfismo na programação orientada a objetos?

- a. A capacidade de criar uma classe com muitos atributos diferentes.
- b. A capacidade de criar objetos a partir de uma classe.
- c. A capacidade de um objeto se comportar de maneiras diferentes com base em seu tipo ou classe.
- d. A capacidade de herdar atributos de várias classes.

**Marquei:** c

### 12. Qual é a palavra-chave usada para definir uma função em Python?

- a. funct
- b. define
- c. function
- d. def

**Marquei:** d

### 13. Qual é a função da instrução if em Python?

- a. Executar um bloco de código condicionalmente com base em uma expressão booleana.
- b. Declarar uma variável.
- c. Realizar um loop.
- d. Definir uma função.

**Marquei:** a

### 14. Qual é a função da instrução for em Python?

- a. Realizar uma iteração sobre uma sequência.
- b. Definir uma função.
- c. Executar um bloco de código condicionalmente.
- d. Declarar uma variável.

**Marquei:** a

### 15. Qual estrutura de dados em Python é uma coleção ordenada e mutável de elementos, permitindo elementos duplicados?

- a. Tupla
- b. Dicionário
- c. Lista
- d. Conjunto

**Marquei:** c

### 16. Qual estrutura de dados em Python é imutável, ou seja, não pode ser modificada após a criação?

- a. Conjunto
- b. Tupla
- c. Dicionário
- d. Lista

**Marquei:** b

### 17. Qual estrutura de dados em Python segue o princípio "último a entrar, primeiro a sair" (LIFO - Last In, First Out)?

- a. Pilha
- b. Conjunto
- c. Lista
- d. Dicionário

**Marquei:** a

### 18. Qual estrutura de loop é mais apropriada quando você sabe antecipadamente quantas vezes deseja executar o código?

- a. Loop for
- b. Loop while
- c. Loop do-while
- d. Loop infinito

**Marquei:** a

### 19. Qual é o objetivo da instrução break em Python quando usada em um loop?

- a. Encerrar o loop imediatamente, independentemente da condição.
- b. Pular para a próxima iteração do loop.
- c. Criar um loop infinito.
- d. Encerrar a execução do programa.

**Marquei:** a

## O que errei

### Questão 4 — módulos

Marquei **d** (funções incorporadas). Correto: **c**, arquivos que contêm código Python reutilizável.

- Um **módulo** é um arquivo `.py`; o nome do módulo é o nome do arquivo.
- **Funções incorporadas** (`print`, `len`, `type`) já estão disponíveis sem `import`.
- A questão 5 ajuda a lembrar: módulo é um arquivo; pacote é um diretório com módulos.

```python
import math              # math é um módulo: precisa importar
print(math.sqrt(16))     # 4.0
print(len("abc"))        # len é função incorporada: 3
```

### Questão 8 — abrir um arquivo para leitura

Marquei **d** (`read()`). Correto: **a**, `open()`.

A pergunta era sobre **abrir**. `open()` abre o arquivo e devolve um objeto de arquivo; `read()` é um método desse objeto, que **lê** o conteúdo de um arquivo já aberto.

```python
with open("dados.txt", "w") as arquivo:
    arquivo.write("oi")

with open("dados.txt", "r") as arquivo:   # abre (modo leitura)
    conteudo = arquivo.read()             # lê
print(conteudo)                           # oi
```

Ordem: `open()` → `read()` / `write()` → `close()` (o `with` fecha sozinho).

## Fontes

- [Módulos (tutorial oficial)](https://docs.python.org/3/tutorial/modules.html)
- [Entrada e saída (tutorial oficial)](https://docs.python.org/3/tutorial/inputoutput.html)
