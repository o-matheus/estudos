# Resumo de apoio – Fundamentos de IA e Modelos de Linguagem

> Resumo gerado por IA a partir da apostila do curso (BRISA, 108 páginas, 14 módulos), em 17/12/2026. **Não são anotações do estudante.** Itens marcados como *complemento* não estão na apostila.

## Módulo 1 – IA generativa

- **IA tradicional** (analítica/preditiva) classifica e prevê (spam, preço). **IA generativa** aprende a distribuição dos dados e cria conteúdo novo.
- Usos: assistente de código, atendimento, dados sintéticos (LGPD/GDPR).
- **Alucinação:** informação falsa apresentada com segurança. Causas: o modelo prevê tokens, há lacunas no treino, não há verificação interna, temperatura alta, prompt vago, conversa longa. Dá para reduzir e detectar, **não eliminar**.
- Boas práticas: verificar fatos, proteger dados (nunca enviar credenciais), *Human-in-the-Loop*. LGPD: finalidade e adequação (art. 6º), segurança (art. 46).

## Módulo 2 – Tokens, probabilidade e temperatura

- Três pilares: **tokens** (palavras, pedaços, pontuação), **probabilidade** do próximo token e **temperatura**.

| Temperatura | Uso |
|---|---|
| 0,0–0,2 | precisão: código, SQL, JSON |
| 0,3–0,6 | conversa, resumo |
| 0,7–1,0 | criação |

- **Top-p:** menor grupo de tokens cuja probabilidade soma p (0,8–0,95). **Max output tokens:** teto da resposta. **Stop sequences:** encerram a geração.

## Módulo 3 – Janela de contexto

- Máximo de tokens considerados de uma vez (instruções, histórico, documentos e resposta).
- *Self-attention* tem custo **quadrático**: dobrar os tokens quadruplica a matriz.
- ***Lost in the Middle*:** o meio do contexto é menos aproveitado.
- Impactos: truncamento, perda no meio, custo e latência.
- Práticas: **RAG**; **janela deslizante** (FIFO, últimas K); **sumarização** (~70% da janela); instruções no início e repetidas no fim.

## Módulo 4 – Fluxo de inferência

Texto → **IDs** → **logits** (pontuações brutas) → **softmax** com temperatura (soma 1) → **amostragem** → palavra.

## Módulo 5 – Prompt profissional

- Quatro componentes: **Instrução** (papel e tarefa), **Contexto** (base e restrições), **Exemplos** (*few-shot*), **Formato de saída**.
- ***Chain-of-Thought*:** decompor o raciocínio em etapas.
- Boas práticas: delimitadores (Markdown ou XML), exemplos negativos e limítrofes, restrições afirmativas e fechadas.

## Módulo 6 – XML e JSON

- Tags XML separam instrução, regras e dados: menos confusão, proteção contra *prompt injection*, mais foco.
- JSON: mostrar o schema, proibir texto extra, definir o que fazer na falta de dado (`null`).
- Validar no código: sintaxe, chaves e tipos.

## Módulo 7 – Extração estruturada

Quatro pilares: ***Schema Contract*** (campos, tipos, datas AAAA-MM-DD), ***Null Handling*** (`null` no JSON, vazio no CSV), **normalização** ("10k" → 10000.00) e **saída limpa**.

## Módulo 8 – Classificação, sumarização e tradução

- **Classificação com taxonomia fechada:** o modelo só escolhe rótulos da lista.
- **Sumarização orientada a ações:** status, bloqueios, próximos passos com responsável e prazo.
- **Tradução contextualizada:** preserva jargões (*Sprint*, *Pipeline*, *Stakeholder*).

## Módulo 9 – Prática: CSV e classificação

Triagem de faturas: normaliza valores ("R$ 1.250,50" → 1250.50), deixa vazio o que falta e classifica departamento e urgência (queda de sistema = ALTA, Suporte Técnico).

## Módulo 10 – Vetores

- **Vetor:** lista ordenada de números.
- **Distância euclidiana:** linha reta; menor = mais parecido; sensível à magnitude.
- **Similaridade de cosseno:** mede o ângulo; 1 = mesma direção, 0 = 90°; ignora a magnitude; a mais usada em busca vetorial e RAG.

## Módulo 11 – Embeddings

- Texto → vetor, com valores aprendidos no treino.
- **Estáticos** (Word2Vec, 2013; GloVe, 2014): "banco" tem sempre o mesmo vetor. **Contextuais** (BERT, GPT): o vetor muda com a frase. **Sentence-BERT:** frases.
- Documento: *chunking*, *pooling* ou Doc2Vec.

## Módulo 12 – Modelos de embedding

| | text-embedding-3-small | all-MiniLM-L6-v2 | BGE (BAAI) |
|---|---|---|---|
| Acesso | API | local | local |
| Dimensões | 1536 (redutível) | 384 | 768–1024 |
| Contexto (tokens) | 8191 | 512 | até 8192 |
| Idiomas | multilíngue | melhor em inglês | multilíngue |

- Dados que não podem sair da empresa → modelo local.

## Módulo 13 – Chunking

- Motivos: limite de tokens, vetor genérico demais, custo, rastrear a fonte.
- **Tamanho fixo** com *overlap*; **semântico/estrutural**; **híbrido**.
- Passo = `chunk_size − chunk_overlap`. *Overlap* comum: 10–20%.

## Módulo 14 – Redução de dimensionalidade

| Método | Característica |
|---|---|
| **PCA** | linear, determinístico, rápido, preserva variância global |
| **t-SNE** | não linear, estocástico, preserva vizinhança local |
| **UMAP** | mais rápido que t-SNE, preserva um pouco mais a estrutura global |

Servem para **visualização**; a busca usa o vetor completo.

## Pontos de Atenção / Pegadinhas de Prova

Na prova do curso, a referência é a apostila. Os itens abaixo indicam onde ela exagera ou erra.

1. **XML não elimina *prompt injection*.** O Módulo 6 (comentário do código) diz que "impede"; delimitadores só **reduzem** o risco. A OWASP não conhece prevenção garantida.
2. **Pedir JSON no prompt não garante JSON.** *Complemento:* APIs com *Structured Outputs* impõem o schema; validar no código continua necessário.
3. **LLM não é "função determinística"** (Módulo 5). A geração é amostrada; temperatura baixa só reduz a variação.
4. **Scripts dos Módulos 7 a 9, como impressos, falham.** Usam `{{ }}` em strings comuns, o que só vira `{ }` dentro de f-string. `json.loads` dá erro (testado). Troque por `{ }` nessas strings.
5. **Cosseno vai de -1 a 1**, não só de 0 a 1.
6. **PCA não preserva as distâncias reais**: é uma projeção e perde informação.
7. ***Overlap* reduz, mas não impede**, cortes no meio de frases.
8. **Preços, limites e modelos mudam.** Os números da tabela são os da apostila e não foram reconferidos.

## Fontes consultadas

- [OWASP LLM01:2025 – Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
- [OpenAI – Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs)
- Itens 3 e 5 a 7: conhecimento geral da área, sem consulta nova. As datas e autores da apostila não foram reconferidos.
