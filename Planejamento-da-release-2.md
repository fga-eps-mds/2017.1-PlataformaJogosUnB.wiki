## Sumário

1. [Planejamento da release](#1---planejamento-da-release)
1. [Definição de pronto](#2---definição-de-pronto)
1. [Requisitos do projeto](#3---requisitos-do-projeto)
    1. [Epics](#31---epics)
    1. [User Histories](#32---user-histories)
    1. [Issues](#33---issues)
1. [Quadro de conhecimento inicial](#4---quadro-de-conhecimento-inicial)

## 1 - Planejamento da release

Teremos no total 6 sprints. Começando a primeira dia 29/04 e finalizando a última no dia 20/06.

Para cada sprint foi definida uma *milestone*. Uma história que não tenha sido concluída no tempo planejado, será adicionada a *milestone* em que ela for concluida. Dessa forma, as milestones terão apenas histórias concluidas, não servindo como *burndown* das *sprints*.

|Sprint|Início|Fim|Milestone|
|:-----|:-----:|:-:|--------|
|0|29/04|06/05|[0](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/milestone/1?closed=1)|
|1|06/05|16/05|[1](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/milestone/2?closed=1)|
|2|16/05|23/05|[2](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/milestone/3?closed=1)|
|3|23/05|30/05|[3](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/milestone/4?closed=1)|
|4|30/05|06/06|[4](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/milestone/5?closed=1)|
|5|06/06|13/06|[5](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/milestone/6?closed=1)|
|6|13/06|20/06|[6](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/milestone/7?closed=1)|

## 2 - Definição de pronto

Uma história de usuário está aceita quando as seguintes atividades forem finalizadas:

| Atividade | Validação |
|-----------|-----------|
| Critérios de Aceitação | Todos os critérios de aceitação definidos pelo P.O devem ser implementados |
| Cobertura de código | A funcionalidade implementada não deve reduzir a cobertura de testes abaixo de 90%. Ela deve ser testada de maneira a sempre garantir essa porcentagem mínima de cobertura de testes do código. |
| Build | A build do projeto realizada pela ferramenta de integração contínua deve estar com o estado **passando**. |
| Issues do CodeClimate | Não deve-se adicionar mais do que 4 issues no Code Climate. Se o GPA for reduzido para valor menor do que 3.5, o código não deve ser aceito de acordo com o [indicador](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Pratical-Software-Measurement#331---gpa). |

> Caso alguma das atividades definidas pela equipe não seja finalizada, uma justificativa deve ser feita para efetuar a validação da História de Usuário.

## 3 - Requisitos do projeto

Seguiremos a seguinte estrutura de Épicos e Histórias de usuário para representar as funcionalidades. Serão usados marcos temporais para cada sprint. E as issues serão utilizadas como ferramentas para reporte de defeitos e melhorias.

### 3.1 - Epics

* E01 Busca de jogos: O usuário poderá buscar de diferentes maneiras os jogos que tem interesse
* E02 Informações de jogos: O usuário poderá ver todas as informações dos jogos cadastradas por um administrador ou geradas por um outro usuário na própria plataforma. Se necessário, o administrador pode remover a visualização de um jogo.
* E03 Bugs: A plataforma fará submissões de bugs no repositório oficial do jogo no github dos problemas reportados pelos usuários.
* E04 Mídias: Serão disponibilizadas mídias dos jogos, de forma que o usuário consiga ver fotos do jogo, bem como sua arte, trilha sonora e afins.
* E05 Comentários e avaliações: Será feito uso de sistemas externos para autenticação que possibilitem comentários e avaliações na plataforma.
* E06 Disponibilização para downloads: Será disponibilizado jogos para downloads.
* E07 Integração React/Django: Será integrado o React com o Django.

### 3.2 - User Histories

Nessa seção, só serão apresentadas as histórias de usuários, com seu id e rastreabilidade. Seus respectivos  pontos e responsáveis, serão apresentados no planejamento da sprint em que a história for implementada.

* US16 - Eu como desenvolvedor preciso gerar uma nova secret key e ocultá-la porque a antiga foi comprometida.
* E06 - US17 - Eu como administrador preciso que o tamanho do pacote seja limitado para manter um controle melhor dos recursos.
* E04 - US19 - Eu como administrador gostaria poder selecionar várias imagens numa seleção só para poder agilizar o cadastro de jogos.
* E04/E06 - US20 - Eu como administrador preciso que as extensões dos arquivos enviados sejam validadas para garantir o funcionamento correto da plataforma.
* E04 - US21 - Eu como administrador preciso que uma imagem de capa seja enviada para cada jogo para o layout da plataforma não ser comprometido.
* E04 - US22 - Eu como administrador preciso que a mídia seja apagada do banco quando seu objeto for apagado para manter o servidor limpo
* US23 - Eu como desenvolvedor preciso que o código das views e das models sejam refatorados para melhorar a manutenibilidade e eficiência da plataforma.
* E07 - US25 - Eu como desenvolvedor quero criar e configurar um repositório para o front-end para que meu projeto se torne mais organizado.
* E04 - US26 - Eu como desenvolvedor quero serializar as mídias para que sejam providas e consumidas pelo Rest Service.
* E07 - US27 - Eu como desenvolvedor quero integrar o React com minha aplicação Django para consumir os dados desta e exibi-los.
* E06 - US17 - Eu como administrador preciso que o tamanho do pacote seja limitado para manter um controle melhor dos recursos.
* E04 - US19 - Eu como administrador gostaria poder selecionar várias imagens numa seleção só para poder agilizar o cadastro de jogos.
* E06/E04 - US20 - Eu como administrador preciso que as extensões dos arquivos enviados sejam validadas para garantir o funcionamento correto da plataforma.
* E04 - US22 - Eu como administrador preciso que a mídia seja apagada do banco quando seu objeto for apagado para manter o servidor limpo.
* E07 - US27 - Eu como desenvolvedor quero integrar o React com minha aplicação Django para consumir os dados desta e exibi-los.


### 3.3 - Issues

Não há no momento.

## 4 - Quadro de conhecimento inicial

Este quadro é a *baseline* da equipe em relação ao conhecimento adquirido pelos membros após a release 1.

![ConhecimentoR1](release1/imagem/conhecimento/conhecimento4.png)
