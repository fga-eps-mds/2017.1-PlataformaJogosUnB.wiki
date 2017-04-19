| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
| 23/03/2017 | 0.1    | Estruturando o gerenciamento de estimativa de custo | Artur Bersan |
| 24/03/2017 | 0.2    | Definindo custos gerais | Artur Bersan |
| 30/03/2017 | 0.3    | Mudando estruturação do documento para recolher custo por iteração | Artur Bersan |
| 17/04/2017 | 0.4    | Preenchendo as tabelas | Artur Bersan |
| 19/04/2017 | 1.0    | Análise dos custos e adição dos riscos | Marcelo Ferreira, Matheus Miranda|


## Sumário

1. [Recursos humanos](#1---recursos-humanos)
1. [Custo dos riscos](#2---custo-dos-riscos)
1. [Tempo por iteração](#3---tempo-por-itera%C3%A7%C3%A3o)
1. [Custo por iteração](#4---custo-por-itera%C3%A7%C3%A3o)
1. [Índice de desempenho do projeto](#5---%C3%8Dndice-de-desempenho-do-projeto)
1. [Análise dos custos](#6---análise-dos-custos)
    1. [Custos e valores agregados](#61---custos-e-valores-agregados)
    1. [Variações](#62---variações)
        1. [Variação de prazo](#621---variação-de-prazo)
        1. [Variação de custo](#622---variação-de-custo)
    1. [Indices](#63---indices)
        1. [IDC](#631---idc)
        1. [IDP](#632---idp)


## 1 - Recursos humanos

O Relatório de Gestão do ano de 2015 da UnB, indica que o custo anual para cada aluno(Ca) é de R$ 11.029,00. Segundo o matrícula web, cada crédito corresponde a 15 horas mensais(H), o curso de Engenharia de Software requer 240 créditos(C). Sendo assim, foi calculado a média de créditos por semestre(M) para se formar no tempo estimado de 5 anos como:

`M = C ÷ 5 anos`

Considerando que se multiplicarmos M por H teremos a quantidade de horas/ano de um aluno da UnB, será considerado o seguinte cálculo para a determinar o preço/hora de cada aluno:

`(Ca)÷(M × H)`

Tendo como resultado:

`((R$ 11.029,00) ÷ ((240 ÷ 5 ) × 15)) = R$ 15,30 /h`

### 2 - Custo dos riscos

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

### 2.1 - Justificativa de hora estimada por risco:

Neste tópico serão descritas as justificativas das horas estimadas pra tratamento dos riscos. O número de horas estimadas é definido como o número de dias estimados para o tratamento dos riscos, multiplicado por 10/7(Número de horas de trabalho por semana/Número de dias por semana), e em seguida multiplicado por 13(Número de membros da equipe).

|ID|Justificativa|Cálculo|
|-|-|--------|
| RN01 | Caso o cliente não aprove a qualidade do sistema, estima-se que serão necessários cerca de 30 dias para refatoração do sistema. | `15*(10/7)*13 = 278` |
| RN02 | Estimou-se que, caso o projeto seja finalizado antes do tempo ele será adiantado em no máximo uma semana.| `7 * (10/7) * 13 = 130` |
| RN03 | Estimou-se que, caso ocorra, o prazo do projeto poderá ser diminuído em no máximo uma semana.| `7 * (10/7) * 13 = 130` |
| RN04 | Estimou-se que, caso hajam problemas de comunicação, haveria um impacto de 7 dias para resolução do problema.| `7 * (10/7) * 13 = 130` |
| RN05 | Estimou-se que, caso um membro desista da disciplina, seria necessário distribuir o esforço de cerca de 20 dias do seu trabalho por todos os membros da equipe. | `30 * (10/7) * 1 = 42` |
| RN06 | Estimou-se que, caso um membro da equipe se ausente da disciplina, seria necessário distribuir o esforço de uma média de 10 dias de trabalho por todos os membros da equipe.| `10 * (10/7) * 1 = 14` |
| RN07 | Estimou-se que, casos atividades fiquem pendentes seriam adicionados 15 dias de trabalho para os membros da equipe.| `15 * (10/7) * 13 = 278` |
| RN08 | Estimou-se que caso o cliente mude o escopo, seria necessário em média 15 dias de trabalhos adicionais por parte dos membros da equipe.| `15 * (10/7) * 13 = 278` |
| RN9 | Estimou-se que caso a equipe não tenha domínio do código, seriam necessários cerca de 7 dias de esforço adicional para criar maturidade em relação ao código.| `7 * (10/7) * 5 = 50` |
| RN10 | Estimou-se que caso a equipe não consiga desenvolver a arquitetura, seriam necessários cerca de 7 dias de esforço adicional para criar maturidade em relação à arquitetura do sistema. | `7 * (10/7) * 13 = 130` |
| RN11 | Estimou-se que seriam necessários cerca de 15 dias para aquisição de um novo computador por parte de um membro . | `15 * 10/7 * 1 = 21` |

## 3 - Tempo por iteração

| Iteração |  Tempo planejado | Tempo realizado | Esforço realizado |
|----------|-----------------|------------------|-------------------|
|Primeira|154,05|281,74|80,74|
|Segunda|502,52|610,98|104,56|
|Terceira|404,26|361,00|94,76|

## 4 - Custo por iteração

| Iteração |  Custo planejado | Custo realizado | Valor agregado | Custo de risco|
|----------|------------------|-----------------|----------------|---------------|
|Primeira|28717,58|30310,68|27903,09|360,53|
|Segunda|37333,28|39658,79|35942,79|927,08|
|Terceira|44239,61|45182,09|41804,44|721,06|

## 5 - Índice de desempenho do projeto

| Iteração |  Variação de custo | Variação de prazo | Índice de custo | Índice de prazo|
|----------|--------------------|-------------------|-----------------|---------------|
|Primeira|-2407,58|-453,95|0,44|0,80|
|Segunda|-1308,41|351,08|0,86|1,04|
|Terceira|338,34|-323,61|1,06|0,94|

## 6 - Análise dos custos

Na iteração 1, os custos iniciaram em em R$ 26.000,00 devido aos custos de aquisições e como os integrantes da equipe já possuiam os equipamentos discriminados no plano de aquisição, então é considerado que o custo na semana 0 foi de 26000.

### 6.1 - Custos e valores agregados

A imagem abaixo apresenta os valores obtidos com o custo planejado, o valor agregado e o custo executado no projeto.

![custos](imagem/custo/custos.png)

Os custos no projeto mantiveram-se sempre acima do planejado, mesmo com a sobra dos riscos previstos. O valor agregado manteve-se próximo ao custo real do projeto, entretanto no gráfico observa-se que devido ao custo planejado de riscos, este manteve-se distante do valor agregado.

Considerando que o custo executado na primeira iteração foi bem acima do que foi planejado, a equipe de gerência decidiu mudar a quantidade de horas estimadas para trabalho por semana para cada integrante, de forma a garantir que o tempo gasto nas atividades dos membros estava sendo realmente custeada pelo projeto.

Mesmo após a mudança na quantidade de horas estimadas, o custo executado manteve-se acima do que era esperado, pois os integrantes tinham dificuldades para executar suas próprias atividades. Portanto, a equipe de gerência decidiu auxiliar mais a equipe de desenvolvimento de software em suas atividades, principalmente as relacionadas a Gerência de configuração e implementação.

No final da iteração 3, como o custo executado foi próximo ao planejado, pois a equipe adiquiriu maior maturidade no desempenho de suas atividades. Entretanto, esse ganho na maturidade não foi o suficiente mediante os problemas encontrados durante a execução da iteração para garantir que 100% do esforço planejado para a iteração 3 fosse concluido.

### 6.2 - Variações

A imagem a seguir apresenta os resultados gráficos dos índices de variação tanto do prazo quanto do custo.

![vpevc](imagem/custo/vpevc.png)

#### 6.2.1 - Variação de prazo

Iteração 1: Ao final da primeira iteração a variação de prazo estava abaixo de 0, com o valor de -453, uma vez que o valor agregado foi menor que o custo estimado pela equipe. Isto deve-se diretamente à porcentagem das atividade concluídas, que foi de 80%;

Iteração 2: Quando foi finalizada a segunda iteração o índice de variação de prazo ficou acima de 0, com o valor de 351. A porcentagem realizada pela equipe nesta iteração foi de 104%, visto que foram realizadas 86,97% das atividades planejadas para a iteração 2, e mais 17,59% das atividades planejadas para a iteração 1 que não haviam sido finalizadas;

Iteração 3: O índice de variação de prazo atingiu também um índice negativo ao fim da iteração 3. Isso se deve ao fato de que foram realizadas 80% das atividades estimadas para  a iteração 3, 1% da iteração 1 e 13% da iteração 2;

#### 6.2.2 - Variação de custo

A variação do custo manteve-se abaixo de 0 durante as iterações 1 e 2 indicando que foi gasto além do que era esperado para a execução das iterações. E somente na iteração 3 foi gasto menos do que foi estabelecido para executar um esforço de 94%.


### 6.3 - Indices

Os indices de todas as iterações são apresentados abaixo.

![indices](imagem/custo/indices.png)

#### 6.3.1 - IDC

O índice de acompanhamento de custo e apresentou-se abaixo de 1 nas iterações 1 e 2 como esperado pela variação de custo. Para o cálculo deste índice não foi considerado o adicional dos riscos do projeto, portanto pode-se ver qual foi o desempenho real do projeto.

Não foi tomada decisão de redução ou reavaliação das atividades do projeto pois esperava-se que na iteração 3 ambas as equipes já tivessem maior conhecimento técnico exibido na execução dos [recursos humanos](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Recursos-Humanos#5---quadro-de-conhecimentos). 

A expectativa mostrou-se verdadeira, pois o desempenho do custo ficou acima de 1 para todas as atividades realizadas, apesar de que não foi realizado 100% do esforço proposto para a iteração 3.

#### 6.3.2 - IDP

Os índices de desempenho do tempo do projeto mostrou-se em torno dos valores de 0,8 e 1,04 o que demonstra que na primeria iteração as atividades planejadas não foram executadas no prazo esperado. Entretanto, nas iterações seguintes, mesmo havendo atrasos no projeto devido a ocorrência de problemas e mudanças no projeto, foi possível concluir atividades anteriores, chegando ao final da terceira iteração com o índice próximo a 95%.

Espera-se que com a equipe mais capacitada, o índice de desempenho do projeto tendesse a subir novamente e se estabilizar próximo de 1.
