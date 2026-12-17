# Questionário de Fundamentos de IA e Modelos de Linguagem — 1ª tentativa

Registro a partir da revisão oficial da tentativa no LMS BRISA. Os enunciados foram resumidos; só as respostas corretas estão transcritas.

## Resultado oficial

| Item | Valor |
| :--- | :--- |
| Data | 17/12/2026, 14:06 às 14:14 |
| Tempo | 7 min 17 s |
| Acertos | 15 de 15 |
| Nota | 10,00 de 10 (100%) |

## Respostas corretas

| # | Tema | Resposta |
| :-: | :--- | :--- |
| 1 | LGPD e IA pública | Violação: inserir dados confidenciais ou credenciais sem garantia contratual de não treinamento |
| 2 | Top-p | Mantém o núcleo de tokens até a soma acumulada atingir o limite e descarta o resto |
| 3 | Histórico em 70–80% da janela | Sumarização intermediária |
| 4 | Dupla tarefa em uma requisição | Atende dados e operações, com menos custo e latência |
| 5 | Chunking híbrido | Divide pela estrutura e depois por tamanho fixo com overlap |
| 6 | Vantagem do UMAP | Rápido em grandes volumes, equilibrando estrutura local e global |
| 7 | Projeção 2D de embeddings | Só para inspeção visual; a busca usa o vetor completo |
| 8 | Temperatura baixa | Previsível e conservador, concentra no token mais provável |
| 9 | Tags XML | Reduzem ambiguidade e mitigam prompt injection |
| 10 | Clássicos × Transformers | Vetor estático × vetor que muda com a frase |
| 11 | Documento longo sem chunking | Vetor genérico, perde granularidade |
| 12 | PCA × t-SNE | Linear, determinístico, global × não linear, estocástico, local |
| 13 | Blocos do prompt | Instrução, Contexto, Exemplos, Formato de saída |
| 14 | Lacunas: embeddings | Estáticos / Transformers |
| 15 | Lacunas: redução de dimensão | PCA / t-SNE |

## Para revisar

- Questão 8: o gabarito chama temperatura baixa de "determinística". Na prova do curso, siga o gabarito; tecnicamente, com T entre 0,1 e 0,2 ainda há sorteio, apenas muito concentrado.
