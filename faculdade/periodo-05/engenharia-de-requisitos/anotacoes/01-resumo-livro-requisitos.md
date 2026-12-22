# Resumo de apoio – Engenharia de Requisitos (livro da disciplina)

> Resumo gerado por IA em 22/12/2026 a partir do livro da disciplina (Janaina Aparecida de Freitas, Unicesumar, 2022, 184 p.). **Não são anotações do estudante**, que ficam em [02-introducao.md](02-introducao.md). Trechos marcados como *complemento* não estão no livro. As páginas são as do livro.

## Visão geral

**Engenharia de Requisitos** é o processo de **descobrir, analisar, documentar e verificar** o que o software deve fazer e sob quais restrições (p. 21).

| Unidade | Pergunta que responde |
|---|---|
| 1. Fundamentos | O que é um requisito, quais os tipos e onde se registra? |
| 2. Processos | Quais atividades levam a bons requisitos? |
| 3. Elicitação | De onde vêm os requisitos e como coletá-los? |
| 4. Especificação | Como descrevê-los e avaliá-los? |
| 5. Gerenciamento | O que fazer quando eles mudam? |

## Unidade 1 – Fundamentos (p. 11–49)

- **Atividades do processo de software:** especificação, projeto e implementação, validação, evolução. Não existe processo ideal; cada empresa adapta o seu.
- **Domínio do problema × da solução:** requisitos respondem **o quê**; o projeto responde **como** (p. 18).
- **Stakeholders:** quem participa do projeto ou é afetado por ele. O livro os classifica em favoráveis, neutros, contrários e sabotadores.

**Níveis (p. 25)**

| Nível | Para quem | Como se escreve |
|---|---|---|
| Requisitos do usuário | quem usa ou compra | linguagem natural, tabelas e diagramas simples |
| Requisitos do sistema | equipe técnica | forma estruturada e detalhada |
| Regras de negócio | a organização | políticas e restrições do negócio |

**Tipos (p. 26–32)**

| Tipo | Ideia | Exemplo do livro |
|---|---|---|
| Funcional (RF) | o que o sistema **faz** | emitir relatório de clientes |
| Não funcional (RNF) | qualidades e restrições; como o sistema **é** | imprimir o relatório em até 5 segundos |
| De domínio (RD) | vem do negócio | comissão de 15% sobre o total líquido das vendas no mês |

- **RNF (Sommerville):** de **produto** (desempenho, usabilidade, segurança), **organizacionais** (operação, desenvolvimento, ambiente) e **externos** (reguladores, legais, éticos). Sempre que possível, devem ter **medida**.
- **Qualidade de um RF (p. 34–35):** unidade, completude, consistência, atomicidade, não ambiguidade, verificável, rastreável e escrito com verbo de ação.
- **Prioridade (p. 40):** **essencial** (sem ele o sistema não entra em operação), **importante** (entra, mas deve vir logo) e **desejável** (pode esperar). Repriorizar quando houver mudança.
- **Requisitos no ágil:** mudanças são bem-vindas, a entrega é por incrementos e os requisitos costumam virar histórias de usuário.
- **Documento de requisitos (p. 40–43):** registra o acordo entre quem pede e quem desenvolve. Estrutura: prefácio, introdução, glossário, requisitos de usuário, arquitetura, requisitos de sistema, modelos, evolução, apêndices e índice.

## Unidade 2 – Processos (p. 51–79)

- **Dois grupos (p. 54):** **especificação** (levantamento e análise, negociação, documentação, validação, verificação) e **gestão** (mudanças, versões, configuração, rastreabilidade, qualidade).
- **Sommerville:** elicitação e análise → especificação → validação, em **espiral**, não em linha reta.
- **Ciclo de levantamento e análise (p. 59):** descobrir → classificar e organizar → priorizar e negociar → documentar.
- **Por que é difícil (p. 58–59):** o usuário não sabe bem o que quer, usa os termos dele, pessoas diferentes pedem coisas diferentes, e o negócio muda.

| | Pergunta (p. 64) | Compara com |
|---|---|---|
| **Verificação** | Estamos construindo **corretamente** o sistema? | o que foi especificado |
| **Validação** | Estamos construindo o sistema **correto**? | a necessidade real do cliente |

