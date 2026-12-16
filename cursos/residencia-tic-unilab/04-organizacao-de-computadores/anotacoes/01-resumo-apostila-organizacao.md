# Organização de Computadores — resumo de apoio da apostila

> Resumo feito por assistente de IA a partir da apostila **"Organização de Computadores"** (BRISA/Softex, 44 páginas). Ainda não são anotações do estudante. Os trechos com ⚠️ divergem da apostila: veja os [Pontos de Atenção](#pontos-de-atenção--pegadinhas-de-prova).

## 1. Arquitetura x Organização

| | Arquitetura | Organização |
| :--- | :--- | :--- |
| O que é | o que o **programador vê** | como isso é **implementado** por dentro |
| Exemplo | existe instrução de multiplicação? | é feita por uma unidade própria ou por somas repetidas? |

Uma mesma arquitetura pode ter várias organizações (famílias de computadores).

## 2. História

| Quando | Marco |
| :--- | :--- |
| ~5500 a.C. (data da apostila) | Ábaco |
| ~830 | al-Khwarizmi (origem da palavra "algoritmo") |
| Século XVII | Napier (réguas de cálculo), Pascal (soma e subtrai), Leibniz (multiplica e divide) |
| 1801 | Tear de Jacquard, com cartões perfurados |
| Século XIX | Babbage (Máquina Analítica, nunca construída); Ada Lovelace (primeira programadora) |
| 1854 | George Boole (lógica booleana) |
| 1890 | Hollerith usa cartões perfurados no censo dos EUA; a empresa dele deu origem à IBM |
| Anos 1930 | Máquina de Turing (modelo teórico); Z1 de Zuse |
| 1941 | Z3, de Zuse (programável, com relés) |
| Anos 1940 | Colossus, Mark I, ENIAC (1946); modelo de von Neumann |
| 1947 | Transistor (Bell Labs) |
| 1958 | Circuito integrado |
| 1964 / 1965 | IBM System/360 / PDP-8 |
| 1975 | Altair 8800 (Intel 8080); BASIC de Gates e Allen |

Mulheres citadas: Ada Lovelace, Grace Hopper (COBOL) e Margaret Hamilton (pouso na Lua).

## 3. Gerações

A apostila usa **duas divisões com datas diferentes**:

| Geração | Tecnologia | Títulos do texto | Tabela 1 (Stallings) |
| :-: | :--- | :--- | :--- |
| 1ª | Válvulas | 1940–1950 | 1946–1957 |
| 2ª | Transistores | 1950–1960 | 1957–1964 |
| 3ª | Circuitos integrados | 1960–1970 | 1965–1971 (SSI/MSI) |
| 4ª | Microprocessadores | 1977–1991 | 1972–1977 (LSI) |
| 5ª | VLSI | — | 1978–1991 |
| 6ª | ULSI | — | 1991 em diante |

Decore a associação **geração → tecnologia**, que é a mesma nas duas.

**Lei de Moore (1965):** o número de transistores por chip dobrava a cada ano. ⚠️ Em 1975 Moore revisou para **a cada dois anos**; a apostila cita 18 meses.

## 4. Sistemas de numeração

| Base | Símbolos | Agrupamento em bits |
| :--- | :--- | :-: |
| 2 (binário) | 0 e 1 | 1 |
| 8 (octal) | 0 a 7 | 3 |
| 10 (decimal) | 0 a 9 | — |
| 16 (hexadecimal) | 0 a 9, A a F | 4 (*nibble*) |

- *Bit* é o dígito binário; 4 bits formam um *nibble*; 8 bits, um *byte*. O tamanho da palavra (*word*) depende da arquitetura.
- **Para decimal:** some cada dígito × base^posição. `101₂ = 4 + 0 + 1 = 5`.
- **De decimal:** divida pela base até o quociente zerar e leia os restos **de baixo para cima**.

Exemplo com 156: binário `10011100`, octal `234` (grupos `10|011|100`), hexadecimal `9C` (grupos `1001|1100`).

### Aritmética binária

- **Soma:** `0+0=0`, `0+1=1`, `1+1=0` vai 1, `1+1+1=1` vai 1.
- **Subtração:** em `0−1` o resultado é 1, pegando emprestado da casa à esquerda.
- Exemplos: `1100 + 111 = 10011` (12 + 7 = 19); `1101110 − 10111 = 1010111` (110 − 23 = 87).

### Complemento de 2 (números negativos)

1. Escreva o positivo com todos os bits (`5` em 8 bits: `00000101`).
2. Inverta os bits (`11111010`).
3. Some 1 (`11111011` = −5).

## 5. Lógica booleana

| A | B | A AND B (`A·B`) | A OR B (`A+B`) | NOT A |
| :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 |

- AND equivale a chaves **em série**; OR, a chaves **em paralelo**; NOT inverte.
- XOR e NAND são montadas combinando as portas básicas.
- Boole formulou a álgebra em 1854; Claude Shannon a aplicou a circuitos de chaveamento em 1938.

## 6. Arquitetura de von Neumann e componentes

- **CPU/UCP:** ULA (cálculos e lógica), UC (controle) e registradores.
- **Memória principal**, **dispositivos de E/S** e **barramento**.
- Ideia central: **programa armazenado**, com instruções e dados na **mesma memória** ⚠️.

## 7. Memória

| Nível (mais rápido → mais lento) | Volátil? | Observação |
| :--- | :-: | :--- |
| Registradores | Sim | dentro da CPU |
| Cache | Sim | entre CPU e RAM |
| Principal (RAM) | Sim | programas em execução |
| Secundária (HD, CD-ROM) | Não | armazenamento permanente |

- Mais rápida → mais cara por bit e menor. Maior → mais barata por bit e mais lenta.
- **Interna/primária:** registradores, cache e RAM. **Externa/secundária:** discos.
- **MMU:** converte endereço **lógico** em **físico** e protege o acesso.
- **Gerenciador de memória** (do SO): carrega programas, protege e compartilha áreas e usa **paginação/segmentação** para executar programas maiores que a RAM.

## 8. Barramentos

| Barramento | Leva |
| :--- | :--- |
| Dados | os dados (bidirecional) |
| Endereços | a posição de memória ou E/S |
| Controle | sinais de leitura, escrita, confirmação (ACK) etc. |

- **Transferência:** dedicado ou multiplexado (mesma via para dados e endereços: mais barato, mais lento).
- **Arbitragem:** centralizada ou distribuída.
- **Sincronia:** síncrono (relógio) ou assíncrono.
- **Categorias:** processador, cache, memória e E/S.

## 9. Linguagem de montagem

- Representação simbólica do código de máquina (baixo nível); o **montador** (*assembler*) traduz.
- Instrução = **código de operação** (mnemônico) + **operandos**.
- Modos de endereçamento: imediato, direto, indireto e relativo.

## 10. RISC x CISC

| | RISC | CISC |
| :--- | :--- | :--- |
| Instruções | poucas, simples, tamanho fixo | muitas, complexas, tamanho variável |
| Acesso à memória | só `load`/`store` | várias instruções |
| Ciclos por instrução | uniformes | variam muito |
| Pipeline | facilitado | mais difícil |
| Decodificação | simples | microcódigo |
| Exemplo | ARM, RISC-V | x86 (Intel, AMD) |

Os processadores atuais misturam características das duas.

## 11. Entrada/saída e interrupções

- O **módulo de E/S** liga periféricos ao barramento: controle, temporização, *buffer*, detecção de erros. O **transdutor** converte sinais elétricos em outras formas de energia.
- Comandos: **controle**, **teste**, **leitura** e **gravação**.

| Técnica | Como funciona |
| :--- | :--- |
| E/S programada | a CPU fica verificando o dispositivo |
| Por interrupção | a CPU faz outra coisa e o dispositivo **avisa** ⚠️ |
| DMA | um controlador transfere o bloco para a memória; a CPU atua no início e no fim |

**Tratamento de interrupção:** salva registradores → identifica a origem → obtém o endereço da rotina → executa a rotina → restaura os registradores e retoma o programa.

## 12. Raspberry Pi, Arduino e Python

- **Raspberry Pi:** microcomputador de baixo custo (roda sistema operacional).
- **Arduino:** plataforma baseada em **microcontrolador**, para sensores, LEDs e motores.
- Bibliotecas citadas: `os`, `platform`, `psutil`, `datetime`, `pywin32`, `dmidecode`, `speedtest-cli`.

## Pontos de Atenção / Pegadinhas de Prova

A prova pode cobrar o texto da apostila. Saiba o que ela diz e o que está certo.

### Conceitos

| Apostila diz | Correto |
| :--- | :--- |
| No modelo de von Neumann há memória de programa e memória de dados, unificadas depois | Uma **memória única** para os dois é a marca de von Neumann; memórias separadas caracterizam a arquitetura **Harvard** |
| Na E/S por interrupção, o SO verifica os periféricos em intervalos | O **dispositivo sinaliza** a CPU; verificar repetidamente é *polling* (E/S programada) |
| A rotina de interrupção roda em paralelo ao programa | O programa é **suspenso** e retomado depois |
| Interrupção por software é o programa ficar verificando uma condição | Isso é *polling*; a interrupção de software é disparada por uma **instrução** (ex.: chamada de sistema) |
| RISC não tem multiplicação nem divisão | Tem em muitos processadores (ex.: extensão M do RISC-V) |
| Lei de Moore: 18 meses | Moore disse 1 ano (1965) e depois 2 anos (1975) |
| Lógica booleana foi criada para painéis de telefonia | Boole a criou como lógica matemática (1854); o uso em circuitos veio depois |

### História

- O transistor é do **Bell Labs**; a apostila diz Stanford em um trecho e Bell Labs em outro.
- **Colossus** (britânico, a válvulas, para quebrar códigos) e **Mark I** (Harvard, eletromecânico) são máquinas diferentes.
- A mariposa do "bug" (1947) foi achada no **Harvard Mark II**, não no ENIAC.
- As notas de Ada Lovelace acompanham a tradução de um artigo de **Menabrea** sobre a máquina de Babbage.
- IBM 709 usava válvulas; a versão transistorizada é o 7090 (não confirmado em fonte consultada).

### Contas erradas na apostila

| Apostila | Correto |
| :--- | :--- |
| `65 = 100001₂` | `1000001₂` |
| `999 = 03C7` (base 2) | `3E7₁₆` (62 ÷ 16 = 3, resto **14 = E**) |
| `110101011₂ = 875` | `427` |

### Outros

- CPU é *Central Processing Unit*, não *Computer Processing Unit*.
- O texto da porta AND cita uma "Tabela da Operação OR"; a Tabela 6 é da **AND**.
- `pip install os` é desnecessário: `os` faz parte da biblioteca padrão. Comentário em Python usa `#`, não `//`.
- Os comentários de `os.listdir()` (lista o conteúdo) e `os.mkdir()` (cria pasta) estão **trocados**.

## Fontes

- Apostila "Organização de Computadores" (BRISA/Softex), material do curso.
- [Arquitetura Harvard e von Neumann (LibreTexts)](https://eng.libretexts.org/Bookshelves/Electrical_Engineering/Electronics/Implementing_a_One_Address_CPU_in_Logisim_(Kann)/01%3A_Introduction/1.03%3A_Von_Neumann_and_Harvard_Architectures)
- [Lei de Moore (Intel)](https://www.intel.com/content/www/us/en/newsroom/resources/moores-law.html)
- [O "bug" do Mark II (Smithsonian)](https://www.si.edu/object/log-book-computer-bug:nmah_334663)
- [Extensão M do RISC-V](https://docs.riscv.org/reference/isa/unpriv/m-st-ext.html)
- [Notas de Ada Lovelace (York University)](https://www.yorku.ca/pclassic/Lovelace/lovelace.htm)
- [Harvard Mark I](https://en.wikipedia.org/wiki/Harvard_Mark_I)
- [E/S: interrupção e *polling* (Harvey Mudd)](https://www.cs.hmc.edu/courses/2024/fall/cs134/lessons/w02/l02/io-options/)
- Contas refeitas em Python. Os demais itens (interrupção de software, Shannon, IBM 709/7090) vêm de conhecimento geral e não foram confirmados nas buscas.
