## Sumário

1. [Introdução](#1-introdução)

## 1 - Introdução

Este documento descreve o cáculo dos custos do projeto em relação à segunda release.

Para a construção deste artefato, foi usado como base este [documento](https://github.com/fga-gpp-mds/2016.2-MissaoNascente/wiki/Earned-Value-Management-(EVM)) criado pelo grupo [Missão Nascente](https://github.com/fga-gpp-mds/2016.2-MissaoNascente/wiki). A execução do EVM foi feito na seguinte [planilha](https://docs.google.com/spreadsheets/d/17on1KDcRnrKlE8YH9s4hGL9xNCySkgSEadI92JoBMMk/edit?usp=sharing) também criada pelo grupo [Missão Nascente](https://github.com/fga-gpp-mds/2016.2-MissaoNascente/wiki).

## Acompanhamento das Sprints

O grupo de GPP elaborou a seguinte [planilha](https://docs.google.com/spreadsheets/d/1em0jvtqeha_Y3LAr3utSNE2W3DxzO-ikIQjkIJjvWwU/edit?usp=sharing) para organizar os dados referente à execução da sprint.

### _Sprints_

<p align = "justify"> Conforme definido no [Termo de Abertura](https://github.com/fga-gpp-mds/2016.2-MissaoNascente/wiki/Termo-de-Abertura-do-Projeto), o custo de um integrante da equipe de desenvolvimento na metodologia ágil equivale a R$ 153,00 por semana. A partir deste valor, foi definido que o custo de uma _sprint_ com duração de uma semana seria R$ 1.530,00, já que a equipe é composta por 10 integrantes. Já as _sprints_ de duas semanas teriam seu valor dobrado, ou seja, R$ 3.060,00. Como foi previsto o desenvolvimento durante 8 semanas, o valor planejado para a release (BAC) foi de R$ 12.240,00.

### Valor Planejado (PV) e Custo Real (AC)

<p align = "justify"> A EVM foi toda baseada no valor da _sprint_, ou seja, independentemente de quantos pontos fossem planejados para aquela _sprint_ específica, o custo dela não mudaria. Ou seja, o custo real não seria abaixo e nem acima do que foi planejado, ele seria igual, mesmo que a equipe não entregasse ou entregasse além do que foi planejado.

### Valor Agregado (EV)

<p align = "justify"> Diferente do valor planejado e do custo real, o valor agregado se difere em cada _sprint_ dependendo do desempenho da equipe na mesma. O valor agregado é um indicador da produtividade da equipe refletida no custo, onde é possível perceber se a equipe está fazendo as entregas conforme o planejado. Para o cálculo do valor agregado, é necessário saber a Porcentagem Concluída na _Sprint_ (PPC) e o Valor Planejado (PV).

| PPC = PC / PP |
|---------------|
| EV = PPC * PV |                                                      

Onde, PC = Pontos Concluídos e PP = Pontos Planejados

### Variação do Custo (CV) e Variação do Prazo (SV)

<p align = "justify"> As variações de custo e de prazo tiveram valores iguais em todas as _sprints_ por consequência de serem calculadas de acordo com o custo real e valor planejado, respectivamente.

| CV = EV - AC |
|:------------:|
| SV = EV - PV |

### Índice de Desempenho de Custo (CPI) e Índice de Desempenho de Prazo (SPI)

<p align = "justify"> Assim como as variações, os índices refletiram a mesma característica, onde seus valores são iguais nas _sprints_. A fórmula para o cálculo destes índices encontra-se abaixo:

| CV = EV / AC |
|:------------:|
| SV = EV / PV |

## Custo da _Release_

| Recursos | Preço Unitário | Quantidade | Preço Total |
| ----- | ----- | ----- | ---- |
| Custo de Trabalho dos Integrantes | R$ 153,00 / semana | 10 por 8 semanas| R$ 12.240,00 |
| Plano de Internet Banda Larga	| R$104,90 | 10 por 2 meses | R$ 2.098,00 |
| _Coach_ | R$ 30,60 / semanas | 2 por 8 semanas | R$ 489,60 |
| **Custo Total** | **-** | **-** | **R$ 14.827,60** |
----

Planilha completa disponível para _download_ e visualização em:
[https://docs.google.com/spreadsheets/d/1BK16tFfr8dD-vBjt0wyFI5R8TL8DKnbsg6N4zYdaS7c/edit#gid=2117637619](https://docs.google.com/spreadsheets/d/1BK16tFfr8dD-vBjt0wyFI5R8TL8DKnbsg6N4zYdaS7c/edit#gid=2117637619)
