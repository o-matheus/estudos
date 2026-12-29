# Metodologias Ágeis

> Manifesto Ágil, Scrum e Kanban: resumo de apoio, fontes e minhas anotações de estudo.

"Metodologias ágeis" é o nome popular. As fontes usam termos diferentes: o Manifesto traz **valores e princípios**, o Scrum se define como **framework** e o Kanban como **estratégia**.

## Manifesto Ágil

Escrito em 2001, em Snowbird (Utah), por 17 pessoas. Segundo o artigo da Atlassian, a frustração era com o foco excessivo em planejar e documentar, e a ideia era achar um denominador comum entre Scrum, Programação Extrema (XP), Crystal Clear e outras abordagens.

São 4 valores:

| Valorizamos mais... | que... |
|---|---|
| Indivíduos e interações | processos e ferramentas |
| Software em funcionamento | documentação abrangente |
| Colaboração com o cliente | negociação de contratos |
| Responder a mudanças | seguir um plano |

Os itens da direita **têm valor**; os da esquerda têm mais.

**12 princípios, resumidos:**

1. Satisfazer o cliente com entrega adiantada e contínua de software com valor.
2. Aceitar mudanças de requisitos, mesmo tarde.
3. Entregar software funcionando com frequência (semanas a meses, de preferência o prazo menor).
4. Negócio e desenvolvedores trabalham juntos diariamente.
5. Projetos com pessoas motivadas, com apoio e confiança.
6. Conversa face a face é a forma mais eficaz de comunicação.
7. Software funcionando é a principal medida de progresso.
8. Ritmo sustentável.
9. Atenção contínua à excelência técnica e ao bom design.
10. Simplicidade: maximizar o trabalho que não precisa ser feito.
11. As melhores arquiteturas, requisitos e designs surgem de equipes auto-organizáveis.
12. A equipe reflete regularmente e se ajusta.

### O que entendi

Anotação de 21/12/2026, ditada por mim sobre o artigo da Atlassian e organizada com IA.

**O artigo.** Ele reflete se o método ágil ainda é importante e atual, e conta a história: o Manifesto foi criado em 2001, e o texto diz onde e por quem. Fala das vertentes, como Scrum, Kanban e XP, da questão de cultura e do grande debate sobre o ágil.

**Ágil x cascata** (parêntese meu). Na cascata, as fases são longas e cada uma acontece uma vez. No ágil, as fases se repetem em ciclos cada vez menores, de semanas ou meses, o que permite fazer manutenção e mudar rápido. Um dos principais problemas da cascata é que o planejado nem sempre é relevante no lançamento, ou já não era na concepção, por falta de comunicação com o público-alvo, os usuários ou a empresa.

As fases do desenvolvimento (pesquisei no Claude): planejamento, análise de requisitos, projeto, desenvolvimento, testes, implantação e manutenção.

**Os 4 valores:**

- Indivíduos e interações são mais importantes que processos e ferramentas.
- Software em funcionamento é mais importante que documentação abrangente.
- Colaboração com o cliente é mais importante que negociação de contratos.
- Responder a mudanças é mais importante que seguir um plano que não funciona mais.

**Os 12 princípios:**

1. Satisfazer o cliente, entregando software de valor cedo e continuamente.
2. Aceitar mudanças, mesmo em fases avançadas, pois dão vantagem ao cliente.
3. Entregar com frequência, de semanas a meses, preferindo prazos mais curtos.
4. Pessoas de negócio e desenvolvedores colaboram diariamente.
5. Motivação e confiança: dar ao time o ambiente e o apoio necessários.
6. Conversa face a face é a forma mais eficiente de comunicação.
7. Software funcionando é a principal medida de progresso.
8. Ritmo sustentável: manter um passo constante, sem sobrecarga.
9. Excelência técnica e bom design aumentam a agilidade.
10. Simplicidade: maximizar o trabalho que não precisa ser feito.
11. Dos times auto-organizáveis surgem as melhores arquiteturas e requisitos.
12. Melhoria contínua: o time reflete regularmente e ajusta seu comportamento.

**O grande debate.** Não adianta adotar os processos do ágil só por fazer. Comparo com a validação: quando deixa de ser um objetivo e vira uma meta, ela deixa de funcionar como ferramenta de análise, porque a tendência passa a ser entregar a meta.

#### Pontos de atenção (complemento conferido pela IA)

