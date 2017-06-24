## Sumário

1. [Introdução](#1---introdução)
2. [Acompanhamento das Sprints](#2---acompanhamento-das-sprints)
3. [Custo](#3---custo)
4. [Valor Planejado & Custo Real](#4---valor-planejado-e-custo-real-)
6. [Variação do Custo e Variação do Prazo](#6---variação-do-custo-(CV)-e-variação-do-prazo-(SV))
7. [Índice de Desempenho de Custo e Índice de Desempenho de Prazo](#7---índice-de-desempenho-de-custo-e-índice-de-Desempenho-de-prazo)
8. [Custo da Release](#1---custo-da-release)
9. [Planilha](#1---planilha)


Este documento descreve o cáculo dos custos do projeto em relação à segunda release.

Para a construção deste artefato, foi usado como base este [documento](https://github.com/fga-gpp-mds/2016.2-MissaoNascente/wiki/Earned-Value-Management-(EVM)) criado pelo grupo [Missão Nascente](https://github.com/fga-gpp-mds/2016.2-MissaoNascente/wiki). A execução do EVM foi feito na seguinte [planilha](https://docs.google.com/spreadsheets/d/17on1KDcRnrKlE8YH9s4hGL9xNCySkgSEadI92JoBMMk/edit?usp=sharing) também criada pelo grupo [Missão Nascente](https://github.com/fga-gpp-mds/2016.2-MissaoNascente/wiki).

## 2 - Acompanhamento das Sprints

O grupo de GPP elaborou a seguinte [planilha](https://docs.google.com/spreadsheets/d/1em0jvtqeha_Y3LAr3utSNE2W3DxzO-ikIQjkIJjvWwU/edit?usp=sharing) para organizar os dados referente à execução da sprint. Nela contém:

* Dados do *Burndown*

* Dados do *Velocity*

* Pontos Planejados por *Sprint*

* Pontos executados por *Sprint*

* Datas das *Sprints*

Com todos esses dados documentados, eles foram usados na planilha do [EVM](https://docs.google.com/spreadsheets/d/17on1KDcRnrKlE8YH9s4hGL9xNCySkgSEadI92JoBMMk/edit?usp=sharing).

## 3 - Custo

O custo de um integrante da equipe de desenvolvimento na metodologia ágil equivale a R$ 15,30/h. A partir deste valor, foi definido que o custo de cada _sprint_ de acordo com a sua duração. Para facilitar no cáculo o grupo levou em conta o custo diário dos integrantes e não por sprint, já que a quantidade de dias de uma sprint pode variar. O custo do projeto por dia é calculado:

`(Preço do aluno por hora) * (Horas de trabalho diárias) * (Quantidade de integrantes)`

Logo o custo diário da equipe é:

`15,30 * 2,5 * 13 = R$ 497,25`


Ocorreram 2 tipos de _sprints_ de 7 e de 10 dias, as _sprints_ de 7 dias tem o custo de R$ 3.580,20 e as de 10 dias com custo de R$ 4.972,50. Como foi previsto o desenvolvimento durante 7 semanas, o valor planejado para a release (BAC) foi de R$ 26.453,70.

## 4 - Valor Planejado (PV) e Custo Real (AC)

A EVM foi toda baseada no valor da _sprint_, ou seja, independentemente de quantos pontos fossem planejados para aquela _sprint_ específica, o custo dela não muda. Ou seja, o custo real não seria abaixo e nem acima do que foi planejado, ele seria igual, mesmo que a equipe não entregasse ou entregasse além do que foi planejado.

## 5 - Valor Agregado (EV)

Diferente do valor planejado e do custo real, o valor agregado se difere em cada _sprint_ dependendo do desempenho da equipe na mesma. O valor agregado é um indicador da produtividade da equipe refletida no custo, onde é possível perceber se a equipe está fazendo as entregas conforme o planejado. Para o cálculo do valor agregado, é necessário saber a Porcentagem Concluída na _Sprint_ (PPC) e o Valor Planejado (PV).

| PPC = PC / PP |
|---------------|
| EV = PPC * PV |                                                      

Onde, PC = Pontos Concluídos e PP = Pontos Planejados

## 6 - Variação do Custo (CV) e Variação do Prazo (SV)

As variações de custo e de prazo tiveram valores iguais em todas as _sprints_ por consequência de serem calculadas de acordo com o custo real e valor planejado, respectivamente.

| CV = EV - AC |
|:------------:|
| SV = EV - PV |

## 7 - Índice de Desempenho de Custo (CPI) e Índice de Desempenho de Prazo (SPI)

Assim como as variações, os índices refletiram a mesma característica, onde seus valores são iguais nas _sprints_. A fórmula para o cálculo destes índices encontra-se abaixo:

| CV = EV / AC |
|:------------:|
| SV = EV / PV |

## 8 - Custo da Release

Assumindo que todos os equipamentos já foram gastos e calculados na Release 1, este é o custo da 2ª Release.

| Recursos | Preço Unitário | Quantidade | Preço Total |
| ----- | ----- | ----- | ---- |
| Custo de Trabalho dos Integrantes | R$ 497,25 / dia | 13 por 8 semanas| R$ 26.453,70 |
| **Custo Total** | **-** | **-** | **R$ 26.453,70** |
----

## 9 - Planilha

![EVM](imagem/evm.png)
