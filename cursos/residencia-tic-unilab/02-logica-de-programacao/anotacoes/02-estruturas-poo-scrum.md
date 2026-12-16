# Anotações — Lógica de Programação com Python (Parte 2: Tópicos 1.5.1 a 1.7)

- **Origem:** resumo gerado por assistente de IA a partir do texto da apostila, com complementos verificados. Não são anotações de aula.
- **Limite:** as figuras (códigos e saídas) não vieram no texto. Os códigos abaixo são exemplos criados para este resumo.

---

## 1.5.1 Arrays, Matrizes, Listas e Dicionários

| Estrutura | Ideia principal | Exemplo |
| :--- | :--- | :--- |
| **Array** (módulo `array`) | Homogêneo, só valores numéricos/caracteres, tipo definido por um *type code* | `array("i", [1, 2, 3])` |
| **Matriz** (lista aninhada) | Duas dimensões: `matriz[linha][coluna]` | `[[1, 2], [3, 4]]` é 2x2 |
| **Lista** | Mutável, ordenada, heterogênea | `[1, "a", 2.5]` |
| **Dicionário** | Mutável, pares `chave: valor`, chaves únicas | `{"nome": "Ana"}` |

```python
from array import array

numeros = array("i", [1, 2, 3])

matriz = [[1, 2], [3, 4]]
print(matriz[1][0])        # 3

lista = [1, 2, 3]
lista.append(5)            # insere no final
lista.remove(2)            # apaga a PRIMEIRA ocorrência do valor 2
print(lista)               # [1, 3, 5]

pilha = [1, 2]
pilha.append(3)
print(pilha.pop())         # 3 (LIFO)

from collections import deque
fila = deque([1, 2])
fila.append(3)
print(fila.popleft())      # 1 (FIFO)
```

## 1.6 Orientação a Objetos

- **Classe:** o molde (planta-baixa).
- **Objeto:** uma instância da classe.
- **Atributo:** característica do objeto (`nome`, `idade`).
- **Método:** ação do objeto (`andar()`, `falar()`). "Parado" ou "correndo" são mais bem descritos como estados.
- **`__init__`:** inicializa o objeto recém-criado. **`self`:** o próprio objeto.
- **Herança:** a subclasse reaproveita atributos e métodos da superclasse (`super().__init__()`).
- **Polimorfismo:** a mesma chamada (`falar()`) com comportamento diferente em cada classe.
- **Encapsulamento:** controlar o acesso aos dados do objeto.

| Forma em Python | Significado |
| :--- | :--- |
| `saldo` | Público |
| `_saldo` | "Protegido": só convenção, o acesso continua possível |
| `__saldo` | "Privado": *name mangling* (vira `_NomeDaClasse__saldo`), ainda acessível |

```python
class Animal:
    def __init__(self, nome):
        self.nome = nome

    def falar(self):
        pass                      # não faz nada

class Cachorro(Animal):           # herança
    def falar(self):              # polimorfismo
        return f"{self.nome}: Au au!"

class Gato(Animal):
    def falar(self):
        return f"{self.nome}: Miau!"

for animal in (Cachorro("Rex"), Gato("Mia")):
    print(animal.falar())
```

## 1.7 Metodologia Ágil e Scrum

- **Cascata:** fases em sequência (requisitos, análise e projeto, implementação, testes, manutenção); mudar é mais difícil.
- **Ágil:** iterações curtas, entregas e *feedback* frequentes.

| Papel (apostila) | Responsabilidade |
| :--- | :--- |
| **Product Owner** | Prioridades e *Product Backlog* |
| **Scrum Master** | Facilita o processo e remove impedimentos |
| **Equipe de Desenvolvimento** | Transforma itens do backlog em incrementos funcionais |

| Evento | Para quê |
| :--- | :--- |
| **Sprint** | Ciclo que contém os demais eventos |
| **Planejamento** | Escolher o que fazer e como |
| **Daily** | Acompanhar o progresso e os bloqueios |
| **Revisão** | Mostrar o resultado e receber *feedback* (foco no **produto**) |
| **Retrospectiva** | Melhorar o jeito de trabalhar (foco no **processo**) |

---

## Pontos de Atenção / Pegadinhas de Prova

Em prova do curso, a resposta esperada pode seguir o texto da apostila. Saiba as duas versões.

| Apostila | Correção |
| :--- | :--- |
| Scrum é sigla de *Sprint, Cycle, Review, Update and Meeting* | **Não é sigla.** O nome vem da formação do rúgbi (Takeuchi e Nonaka, 1986). |
| Sprint de 2 a 4 semanas | O Guia do Scrum diz **um mês ou menos**; 1 semana é válido. |
| "Equipe de Desenvolvimento", "auto-organizada" | No guia de 2020: **Developers** e Scrum Team **autogerenciado**. |
| Daily responde: o que fiz, o que farei, obstáculos | As três perguntas **deixaram de ser prescritas** em 2020. Dura 15 minutos. |
| `pass` evita que o programa espere o usuário | `pass` é uma instrução que **não faz nada**; preenche um bloco obrigatório. |
| Protegido é delimitado por pacotes/pastas | Isso lembra Java. Em Python, `_nome` é **só convenção**. |
| "Abstrato" é um tipo de encapsulamento | Abstração é outro conceito. Classe abstrata (módulo `abc`) não pode ser instanciada enquanto tiver métodos abstratos. |
| Figura 57: encapsulamento "público" | O texto descreve `__saldo`, que é a convenção de **privado**. |
| Pilha se constrói inserindo no **início** da lista | Em Python: `append()` e `pop()` no **final**. |
| "As filas" permitem executar sem ordem, por índice | O trecho parece tratar de **listas**. Fila segue FIFO. |
| `[[Coluna 1], [Coluna 2], [Coluna 3]]` | Cada lista interna é uma **linha**: isso é uma matriz 3x1. Uma 1x3 é `[[1, 2, 3]]`. |

## Fontes consultadas

- [Guia do Scrum](https://scrumguides.org/scrum-guide.html) e [o que mudou em 2020](https://www.scrum.org/resources/blog/whats-different-2020-scrum-guide)
- [Origem do nome Scrum](https://www.scrum.org/resources/blog/scrum-whats-name)
- [Python: classes e nomes privados](https://docs.python.org/3/tutorial/classes.html)
- [Python: listas como pilhas e filas](https://docs.python.org/3/tutorial/datastructures.html)
- [Python: módulo `array`](https://docs.python.org/3/library/array.html)