- **4º valor:** o texto oficial é só "responder a mudanças mais que seguir um plano". O "que não funciona mais" não existe: o plano continua tendo valor, como todos os itens da direita, mesmo quando funciona.
- **Kanban:** não estava entre as abordagens que deram origem ao Manifesto. O artigo cita Scrum, XP e Crystal Clear; as práticas de Kanban para trabalho do conhecimento surgiram principalmente em 2006, segundo o Kanban Guide.
- **A comparação com metas** é minha, não do artigo. Ela corresponde à [Lei de Goodhart](https://en.wikipedia.org/wiki/Goodhart%27s_law): "quando uma medida vira meta, deixa de ser uma boa medida". No artigo, a ideia próxima é o "culto à carga": dizer as coisas certas sem entender os princípios.

#### Pergunta de fixação (4º valor)

**Se o plano continua fazendo sentido, o time deve segui-lo ou mudá-lo?**

Minha resposta: deve continuar seguindo (ditei "ignorado", entendido como engano de fala), a menos que haja uma abordagem melhor. Não faz sentido gastar muita energia só pensando em algo melhor e não construir nada.

Complemento da IA: o plano é seguido enquanto faz sentido e revisto em intervalos regulares. Ele muda quando o que se aprendeu (feedback, requisito novo) mostra um caminho melhor.

### Dúvidas

## Scrum

Framework leve para gerar valor com soluções adaptativas para problemas complexos. Baseado em **empirismo** e *lean thinking*.

- **Pilares:** transparência, inspeção e adaptação.
- **Valores:** compromisso, foco, abertura, respeito e coragem.
- **Scrum Team:** normalmente 10 pessoas ou menos, sem subtimes.

| Responsabilidade | Cuida de |
|---|---|
| **Product Owner** | Maximizar o valor do produto e gerenciar o Product Backlog |
| **Scrum Master** | Estabelecer o Scrum e a eficácia do time |
| **Developers** | Criar o Incremento e o Sprint Backlog |

| Evento | Para quê | Duração máxima (Sprint de 1 mês) |
|---|---|---|
| **Sprint** | Contém os outros eventos | Um mês ou menos |
| **Sprint Planning** | Por quê, o quê e como | 8 horas |
| **Daily Scrum** | Inspecionar o progresso até a Meta da Sprint | 15 minutos |
| **Sprint Review** | Inspecionar o resultado com os stakeholders | 4 horas |
| **Sprint Retrospective** | Melhorar qualidade e eficácia | 3 horas |

| Artefato | Compromisso |
|---|---|
| Product Backlog | Meta do Produto |
| Sprint Backlog | Meta da Sprint |
| Incremento | Definição de Pronto |

### O que entendi

### Dúvidas

## Kanban

Estratégia para otimizar o **fluxo de valor** em um processo. Três práticas:

1. Definir e visualizar o fluxo de trabalho.
2. Gerenciar ativamente os itens no fluxo.
3. Melhorar o fluxo.

- **Definição de Fluxo (DoW):** o acordo sobre itens de trabalho, pontos de início e fim, estados, controle do WIP, políticas e **SLE** (ex.: 85% dos itens concluídos em até 8 dias). O quadro Kanban é a visualização dela.
- **WIP e sistema puxado:** só se puxa um item novo quando há capacidade.

| Métrica obrigatória | O que mede |
|---|---|
| **WIP** | Itens iniciados e não finalizados |
| **Throughput** | Itens finalizados por unidade de tempo |
| **Work Item Age** | Tempo desde o início de um item até hoje |
| **Cycle Time** | Tempo entre o início e o fim de um item |

### O que entendi

### Dúvidas

## Scrum x Kanban

Comparação montada a partir dos dois guias:

| | Scrum | Kanban |
|---|---|---|
| Cadência | Sprints de até um mês | O guia não exige cadência |
| Responsabilidades | PO, Scrum Master e Developers | O guia não define papéis específicos |
| Foco | Meta da Sprint e do Produto | Fluxo de valor |
| Adaptação | Scrum parcial não é Scrum | Pode ser somado a outras abordagens, mantido o mínimo |

## Onde estudei isso

- Resumo: [agilidade e o papel do agilista](resumo-agilista.md)
- Curso: [Residência UNILAB 02 — Scrum](../../cursos/residencia-tic-unilab/02-logica-de-programacao/anotacoes/02-estruturas-poo-scrum.md)
- Curso: [Residência UNILAB 06 — Gerenciamento de projetos ágeis](../../cursos/residencia-tic-unilab/06-empreendedorismo-e-gerencia-de-projetos/anotacoes/01-resumo-apostila-empreendedorismo.md)
- Concurso: [Boa Viagem — Engenharia de Software](../../concurso/2027/prefeitura-boa-viagem/conteudo-base/engenharia-de-software.md)

## Referências

Consultadas em 21/12/2026. O resumo acima foi feito com IA a partir delas; "O que entendi" e "Dúvidas" são minhas.

- Manifesto Ágil, oficial: [valores](https://agilemanifesto.org/iso/ptbr/manifesto.html) e [princípios](https://agilemanifesto.org/iso/ptbr/principles.html)
- [Atlassian — Manifesto Ágil](https://www.atlassian.com/br/agile/manifesto): artigo de Claire Drumond com a história e os 4 valores · [cópia local em PDF](materiais/atlassian-manifesto-agil.pdf) (só no meu computador)
- [Guia do Scrum 2020, em português](https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-PortugueseBR-3.0.pdf)
- The Kanban Guide, edição 2025.5, de John Coleman e Daniel Vacanti, em inglês: [cópia local](materiais/kanban-guide.v2025.5.en.pdf) (só no meu computador; o Git ignora PDFs) · [versão online](https://kanbanguides.org/the-kanban-guide/2025.5/)
- [Scrum.org](https://www.scrum.org/): site indicado por mim, ainda não conferido (recusou o acesso automático em 21/12/2026). O artigo da Atlassian cita Dave West como CEO da Scrum.org
