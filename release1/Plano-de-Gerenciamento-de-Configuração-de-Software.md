## Histórico de modificações

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|21/03/2017|1.0|Adicionando tópicos de Introdução e Ferramentas|Matheus Miranda|
|23/03/2017|1.1|Melhorando tópicos de Ferramentas, adicionando gerenciamento do controle de versão e do repositório|Matheus Miranda|
|24/03/2017|1.2|Adicionando itens de configuração, melhorando gerenciamento do controle de versão e do repositório, adicionado gerenciamento de documentos|Marcelo Ferreira|
|04/04/2017|1.3|Adicionando links aos repositórios, revisando documento e consertando erros ortográficos|Eduardo Nunes|
|04/04/2017|1.4|Adicionando mapa mental da política de branch |Artur Bersan|
## Sumário

1. [Introdução](#1---introdu%C3%A7%C3%A3o)
1. [Item de configuração](#2---item-de-configura%C3%A7%C3%A3o)
1. [Ferramentas](#3---ferramentas)
    1. [Chef + Chake + Vagrant + Virtual Box](#31---chef--chake--vagrant--virtual-box)
    1. [Travis CI](#32---travis-ci)
    1. [Git / GitHub](#33---git--github)
1. [Gerenciamento de repositórios de código](#4---gerenciamento-de-reposit%C3%B3rios-de-c%C3%B3digo)
    1. [Política de Commits](#41---pol%C3%ADtica-de-commits)
    1. [Política de Branches](#42---pol%C3%ADtica-de-branches)
    1. [Utilização das Branches](#43---utiliza%C3%A7%C3%A3o-das-branches)
    1. [Política de aprovação](#44---pol%C3%ADtica-de-aprova%C3%A7%C3%A3o)
    1. [Uso das issues](#45---uso-das-issues)
1. [Gerenciamento repositórios de documentação](#5---gerenciamento-reposit%C3%B3rios-de-documenta%C3%A7%C3%A3o)
    1. [Política de Commits](#51---pol%C3%ADtica-de-commits)
    1. [Política de Branches](#52---pol%C3%ADtica-de-branches)
    1. [Versionamento do documento](#53---versionamento-do-documento)
1. [Monitoramento e controle](#6---monitoramento-e-controle)
1. [Referências](#7---refer%C3%AAncias)

## 1 - Introdução

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Neste documento, será descrito o planejamento dos principais itens relevantes em relação a Gerência de Configuração do Projeto. Objetiva-se por meio deste, definir as Políticas de Configuração do projeto, que serão utilizadas ao longo do desenvolvimento e manutenção do mesmo.

## 2 - Item de configuração

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Um item de configuração é um artefato produzido no projeto que necessite de gerenciamento (itSMF, 2002). Portanto, para determinar quais ferramentas serão utilizadas e métodos de versionamento, determina-se quais serão os artefatos que se tornarão itens de configuração.
Para o contexto deste projeto, serão considerados dois principais itens de configuração a serem mantidos:

* **Documentos**: Arquivos em texto contendo planejamentos, relatórios de reunião, descrição do produto e projeto e outros semelhantes.
* **Código**: É um dos artefatos resultantes da execução deste projeto, sendo composto por conjunto de arquivos texto, que conterão código de uma ou mais linguagens de programação, HTML ou CSS.

## 3 - Ferramentas

### 3.1 - Chef + Chake + Vagrant + Virtual Box

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Para configuração automatizada do ambiente de desenvolvimento foram utilizadas três ferramentas em conjunto, sendo elas: Chef, Chake e Vagrant. Foi construído um 'cookbook' chef com algumas receitas para configuração direta do ambiente. Essas receitas quando executadas realizam a instalação e configuração de um ambiente de desenvolvimento Python, com utilização do VirtualEnv. Além disso, as receitas configuram nas máquinas os pacotes e arquivos necessários para utilização do Django e Django-rest. Por fim, as receitas Chef instalam o Postgres e preparam a máquina para sua utilização como base de dados principal.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Uma vez que, para configuração das ferramentas acima citadas é necessário a instalação de diversos pacotes e dependências, é interessante que os desenvolvedores consigam utilizar, para desenvolvimento, um ambiente à parte que não comprometa a integridade e nem polua os sistemas dos membros do time. Sendo assim, são utilizadas para desenvolvimento máquinas virtuais gerenciadas através do Vagrant, utilizando para tal o Virtual Box.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A criação das máquinas virtuais utilizando o Vagrant é bastante simples e demanda apenas uma linha de comando, já que o arquivo de configuração do Vagrant já está editado com as devidas configurações. Com a máquina virtual criada e 'rodando', é utilizado o Chake para execução das receitas 'remotamente' dentro da VM. O Chake funciona exatamente como uma abstração do ChefServer e permite que receitas possam ser executadas em hosts remotamente, bastando para tal, apenas realizar as corretas configurações deste.

### 3.2 - Travis CI

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A ferramenta web **Travis CI** será utilizada no projeto para integração contínua nos repositórios do GitHub, e será configurada nas <i>branch</i> <i>devel</i> e <i>master</i> do repositório de desenvolvimento.

### 3.3 - Git / GitHub

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;O Git será a ferramenta utilizada para controle de versões e gerenciamento do código produzido e da própria documentação inerente ao código, a qual será armazenada na estrutura de uma Wiki.
Para hospedagem do código fonte, documentações e outros itens do projeto será utilizado um repositório no Github.

## 4 - Gerenciamento de repositórios de código

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Serão mantidos dois repositórios principais no Github: 
* O [Oficial](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/) mantido junto a organização da Faculdade Gama no Github para projetos desenvolvidos pelas disciplinas de Gestão de Portfólio e Projetos de Software e Métodos de Desenvolvimento de Software.
* O repositório de suporte ao projeto criado dentro da organização [PlataformaJogosUnB](https://github.com/PlataformaJogosUnB), onde serão mantidos arquivos de configuração de ambientes de desenvolvimento e integração, arquivos de prototipagem.

### 4.1 - Política de Commits

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Os commits realizados no repositório do projeto deverão seguir o padrão definido abaixo:
- Mensagem do commit em inglês, com verbo no infinitivo indicando o propósito do commit.
- Ao commitar utilizar-se da linha de comando $git commit -s

### 4.2 - Política de Branches

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A branch <i>devel</i> será sempre atualizada a partir da branch master deste repositório. As branchs de desenvolvimento das funcionalidades deverão ser criadas sempre a partir da branch <i>devel</i>. Uma vez que as funcionalidades estejam concluídas deve ser aberto o Pull Request para a branch <i>devel</i>.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A integração contínua será configurada nas <i>branches devel</i> e <i>master</i>, e os Pull Requests só serão integrados à elas uma vez que as <i>builds</i> estejam passando.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Nos pontos de entrega, será aberto um "Pull Request" da branch <i>devel</i> para a branch <i>master</i> do repositório oficial. Desta forma visa-se garantir a estabilidade da branch master do repositório oficial, que será utilizada para deploy automatizado da aplicação.

![Política de Branch](release1/imagem/politica_de_branch.png)

### 4.3 - Utilização das Branches

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sempre que uma equipe de desenvolvimento for começar a trabalhar em algum Caso de Uso ou História de Usuário, deve-se criar a <i>branch</i> a partir da <i>master</i>, com o padrão definido abaixo:

#### Padrão para Casos de Uso:
- Nome da branch iniciada com UCX, onde X é o número de identificação do Caso de Uso. Em seguida o nome do Caso de Uso, com palavras em minúsculo e separadas por underline.
- Ex: UC10_buscar_jogo

#### Padrão para Histórias de Usuário:
- Nome da branch iniciada com USX, onde X é o número de identificação da História de Usuário. Em seguida o nome da História de Usuário, com palavras em minúsculo e separadas por underline. Para Histórias Técnicas deve-se aplicar o mesmo padrão, porém substituindo USX por TSX, sendo X o número de identificação da História Técnica.

- Ex: US10_avaliar_jogo
- Ex: TS3_refatorar_classe_jogo

### 4.4 - Política de aprovação

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Para que o "Pull Request" das funcionalidades seja devidamente aceito, esta deve estar devidamente testada e conforme os padrões de commit e estilo de código. Além disso, a <i>build</i> da Integração Contínua deve estar "passando" para tal funcionalidade.

### 4.5 - Uso das Issues

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Durante a segunda release, deverão ser utilizadas issues para mapear as demandas das Histórias de Usuário, de modo que cada issue deve ser identificada com <i>labels</i> que facilitem o seu mapeamento com as Histórias. Haverão <i>labels</i> para cada história desenvolvida, e além destas haverão as seguintes label padrão:

* Bug;
* Documentation;
* Software configuration Management;
* Extras;

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Desta forma, por exemplo, caso uma issue esteja mapeando um bug relacionado à História **Inserir Jogo**, deve adicionar à ela as tags **bug** e **Inserir Jogo**.

## 5 - Gerenciamento repositórios de documentação

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A documentação do projeto ficará armazenada no repositório do projeto, entretanto serão distintos, pois este ficará no repositório chamado de [Plataforma UnB Games/wiki](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki).

### 5.1 - Política de Commits

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Os commits realizados no repositório do projeto deverão seguir o padrão definido abaixo:
- Mensagem do commit em inglês, com verbo no infinitivo indicando o propósito do commit.
- Ao commitar utilizar-se da linha de comando $git commit -s

### 5.2 - Política de Branches

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A <i>branch master</i> será sempre utilizada para manter os documentos. Não há restrições quanto a criação novas <i>branches</i> para propósitos de edição, adição ou exclusão de artefatos. Deve-se saber que contribuidores externos sem permissão de escrita no repositório, devem submeter um <i>merge request</i> a partir de um repositório <i>fork</i>.

### 5.3 - Versionamento do documento

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Deve-se manter uma tabela de histórico no topo de cada documento elaborado, esta tabela possibilitará descobrir quais alterações foram feitas no documento e quem foi o autor destas. A tabela de histórico deve ser no seguinte padrão baseado nos templates de RSC (2001):

|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|DIA/MÊS/ANO que foi realizada a alteração|Versionamento do documento, seguindo o padrão **0.X**,**1.X**, **2.X**, **...**, **N.X** no qual muda-se de versão quando há alterações substanciais no artefato desde sua versão N.0|Descreve qual seção foi modificada ou qual alteração foi feita no artefato|Nome do autor/responsável pela alteração|

## 6 - Monitoramento e controle

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A equipe de gerenciamento do projeto deverá manter sobre revisão constante todos os artefatos produzidos para verificar se estão de acordo com o que foi estabelecido neste planejamento. Caso alguma política tenha sido violada, ou o não seguimento dos padrões aqui estabelecidos, o responsável será notificado e deverá corrigir imediatamente para manter a padronização nos itens de configuração.

## 7 - Referências

itSMF.  International:    IT  Service  Management,  an  introduction.  London:  Van  Haren Publishing, 2002.
RSC. Rational Software Corporation. Templates em HTML. 2001. Acessado em: 24 de Março de 2017. Disponível em: http://www.funpar.ufpr.br:8080/rup/webtmpl/index.htm.
