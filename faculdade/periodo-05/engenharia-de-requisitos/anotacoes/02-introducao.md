# Introdução do livro

- **Data:** 22/12/2026
- **Origem:** Engenharia de Requisitos, introdução do livro da disciplina (p. 6–8)

> Anotação ditada por mim ao reler a introdução e organizada com IA. O resumo do livro inteiro, feito por IA, está em [01-resumo-livro-requisitos.md](01-resumo-livro-requisitos.md).

## O que entendi

**O que é.** Na engenharia de requisitos, temos que descobrir, analisar, documentar e verificar como vamos construir o sistema.

**O que o livro vai ensinar:**

- construir um documento de requisitos que as diversas pessoas envolvidas consigam ler e entender;
- conhecer os tipos de requisitos e definir a prioridade deles;
- os processos e atividades para construir bons requisitos;
- verificar e validar se eles são aquilo de que precisamos;
- quais fontes usar para levantá-los;
- especificar com casos de uso e histórias de usuário, e usar indicadores para saber se os requisitos são bons;
- gerenciar os requisitos ao longo do projeto.

**Funcional e não funcional.** O requisito é uma frase curta dizendo o que queremos construir, ou como.

- **O que:** ter uma tela onde o cliente vê as compras que fez.
- **Como:** ser um software web compatível com os principais navegadores (Chrome, Safari, Mozilla); fazer o login em até dois segundos; salvar em até três segundos.

**Mudanças.** Um requisito levantado no início pode perder relevância no decorrer do projeto. Por isso, os processos são incrementais e muito ligados à metodologia ágil, que estudei [ontem](../../../../topicos/metodologias-ageis/README.md).

**Rastreabilidade.** É como um castelo de cartas: mexer em uma parte do software influencia outra. Comparo com o diagrama de relacionamento de um banco de dados, que mostra as relações entre as tabelas. Os requisitos têm mais ou menos essa estrutura.

## Trechos que marquei

- A especificação de software é também conhecida como Engenharia de Requisitos, "o processo de descobrir, analisar, documentar e verificar" (p. 6).
- "você não entendeu o que eu disse, pois o que eu disse não era o que eu quis dizer" (p. 7). Achei emblemática.
- A coleta de requisitos tem como objetivo "definir e documentar as características dos produtos e serviços do projeto que satisfarão às necessidades e às expectativas dos usuários do sistema" (p. 7).
- "desenvolver um sistema é algo que exige a interpretação bem como a dedução do que o cliente quer" (p. 8).
- Os requisitos mudam porque o cliente às vezes não sabe o que deseja, porque leis e normas do negócio se alteram ou porque ele quer um recurso tecnológico novo (p. 8).
- A Unidade 5 trata do gerenciamento, da rastreabilidade e do controle de mudanças (p. 8).

## Dúvidas

- [x] **Qual a diferença entre desenvolvedor e programador?** Para mim, eram praticamente sinônimos.
  - *Resposta da IA:* no mercado, é comum usar como sinônimos. Quando se separa, o **programador** escreve, altera e testa código, e o **desenvolvedor** também participa do projeto da solução. O livro cita os dois (p. 7), mas não explica a diferença.

## Perguntas de fixação

Perguntas criadas pela IA. As respostas são minhas, organizadas.

**1. Funcional ou não funcional?** (a) O login deve responder em até 2 segundos. (b) O sistema deve ser feito em React com PostgreSQL. (c) O sistema deve permitir login com e-mail e senha.

- **Minha resposta:** A e B são não funcionais; C é funcional. O "como" fala do tempo de resposta (A) e de como o projeto deve ser construído (B). C fala o que tem que ser feito.
- **Correção:** ✅ certo. A é uma **qualidade mensurável**; B é uma **restrição de implementação**, como o "deve ser implementado em Java" do livro (p. 28).

**2. O documento está claro e testável, o sistema foi entregue como descrito, mas o cliente diz que não era aquilo. Falhou a verificação ou a validação?**

- **Minha resposta:** preciso estudar mais. A verificação serve para saber se o requisito levantado era realmente o que o cliente queria.
- **Correção:** 🔁 os nomes estão trocados. Saber se era o que o cliente queria é **validação**, e foi ela que falhou. A verificação passou, pois o sistema saiu como descrito.
- **Caso do livro (p. 12–13):** o cliente pediu juros simples, assinou a ata e recebeu juros simples. Só depois se descobriu que ele precisava de juros compostos.

**3. Se o requisito "o cliente vê as compras que fez" mudar, o que localizar além de outros requisitos?**

- **Minha resposta:** como não construí esses requisitos de forma estruturada, teria que ver quais seriam afetados pela mudança e, a partir disso, fazer as ligações.
- **Correção:** 🟡 parcial. Isso é a rastreabilidade **horizontal**, entre requisitos. Faltam **para trás** (quem pediu e por quê) e **para frente** (tela, código e testes feitos por causa dele). E o ideal é registrar as ligações desde a especificação, não só quando a mudança chega (p. 163).

**4. O cliente pediu um relatório "rápido". A equipe especificou "gerar em até 5 segundos" e entregou em 4, mas ele queria menos cliques. A verificação passou? E a validação?** (nova tentativa sobre o tema da pergunta 2)

- **Minha resposta:** a verificação passou, porque foi feito conforme especificado. A validação não passou, porque o cliente desejava outra coisa.
- **Correção:** ✅ certo. O erro nasceu na elicitação: "rápido" era ambíguo e ninguém perguntou o que significava. Um protótipo ou uma revisão com o cliente poderia ter mostrado isso antes da implementação (p. 65–66).

## Pontos de atenção (complemento conferido pela IA)

- **"Como vamos construir":** requisitos definem **o que** o sistema deve fazer e **sob quais restrições**. O "como construir" é, principalmente, o projeto (p. 18).
- **Casos de uso e histórias** descrevem requisitos; **critérios de qualidade e indicadores** servem para avaliá-los.
- **Mozilla** é a organização; o navegador é o **Firefox**.

## Para revisar

- [ ] Verificação × validação (p. 63–66)
- [ ] Os três sentidos da rastreabilidade (p. 162–164)

## Próxima sessão: Fundamentos (Unidade 1, p. 11–49)

Perguntas criadas pela IA para responder durante a leitura:

- [ ] Qual a diferença entre requisito **do usuário** e requisito **do sistema**? (p. 25)
- [ ] O que diferencia um requisito **de domínio** de um funcional? (p. 31–32)
- [ ] O que faz um requisito ser **essencial**, **importante** ou **desejável**? (p. 40)

## Fontes

- FREITAS, Janaina Aparecida de. *Engenharia de Requisitos*. Maringá: Unicesumar, 2022.
- Desenvolvedor × programador (resumos da busca): [BLS, programadores](https://www.bls.gov/ooh/computer-and-information-technology/computer-programmers.htm) e [BLS, desenvolvedores](https://www.bls.gov/ooh/computer-and-information-technology/software-developers.htm)

[← Voltar à disciplina](../README.md)