- **Conferências na validação dos requisitos (p. 65):** validade, consistência, completude, realismo e verificabilidade.
- **Técnicas:** revisão técnica (formal ou informal), prototipação, geração de casos de teste e checklist.
- **Formas de escrever (p. 73):** linguagem natural estruturada (a adotada na disciplina), linguagem de descrição de projeto, notações gráficas (UML) e especificação matemática.
- **Ficha do requisito (p. 76–77):** código, caso de uso (UC), prioridade (PR), descrição, entrada, saída, pré e pós-condição, stakeholder.

## Unidade 3 – Elicitação (p. 81–114)

- **Fontes de informação (p. 87):** stakeholders, documentos (leis, normas, regras) e sistemas em operação (legados ou concorrentes).
- **Escopo do projeto × do cliente (p. 85):** o do projeto é maior, porque inclui entregas que o cliente não pediu, mas que são necessárias.

| Técnica | Quando usar | Cuidado |
|---|---|---|
| **Entrevista** | há pessoas disponíveis que conhecem o negócio | não induzir respostas; evitar perguntas de sim ou não |
| **Brainstorming** | buscar ideias novas em grupo | não julgar ideias; dar a todos a mesma chance de falar |
| **Questionário** | muita gente, distante, ou dados para estatística | é impessoal; fazer teste-piloto |
| **Oficina / JAD** | decidir por consenso, com facilitador | exige preparação, sessão e revisão |
| **História de usuário** | captar a necessidade em contexto ágil | é o começo de uma conversa, não o detalhe completo |

- **História:** *Como* (quem), *eu quero* (o quê), *para* (por quê).
- **INVEST:** independente, negociável, valiosa, estimável, pequena e testável.
- **Escolha da técnica:** depende do contexto, e o comum é **combinar** mais de uma.

## Unidade 4 – Especificação (p. 117–146)

- **Caso de uso:** uma funcionalidade vista pela interação entre **ator** (pessoa ou outro sistema) e sistema. São duas partes: o **diagrama** (visão geral) e a **especificação** (detalhes).
- **Nome:** verbo + substantivo ("Efetuar login").
- **Elementos (p. 126–127):** identificador, descrição, atores, pré e pós-condição, gatilho, fluxo **principal** ("caminho feliz"), fluxos **alternativos** e de **exceção**.
- **CRUD:** costuma ser agrupado em um só caso de uso, "Manter X" (p. 128).
- **3Cs da história (p. 130–131):** cartão, conversa e confirmação (critérios de aceitação).
- **Cenário de negócios (p. 137):** entender o contexto → identificar fontes → selecionar técnicas → preparar → realizar → organizar os requisitos.
- **Medição (p. 140–142):** entidade → atributos → medidas básicas → função de medição → medida derivada → modelo de análise → **indicador** → interpretação.

## Unidade 5 – Gerenciamento (p. 149–177)

- **Permanentes × voláteis (p. 154):** os primeiros vêm do núcleo do negócio e mudam devagar; os segundos mudam durante o desenvolvimento ou a operação.
- **Voláteis (p. 156):** mutáveis (o ambiente muda), emergentes (o cliente entende melhor o sistema), consequentes (surgem com o uso) e de compatibilidade (dependem de outro sistema ou processo).
- **Planejamento (p. 158):** identificação única, gestão de mudanças, políticas de rastreabilidade e ferramentas de apoio.
- **Controle de mudanças (p. 160):** analisar o problema e especificar a mudança → analisar impacto e custo → implementar, atualizando também o documento.

**Rastreabilidade (p. 163)**

| Direção | Liga o requisito a | Pergunta |
|---|---|---|
| Vertical para trás | sua origem | Quem pediu e por quê? |
| Horizontal | outros requisitos | Quais dependem dele? |
| Vertical para frente | projeto, código e testes | O que foi feito por causa dele? |

- **Matriz de rastreabilidade:** tabela com identificador, descrição, solicitante, prioridade, situação e critérios de aceitação; pode ligar também fonte, arquitetura, componente e caso de teste.
- **Rastrear com critério:** informação desatualizada é pior que não ter informação (p. 164–166).

## Revisão técnica: pontos de atenção

