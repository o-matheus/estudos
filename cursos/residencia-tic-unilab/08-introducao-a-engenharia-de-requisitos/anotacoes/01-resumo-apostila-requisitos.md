# Resumo de apoio – Análise de Requisitos

> Resumo gerado por IA a partir da apostila "Análise de Requisitos" (BRISA/Softex, 36 páginas), com conferência em fontes externas em 17/12/2026. **Não são anotações do estudante.** Trechos marcados como *complemento* não estão na apostila.

## Introdução – ADIT

- Processo didático **Análise → Design → Implementação → Teste**, iterativo e incremental.
- **NM:** necessidades e metas do usuário.
- **Análise** (engenheiro de software): descobre os requisitos do usuário. **Design** (engenheiro de software): especifica e modela (UML), descobre requisitos de sistema. **Implementação** (programador): codifica. **Teste** (testador): validação e conformidade.
- Etapas da Engenharia de Requisitos: **elicitação, análise, especificação e validação**.

## Módulo I – Introdução

- **Requisitos:** serviços que o sistema deve fornecer e restrições à sua operação (Sommerville).
- **Usuário × sistema:** requisitos de usuário são abstratos, de alto nível; requisitos de sistema são detalhados.
- **Importância:** objetivo claro, menos retrabalho e custo, base para design, comunicação, base para testes e gestão de mudanças.
- **Ciclo de vida (7 fases):** planejamento → coleta e análise de requisitos → design e prototipagem → desenvolvimento → testes → implantação → operação e manutenção.
- **Funcionais:** o que o sistema **faz**. **Não funcionais:** restrições e qualidades (desempenho, segurança, usabilidade).
- **RNF (Sommerville):**
  - **Produto:** usabilidade, eficiência (desempenho, espaço), confiança, proteção.
  - **Organizacionais:** ambientais, operacionais, desenvolvimento.
  - **Externos:** reguladores, éticos, legais (contábeis, segurança/proteção).
- **Usabilidade:** aprendizado, eficiência, memorização, clareza e satisfação.
- A apostila destaca como imprescindíveis: **performance, segurança e confiabilidade**.
- **Desafios:** elicitação, mudanças, comunicação, ambiguidade, priorização, RNF difíceis de medir, validação/verificação, escopo.

## Módulo II – Técnicas de elicitação

| Entrevista | Apelido | Característica | Coletiva |
|---|---|---|---|
| Estruturada (fechada) | entrevista formatada | formal; questionário aplicado oralmente | não há |
| Semiestruturada | "entrevista" | formal; roteiro básico/checklist; perguntas abertas e fechadas | **JAD** (IBM, 1977) |
| Não estruturada (aberta) | "bate-papo" | informal; revela cultura e política | **grupo focal** |

- **Workshop:** reunião estruturada com **facilitador neutro**, usa *brainstorming*, termina com documento.
- **Questionário:** útil para público distante ou grande volume; frio e impessoal; favorece estatística.
- **Observação (tipos):** distanciada (só olha), participante (assume um papel), consentida (observados sabem), anônima (não sabem).

| Papel | Participa? | Observados sabem? |
|---|:-:|:-:|
| Árvore | Não | Não |
| Colega | Sim | Não |
| Observador | Não | Sim |
| Consultor | Sim | Sim |

- **Prototipagem:** implementa rapidamente um subconjunto; reduz risco e retrabalho; foco no que é menos compreendido.

## Módulo III – Ferramentas e métodos

- **Modelo de domínio:** conceitos do negócio e relações; gera o glossário; usa **diagrama de classes**. Passos ICONIX: achar conceitos → eliminar ambíguos/desnecessários → generalizar → revisar.

| Ligação UML | Ideia | Símbolo |
|---|---|---|
| Associação | vínculo simples | linha |
| Dependência | "usa" temporariamente | seta tracejada |
| Agregação | "tem um"; a parte vive sem o todo | losango **vazio** no todo |
| Composição | a parte morre com o todo | losango **preto** no todo |
| Generalização | "é um" (herança) | triângulo vazio apontando ao **pai** |

- **Casos de uso:** interação ator (pessoa **ou outro sistema**) × sistema. Documento: nome, descrição, atores, pré-condição, pós-condição, fluxo básico, alternativos e de exceção.
- **História de usuário:** *Como… eu quero… para…* (quem, o quê, por quê). Elementos: **cartão, conversa, confirmação**. Critério de aceitação: **Dado que… Quando… Então…**
- **INVEST** (Bill Wake, 2003): Independente, Negociável, Valiosa, Estimável, Pequena (*Small*), Testável.
- **Processos de negócio:** operacionais (entregam valor), gerenciais (governança e estratégia), de suporte (TI, RH). Notação **BPMN**; gestão = **BPM**.
- **Passos da modelagem:** escopo → stakeholders → fluxo → atividades e decisões → entradas/saídas → regras de negócio → validar.

