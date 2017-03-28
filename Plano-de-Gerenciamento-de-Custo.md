| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
| 23/03/2017 | 0.1    | Estruturando o gerenciamento de custos    | Artur Bersan  |
| 28/03/2017 | 0.1    | Definindo as saídas e refinando as entradas    | Artur Bersan  |

## Sumário
1. [Gerenciamento de custos](#1-gerenciamento-de-custos)
2. [Estimativa de custos]
3. [Orçamento]
4. [Controle dos custos]

## 1. Gerenciamento de custos

### 1.1 Entradas
Essa seção irá definir como todas as entradas serão analisadas para definir os custos do projeto.

#### 1.1.1 Linha de base do escopo
Com base nos dados do projeto definido pelo [requisitos](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Requisitos) e nos detalhes da EAP será estimado o escopo geral do projeto. Para a analise do custo desse escopo para o projeto, será utilizado a técnica `Opinião especializada` que irá tomar como base projetos anteriores descritos na disciplina para ter a projeção da quantidade de horas gastas para as funcionalidades em geral.

#### 1.1.2 Linha de base do cronograma
Essa seção será pra definir quando cada custo irá ocorrer no projeto.

#### 1.1.3 Fatores ambientais do projeto e da equipe
Essa seção irá tratar de todos os fatores relacionados a qualidade técnica dos envolvidos e recursos humanos do projeto.

##### 1.1.3.1 Recursos humanos
Levando em consideração o Relatório de Gestão do ano de 2015 da UnB, onde é indicado que o custo anual para cada aluno é de R$ 11.029,00, que cada crédito corresponde a 15 horas mensais, e que o curso requer 240 créditos, consideraremos o seguinte cálculo para a determinar o preço/hora de cada aluno:

`((custo anual por aluno)))÷((Créditos da Engenharia de Software ÷ 5 anos) × 15 horas por crédito)`

Tendo como resultado:

`((R$ 11.029,00) ÷ ((240 ÷ 5 ) × 15)) = R$ 15,30 /h`

##### 1.1.3.2 Equipe de desenvolvimento
Será analisado o tempo de treinamento com a tecnologia python com o framework django, e as demais tecnologias que são necessárias para o desenvolver do projeto como todo.

##### 1.1.3.3 Equipe de gerenciamento
Apesar da equipe ser mais experiente em relação a equipe de desenvolvimento, também será analisado o tempo gasto com estudo da tecnologia, com a preparação de treinamentos e estudo com tecnologias para gerenciamento de software.

##### 1.1.3.1 Cliente
Pelo cliente ser bastante técnico, o levantamento de requisitos será realizado com o tempo reduzido. 

#### 1.1.4 Informações gerais
Essa seção irá definir os gastos gerais do projeto, tais como gasto com rede de internet, hospedagem do projeto em um servidor e etc. 

#### 1.1.5 Definição de processos organizacionais 
Para analisar o custo de mão de obra gasta no projeto, será definido o valor da hora de trabalho de cada membro envolvido da equipe de desenvolvimento e gestão no projeto e analisado as horas trabalhadas por esses membros.

### 1.2 Saídas
Essa secção irá definir como as entradas serão analisadas para ser definido o custo final do projeto.
#### Unidades de medidas

| Recurso | Unidade de Medida | Cálculo | Precisão
|:---:|:---:|:---:|:---:|
| Integrante da Equipe de Desenvolvimento | Reais (R$) | (Tempo de Trabalho) x (Preço do Tempo de Trabalho) | Para horas de trabalho quebradas como 12:55 ou 12:03 será arredondado para acima os minutos maiores ou igual a 30 e para baixo em outros casos|
| Integrante da Equipe de Gerência | Reais (R$) | (Tempo de Trabalho) x (Preço do Tempo de Trabalho) | Para horas de trabalho quebradas como 12:55 ou 12:03 será arredondado para acima os minutos maiores ou igual a 30 e para baixo em outros casos |

#### Nível de exatidão
Para horas de trabalhos já trabalhadas, a exatidão dependerá do correto preenchimento da planilhas de horas da equipe, já para horas de trabalho prevista, dependerá da correta exatidão por parte da equipe em estimar as horas gastas para desenvolver cada funcionalidade.

 