Na prova, a referência é o livro. Aqui estão os trechos imprecisos ou que podem confundir.

1. **O "como" aparece em dois sentidos.** Na p. 18, "como" é o **projeto**. Na p. 86, uma citação chama o RNF de "como o sistema deve fazer". Para não misturar, prefira a p. 31: RF é o que o sistema **faz**; RNF é como o sistema **é**.
2. **Verificação e validação (p. 63–64).** A p. 63 apresenta as duas juntas, e a p. 64 fala mais do software pronto que dos requisitos. A distinção segura são as duas perguntas da tabela acima. Além disso, as cinco "verificações" da p. 65 fazem parte da **validação** de requisitos.
3. **Exemplo da transportadora (p. 35–36).** O cliente pede liberação em até **15** minutos, mas o RNF01 permite **20**. Cumprir o requisito ainda violaria o pedido: é uma inconsistência. Na p. 144–145, o limite do cliente é 30, e os 20 minutos cabem nele.
4. **RNFs sem medida (p. 47 e 76).** "Vários usuários ao mesmo tempo" e "interface simples e intuitiva" contrariam a recomendação do próprio livro. *Complemento, exemplo criado:* "suportar 200 usuários simultâneos com resposta em até 2 segundos".
5. **Regra de negócio e requisito de domínio** são tratados como iguais (p. 25). *Complemento:* a regra existe mesmo sem software ("a comissão é de 15%"); o requisito é o que o sistema faz para cumpri-la ("calcular a comissão de 15%").
6. **"Rastreável" (p. 35)** é descrito como algo que se acha no sistema já funcionando. A própria Unidade 5 é mais completa: o rastro vai da origem até os testes.
7. **Pontos de história (p. 142).** O livro os usa para definir prioridade e comparar a produtividade com o mercado. *Complemento:* eles estimam **esforço relativo**, e a escala varia entre equipes, então a comparação externa não é confiável. O "x" em "pontos x tempo" também não é multiplicação: a p. 140 define a função como **razão** entre os dois.
8. **Matriz de exemplo (p. 175–176).** "Entrevistar candidatos" e "trabalho em home office" aparecem como RF, mas são tarefas e condições do **projeto**, não funções do software.
9. **Normas.** A ISO/IEC 14598 (p. 143) foi cancelada e revisada pela ISO/IEC 25040:2011, cuja edição de 2011 também já foi cancelada. O "padrão IEEE" do documento (p. 42) não é identificado; sobre a IEEE 830 e a 29148, veja o [resumo da Residência](../../../../cursos/residencia-tic-unilab/08-introducao-a-engenharia-de-requisitos/anotacoes/01-resumo-apostila-requisitos.md).
10. **Erro no exercício 2 da Unidade 3 (p. 114).** A letra "a" está repetida. O gabarito é **E**, ou seja, a **quinta** opção (I, II, III e IV), impressa como "d".

## Fontes consultadas

- FREITAS, Janaina Aparecida de. *Engenharia de Requisitos*. Maringá: Unicesumar, 2022. ISBN 978-85-459-2124-0. Leitura do texto extraído do PDF. O livro se apoia em Sommerville (2018), Pressman e Maxim (2021) e Reinehr (2020), que **não** foram consultados diretamente.
- As fontes abaixo foram consultadas pelos resumos da busca, não pelas páginas completas:
  - Verificação × validação: [NASA Software Engineering Handbook](https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695440/SWE-055+-+Requirements+Validation)
  - Rastreabilidade: [Gotel e Finkelstein, 1994](https://discovery-pp.ucl.ac.uk/749/1/2.2_rtprob.pdf) e [PUC-Rio](https://www-di.inf.puc-rio.br/~julio/Chapter%205.pdf)
  - Pontos de história: [Mike Cohn](https://www.mountaingoatsoftware.com/agile/agile-leadership/dont-compare-team-velocities)
  - Normas: [ISO/IEC 14598-1](https://genorma.com/en/standards/iso-iec-14598-1-1999) e [ISO/IEC 25040:2011](https://www.iso.org/standard/35765.html)
- Os itens 5 e 8 e o exemplo do item 4 são análise da IA, com base em conhecimento geral da área.

[← Voltar à disciplina](../README.md)
