# Questionário de Programando Aplicações com IA — 1ª tentativa

Registro a partir da revisão oficial da tentativa no LMS BRISA. Os enunciados foram resumidos.

## Resultado oficial

| Item | Valor |
| :--- | :--- |
| Data | 17/12/2026, 14:21 às 14:27 |
| Tempo | 5 min 41 s |
| Acertos | 6 de 7 |
| Nota | 8,57 de 10 (85,71%) |

## Respostas corretas

| # | Tema | Resposta |
| :-: | :--- | :--- |
| 1 | Aumentar `m` no HNSW | Mais arestas por vértice, mais precisão e *recall*, muito mais RAM |
| 2 | *Overlap* no chunking | Não deixar termos da fronteira desconectados do contexto |
| 3 | ROI da busca vetorial | ZRR: percentual de consultas sem nenhum resultado |
| 4 | ANN × KNN exato | Perde um pouco de *recall* em troca de muita velocidade |
| 5 | Por que RRF | Os *scores* não são comparáveis; usa a posição nos rankings |
| 6 | MRR com 4 consultas | **Aproximadamente 0,44** (errei: marquei 0,33) |
| 7 | Limitação do índice invertido | Continua lexical (abismo semântico) |

## O que errei

**Questão 6.** Primeiro relevante nas posições 1, 4 e 2; a consulta 4 não recuperou nenhum.

| Consulta | Posição | Valor (1/posição) |
| :-: | :-: | :-: |
| 1 | 1ª | 1 |
| 2 | 4ª | 0,25 |
| 3 | 2ª | 0,5 |
| 4 | nenhuma | 0 |

MRR = (1 + 0,25 + 0,5 + 0) / 4 = 1,75 / 4 = **0,4375**

A consulta sem resultado vale zero, mas **continua contando no divisor**.