## Módulo IV – Análise

- Atividades: **organizar, classificar, priorizar e negociar**. Atributos: **prioridade, complexidade, risco**.
- **Viabilidade (tabela da apostila):** consistência, completude, técnica, econômica, operacional, riscos e impactos, priorização.
- **Priorização:** critérios (impacto, urgência, viabilidade técnica, complexidade) → notas de I a V → média.
  - Essenciais 4,5–5,0 · Importantes 3,5–4,4 · Desejáveis 2,5–3,4 · Baixa 1,0–2,4.
- **Análise de impacto:** consequências de mudanças; usa a **matriz de rastreabilidade** (código, prioridade, descrição, tipo, solicitante, status, conclusão).
- **Notações de especificação:** linguagem natural, formulários estruturados, UML, notação matemática.
- **Seções do documento:** prefácio, introdução, glossário, requisitos do usuário, arquitetura, requisitos do sistema, modelos, evolução, apêndices e índice.

## Módulo V – Especificação (SRS)

- **SRS:** descreve requisitos funcionais e não funcionais; base para design, implementação, testes e acompanhamento; documento vivo.
- Padrão citado: **IEEE 830**. Template do **RUP**: introdução, descrição geral, requisitos específicos, informações de suporte.
- **Boas práticas:** linguagem simples, precisão, estrutura consistente, sem redundância, validar com stakeholders, iterar, revisar.

## Módulo VI – Validação e gerenciamento

- **Cinco conferências (Sommerville):** validade, consistência, completude, realismo, verificabilidade.
- **Técnicas:** revisões, prototipação, casos de teste.
- Defeito descoberto mais tarde custa mais para corrigir.
- **Rastreabilidade:** para frente (necessidade → código), para trás (código → requisito; evita *gold-plating*), bidirecional.
- **Ferramentas:** Jira (robusto, Sprints, bugs) e Trello (quadros e cartões, projetos simples).

## Pontos de Atenção / Pegadinhas de Prova

Na prova do curso, a referência é a apostila. Os itens abaixo indicam onde ela é imprecisa.

1. **IEEE 830 está obsoleto.** Foi substituído pela ISO/IEC/IEEE 29148 (edição de 2011, depois 2018). Se a questão perguntar o padrão citado no curso, é IEEE 830.
2. **Regras de negócio.** A apostila diz que o requisito funcional é "o que" e a regra de negócio é "como" o sistema faz. É uma simplificação: regra de negócio é uma diretriz ou restrição do **negócio**, que existe mesmo sem sistema, e pode **gerar** requisitos funcionais. Ex.: "menor de 18 anos não abre conta" é a regra; "o sistema deve bloquear o cadastro de menores" é o requisito.
3. **Tabela de papéis na observação.** O texto do "Observador" aparece dentro da linha "Colega". São quatro papéis (tabela acima).
4. **Exemplo de priorização.** A média soma a complexidade a favor, então um requisito mais difícil **sobe** de prioridade. *Complemento:* normalmente a complexidade pesa contra (inverte-se a nota). Além disso, o cadastro (4,25) cai em "Importante", e as faixas não cobrem valores como 4,45.
5. **Consistência e completude** aparecem como "viabilidade", mas são principalmente conferências de **validação** (Módulo VI).
6. **Controle de mudanças.** A seção da apostila quase só repete boas práticas de documentação. *Complemento:* o processo descrito por Sommerville é análise do problema e especificação da mudança → análise e custo → implementação.
7. **Não confundir:** agregação (losango vazio) × composição (preto); verificabilidade (dá para testar) × validade (é o que o usuário precisa); árvore (não participa, anônimo) × colega (participa, anônimo).

## Fontes consultadas

- [IEEE 830-1998 (substituído)](https://standards.ieee.org/standard/830-1998.html) e [registro da 29148](https://standards.ieee.org/ieee/29148/5289)
- [Business rules × requisitos](https://businessanalystblog.squarespace.com/blog/2015/2/17/the-thin-line-between-business-rules-requirements) e [IBM – What are business rules?](https://www.ibm.com/think/topics/business-rules)
- [Ron Jeffries – Card, Conversation, Confirmation](https://ronjeffries.com/xprog/articles/expcardconversationconfirmation) e [Bill Wake – INVEST](https://xp123.com/?p=5379)
- O processo de mudança (item 6) e o item 4 vêm de conhecimento geral da área; a busca trouxe apenas resumos secundários sobre Sommerville, sem o texto do livro.
