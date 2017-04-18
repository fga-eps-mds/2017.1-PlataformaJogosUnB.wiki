| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
| 23/03/2017 | 0.1    | Estruturando o gerenciamento de estimativa de custo | Artur Bersan |
| 24/03/2017 | 0.2    | Definindo custos gerais | Artur Bersan |
| 30/03/2017 | 0.3    | Mudando estruturação do documento para recolher custo por iteração | Artur Bersan |
| 17/04/2017 | 0.4    | Preenchendo as tabelas | Artur Bersan |


## Sumário

1. [Recursos humanos](#1-recursos-humanos)
2. [Custo dos riscos](#2-custo-dos-riscos)
3. [Tempo por iteração](#3-tempo-por-itera%C3%A7%C3%A3o)
4. [Custo por iteração](#4-custo-por-itera%C3%A7%C3%A3o)
5. [Índice de desempenho do projeto](#5-%C3%8Dndice-de-desempenho-do-projeto)

### 1. Recursos humanos

O Relatório de Gestão do ano de 2015 da UnB, indica que o custo anual para cada aluno(Ca) é de R$ 11.029,00. Segundo o matrícula web, cada crédito corresponde a 15 horas mensais(H), o curso de Engenharia de Software requer 240 créditos(C). Sendo assim, foi calculado a média de créditos por semestre(M) para se formar no tempo estimado de 5 anos como:

`M = C ÷ 5 anos`

Considerando que se multiplicarmos M por H teremos a quantidade de horas/ano de um aluno da UnB, será considerado o seguinte cálculo para a determinar o preço/hora de cada aluno:

`(Ca)÷(M × H)`

Tendo como resultado:

`((R$ 11.029,00) ÷ ((240 ÷ 5 ) × 15)) = R$ 15,30 /h`

### 2. Custo dos riscos

| ID | Hora Estimada |Porcentagem considerada| Custo associado |
|----|---------------|---------|--------|
| RN01 | 278h | 20% | R$ 850.27 |
| RN02 | 130h | 5% | R$ 99.45 |
| RN03 | 130h | 5% | R$ 99.45 |
| RN04 | 130h | 40% | R$ 795.60 |
| RN05 | 42h | 40% | R$ 257.04 |
| RN06 | 14h | 65%  |  R$ 139.23 |
| RN07 | 278h | 20%  | R$ 850.68 |
| RN08 | 278h | 40% | R$ 1701.99 |
| RN09 | 50h | 20% | R$ 153.00 |
| RN10 | 130h | 20% | R$ 397.55 |
| RN11 | 21h | 20% | R$ 64.26 |
| TOTAL | 5408.52 |||

#### 2.1 Justificativa de hora estimada por risco:

Neste tópico serão descritas as justificativas das horas estimadas pra tratamento dos riscos. O número de horas estimadas é definido como o número de dias estimados para o tratamento dos riscos, multiplicado por 10/7(Número de horas de trabalho por semana/Número de dias por semana), e em seguida multiplicado por 13(Número de membros da equipe).

|ID|Justificativa|
|||
| RN01 | Caso o cliente não aprove a qualidade do sistema, estima-se que serão necessários cerca de 30 dias para refatoração do sistema. 15 * (10/7) * 13 = 278 |
| RN02 | Estimou-se que, caso o projeto seja finalizado antes do tempo ele será adiantado em no máximo uma semana. 7 * (10/7) * 13 = 130 |
| RN03 | Estimou-se que, caso ocorra, o prazo do projeto poderá ser diminuído em no máximo uma semana. 7 * (10/7) * 13 = 130 |
| RN04 | Estimou-se que, caso hajam problemas de comunicação, haveria um impacto de 7 dias para resolução do problema. 7 * (10/7) * 13 = 130 |
| RN05 | Estimou-se que, caso um membro desista da disciplina, seria necessário distribuir o esforço de cerca de 20 dias do seu trabalho por todos os membros da equipe.  30 * (10/7) * 1 = 42 |
| RN06 | Estimou-se que, caso um membro da equipe se ausente da disciplina, seria necessário distribuit o esforço de uma média de 10 dias de trabalho por todos os membros da equipe. 10 * (10/7) * 1 = 14 |
| RN07 | Estimou-se que, casos atividades fiquem pendentes seriam adicionados 15 dias de trabalho para os membros da equipe. 15 * (10/7) * 13 = 278 |
| RN08 | Estimou-se que caso o cliente mude o escopo, seria necessário em média 15 dias de trabalhos adicionais por parte dos membros da equipe. 15 * (10/7) * 13 = 278 |
| RN9 | Estimou-se que caso a equipe não tenha domínio do código, seriam necessários cerca de 7 dias de esforço adicional para criar maturidade em relação ao código. 7 * (10/7) * 5 = 50 |
| RN10 | Estimou-se que caso a equipe não consiga desenvolver a arquitetura, seriam necessários cerca de 7 dias de esforço adicional para criar maturidade em relação à arquitetura do sistema. 7 * (10/7) * 13 = 130 |
| RN11 | Estimou-se que seriam necessários cerca de 15 dias para aquisição de um novo computador por parte de um membro . 15 * 10/7 * 1 = 21 |

### 3. Tempo por iteração

| Iteração |  Tempo planejado | Tempo realizado | Esforço realizado |
|----------|-----------------|------------------|-------------------|
|Primeira|177,3611111|281,744|80,74074074|
|Segunda|439,7083333|610,988|104,5662768|
|Terceira|355,4166667||||

### 4. Custo por iteração

| Iteração |  Custo planejado | Custo realizado | Valor agregado | Custo de risco|
|----------|------------------|-----------------|----------------|---------------|
|Primeira|2713,625|4310,6832|2191,000926||
|Segunda|10060,8125|13658,7996|9873,681344||
|Terceira|15498,6875|||||

### 5. Índice de desempenho do projeto

| Iteração |  Variação de custo | Variação de prazo | Índice de custo | Índice de prazo|
|----------|--------------------|-------------------|-----------------|---------------|
|Primeira|||||
|Segunda|||||
|Terceira||||||
