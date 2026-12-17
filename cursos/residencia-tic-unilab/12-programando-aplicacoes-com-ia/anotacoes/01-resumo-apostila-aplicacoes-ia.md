# Resumo de apoio – Programando Aplicações com IA

> Resumo gerado por IA a partir da apostila do curso (BRISA, 60 páginas), em 17/12/2026. **Não são anotações do estudante.** Itens marcados como *complemento* não estão na apostila.

## Módulo 1 – Busca clássica e busca vetorial

- **Árvore B:** O(log n), ótima para valor exato e intervalo; não entende significado.
- **Índice invertido** (Lucene, Elasticsearch): termo → lista de documentos. Stemming, lematização, sinônimos e BM25, mas continua **lexical** ("abismo semântico").
- **Embeddings** densos: textos viram vetores; *mean pooling* faz a média dos tokens.
- **Cosseno:** ângulo, de -1 a 1; distância = 1 − similaridade. **Produto interno** equivale ao cosseno em vetores normalizados e é mais rápido. **L2:** quando a magnitude importa.
- **ZRR** (*Zero Results Rate*): percentual de consultas sem resultado.

## Módulo 2 – Bancos vetoriais

- **KNN** exato custa O(N·d). **ANN** troca um pouco de *recall* por velocidade.
- **PQ:** comprime vetores (subespaços, *k-means*, *codebooks*).
- **HNSW:** grafo em camadas; busca do topo para a base, cerca de O(log n); camada 0 tem todos os nós. **m** maior = mais *recall* e mais RAM.
- **pgvector:** extensão do PostgreSQL, índices HNSW e IVFFlat.
- **Weaviate:** banco *AI-native* em Go, com LSM-Tree e Roaring Bitmaps para pré-filtro.

## Módulo 3 – Ingestão

- Pipeline: extração (*parsing*/OCR) → *chunking* → *embeddings* → carga com metadados.
- *Chunk* grande traz ruído; pequeno perde a referência. Divisão por tokens ou **semântica/estrutural**, com *overlap*.
- **Pré-filtragem:** filtra antes e pode quebrar conexões do HNSW. **Pós-filtragem:** filtra depois e pode zerar os resultados (*overfiltering*). O pgvector 0.8.0 tem ***iterative index scan***.
- **Multi-tenancy:** partições ou índices parciais por `tenant_id`.
- Estudo de caso (LGPD): `chunk_size=1000`, `overlap=150` (em **caracteres**), `all-MiniLM-L6-v2` (384 dimensões), índice HNSW com cosseno.

## Módulo 4 – Recuperação avançada

- *Embeddings* falham com códigos, siglas e IDs → **busca híbrida** (densa + lexical).
- **BM25:** frequência do termo com saturação (**k1**), normalização por tamanho (**b**) e raridade (**IDF**).
- As pontuações não são comparáveis → **RRF**: soma de `1/(k + posição)`, com **k = 60**. Usa a **posição**, não o *score*.

## Módulo 5 – RAG

- O conhecimento **paramétrico** do LLM para na data do treino; RAG adiciona memória **não paramétrica**.
- Etapas: ***Retrieve* → *Augment* → *Generate***.
- ***Lost in the Middle*:** o meio do contexto é menos aproveitado.
- ***Naive* RAG:** pergunta → busca vetorial → prompt → LLM.
- ***Query Translation*:** reescrever a pergunta usando o histórico.
- **Agentes ReAct:** escolhem a ferramenta; **Text-to-SQL** para cálculos exatos.
- **Segurança:** evitar vazamento entre *tenants* com **RBAC** dentro do *retriever*.

## Módulo 6 – Avaliação

- Testar "no olho" não escala. ***Golden Dataset*:** perguntas + documentos relevantes, para detectar regressões no CI/CD.

| Métrica | Pergunta que responde | Exemplo |
|---|---|---|
| **Precision@k** | dos k trazidos, quantos são relevantes? | 2 de 5 = 40% |
| **Recall@k** | dos relevantes existentes, quantos vieram? | 2 de 3 = 66% |
| **MRR** | em que posição vem o primeiro relevante? | (1 + 1/2 + 1/5) / 3 ≈ 0,567 |

| Métrica com LLM (*LLM-as-a-Judge*) | O que verifica |
|---|---|
| **Context Precision** | o contexto recuperado é relevante? |
| **Context Recall** | contém tudo o que é necessário? |
| **Faithfulness** | a resposta se apoia no contexto? |
| **Answer Relevance** | a resposta atende à pergunta? |

- Frameworks: **Ragas** e **TruLens**. O avaliador também erra; combinar com revisão humana.

## Módulo extra

- RAG como **API** (FastAPI, Flask, Django).
- **Databricks:** arquitetura **Lakehouse** (*data lake* + *data warehouse*).

## Pontos de Atenção / Pegadinhas de Prova

Na prova do curso, a referência é a apostila. Os itens abaixo indicam erros ou ressalvas.

1. **Similaridade ≠ distância.** O script do Módulo 1 calcula similaridade e imprime "Distância Cosseno". Similaridade maior = mais parecido; distância menor = mais parecido.
2. **Script da busca híbrida (Módulo 4) falha.** `registro.strip("[]")` chama `strip` na tupla; o correto é `registro[4].strip("[]")`.
3. **`SET LOCAL` só vale até o fim da transação.** No script do Módulo 2, um `commit` logo depois descarta `iterative_scan` e `ef_search` antes da consulta.
4. ***Iterative scan* não é controle de acesso.** Ele só busca mais candidatos; quem restringe é o filtro (`WHERE` ou *Row-Level Security*).
5. ***Temperature* 0 não garante saída idêntica** (a própria apostila ressalva, embora também diga "determinísticas").
6. **`all-MiniLM-L6-v2` trunca em 256 *word pieces*** e foi treinado em inglês. *Complemento:* para a LGPD em português, um modelo multilíngue tende a recuperar melhor, e *chunks* de 1000 caracteres podem chegar perto do limite.
7. **Não confundir:** *Precision* × *Recall*; `ef_search` (esforço da busca no índice) × *k* da métrica.

## Fontes consultadas

- [README do pgvector](https://github.com/pgvector/pgvector/blob/master/README.md) (itens 3 e 4)
- [Discussão sobre o limite de 256 do all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2/discussions/1) (item 6; fonte da comunidade, não o *model card*)
- Os itens 1 e 2 vêm da leitura do código; nenhum script foi executado.
