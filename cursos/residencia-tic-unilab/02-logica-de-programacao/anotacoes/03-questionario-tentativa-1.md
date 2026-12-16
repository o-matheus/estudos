# Questionário de Lógica de Programação — 1ª tentativa

- **Registrado em:** 16/12/2026, a partir dos prints tirados antes do envio.
- **Condição:** respondido com o que o estudante já sabia.
- **Correção:** análise de assistente de IA, **não é o gabarito do LMS**. As letras corretas das questões 7 e 8 vêm dela.
- **Resultado oficial (LMS):** 14/16 pontos, nota **8,75 de 10 (87,5%)**. Erros nas questões 7 e 8.
- **Tempo:** 11 min 39 s (16/12/2026, das 13:50 às 14:02).

## Respostas originais

| # | Tema | Resposta marcada | Análise |
| :-: | :--- | :--- | :-: |
| 1 | `if` falso sem `else` | a) Nada acontece, o programa continua executando | ✅ |
| 2 | Números com casas decimais | e) `float` | ✅ |
| 3 | Escopo de variável em função | d) Local, só acessível dentro da função | ✅ |
| 4 | Função recursiva | d) Chama a si mesma, direta ou indiretamente | ✅ |
| 5 | `return` | d) Retorna um valor e encerra a função | ✅ |
| 6 | Repetir enquanto a condição for verdadeira | b) `while` | ✅ |
| 7 | Repetição infinita e `break` | e) Nunca termina e `break` não pode ser usado | ❌ |
| 8 | Mutabilidade | b) Converter valores em outros tipos | ❌ |
| 9 | Dicionário | c) Pares chave-valor com acesso rápido pelas chaves | ✅ |
| 10 | Lista x tupla | e) Ambas ordenadas; lista mutável, tupla imutável | ✅ |
| 11 | Função com e sem retorno | a) Com retorno devolve um valor; sem retorno não tem valor explícito | ✅ |
| 12 | "Veículo" para "Carro" e "Moto" | e) Herança | ✅ |
| 13 | Classe x objeto | a) Classe é o modelo; objeto é a instância | ✅ |
| 14 | Escrever em arquivo | a) `write()` | ✅ |
| 15 | Modos `'a'` e `'w'` | c) `'a'` anexa; `'w'` cria ou apaga o conteúdo existente | ✅ |
| 16 | Coleção ordenada com tipos diferentes | d) `list` | ✅ |

## O que errei e por quê

### Questão 7 — `break` (correta: d)

O `break` existe justamente para sair de um laço, inclusive de um que não terminaria sozinho. Ele encerra o laço mais interno em que está. Um `while True` tem condição sempre verdadeira, e a saída é decidida dentro do bloco:

```python
contador = 0
while True:              # a condição nunca fica falsa
    contador += 1
    if contador == 3:
        break            # sai do laço aqui
print(contador)          # 3
```

A alternativa **e** acerta que o laço pode não terminar, mas erra ao dizer que o `break` não pode ser usado.

### Questão 8 — Mutabilidade (correta: c)

Converter um tipo em outro, como `int("10")`, é **conversão de tipo** (*casting*). Mutabilidade é a possibilidade de o **objeto** mudar depois de criado. A alternativa **c** é a que mais se aproxima, embora diga "valor de uma variável":

```python
lista = [1, 2]
lista[0] = 9             # list é mutável: o mesmo objeto muda

tupla = (1, 2)
# tupla[0] = 9           # TypeError: tuple é imutável

texto = "oi"
texto = "tchau"          # str é imutável: a variável passa a apontar para outro objeto
```

- **Mutáveis:** `list`, `dict`, `set`.
- **Imutáveis:** `int`, `float`, `bool`, `str`, `tuple`.

### Meu raciocínio na questão 8

Pensei que a pergunta era sobre tipagem (mudar o tipo do valor de uma variável), mas era sobre o valor mudar. São três ideias diferentes:

| Conceito | Significado | Exemplo em Python |
| :--- | :--- | :--- |
| **Tipagem dinâmica** | O mesmo nome pode passar a apontar para outro tipo | `x = 1` e depois `x = "um"` |
| **Tipagem forte** | Não mistura tipos incompatíveis por conta própria | `"1" + 1` gera `TypeError` |
| **Mutabilidade** | O próprio objeto pode ser alterado | `lista.append(2)` |

Python é **dinâmico e forte** ao mesmo tempo. ([fonte](https://wiki.python.org/moin/Why%20is%20Python%20a%20dynamic%20language%20and%20also%20a%20strongly%20typed%20language))

## Revisar

- [ ] `while True` com `break`
- [ ] Mutável x imutável x conversão de tipo
- [ ] Tipagem dinâmica x tipagem forte

## Fontes

- [Python: comando `break`](https://docs.python.org/3/reference/simple_stmts.html)
- [Python: modelo de dados (mutabilidade)](https://docs.python.org/3/reference/datamodel.html)
