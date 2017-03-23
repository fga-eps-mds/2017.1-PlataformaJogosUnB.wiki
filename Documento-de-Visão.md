----------
## Histórico de Revisões
| Data | Versão | Descrição | Autores |
|:----:|:------:|:---------:|:-------:|
| 18/03/2017 | 1.0 | Primeira versão do documento | Varley Silva |
| 19/03/2017 | 1.2 | Revisão e correções até o tópico 3.5 | Ícaro Pires, Victor Leite |
| 20/03/2017 | 1.3 | Recursos do Produto | Rafael Bragança | 
| 20/03/2017 | 1.4 | Alternativas e Concorrência | Rafael Bragança, Victor Leite |
| 21/03/2017 | 1.5 | 3.3, 3.4.1, 3.4.2, 3.5.2 e 3.5.3 | Vinicius Lima, Rafael Bragrança, Victor Leite |  
| 21/03/2017 | 1.6 | Restrições e Faixas de Qualidade | Rafael Bragança, Vinicius Lima, João Robson, Letícia de Souza, Victor Leite |
| 21/03/2017 | 1.7 | 3.6 Principais Necessidades | Vinicius Lima, Rafael Bragança |
| 21/03/2017 | 1.8 | Adição das referências bibliográficas e requisito de desempenho | Varley Silva |
| 21/03/2017 | 1.9 | Resumo dos envolvidos e correções 3.4.2, 3.5.2 | Thiago Pereira | 
| 23/03/2017 | 2.0 | Revisão Final do Documento | Victor Leite, Ícaro Pires |

----------
## Sumário
[1. Introdução](#1-introdução)  
[2. Posicionamento](#2-posicionamento)  
[3. Descrição dos Envolvidos e dos Usuários](#3-descrição-dos-envolvidos-e-dos-usuários)  
[4. Visão Geral do Produto](#4-visão-geral-do-produto)  
[5. Recursos do Produto](#5-recursos-do-produto)  
[6. Restrições](#6-restrições)  
[7. Requisitos Não-Funcionais](#7-requisitos-não-funcionais)  

----------

### 1. Introdução

#### 1.1 Finalidade

<p align="justify">Este documento tem a finalidade de estabelecer uma visão geral sobre a plataforma de Jogos da UnB, esclarecendo suas características e informando quais necessidades ela propõe-se a suprir.

#### 1.2 Escopo

<p align="justify">Atualmente, a Universidade de Brasília possui duas matérias de desenvolvimento de jogos (as quais lidam totalmente com o processo produtivo do software, desde a concepção até a entrega): Introdução aos Jogos Eletrônicos, no campus Darcy Ribeiro, e Introdução ao Desenvolvimento de Jogos, na Faculdade do Gama.

<p align="justify">Nesse contexto, ao longo dos semestres, vários jogos foram desenvolvidos, tanto nessas disciplinas quanto para competições ou até mesmo por iniciativas dos alunos. Entretanto, durante todo esse período, dois problemas eram recorrentes após a entrega dos jogos: a falta de um destino final único para eles e ausência de estatísticas relacionadas ao seu uso e distribuição.

<p align="justify">Se fossem armazenadas, essas estatísticas poderiam ser usadas para trabalhos acadêmicos e planejamentos para melhorias nos jogos. No caso do destino dos jogos, que diversas vezes eram perdidos após o fim do semestre ou armazenados em dispositivos particulares ou em repositórios web, uma visibilidade maior e um local em comum para download facilitaria a busca por jogadores ou por qualquer interessado, permitindo uma distribuição e um armazenamento contínuo e organizado para os jogos.

<p align="justify">Dessa maneira, utilizando como referência softwares de distribuição digital já conhecidos, como  a <i>Steam</i> e o <i>Gog</i>, a <b>Plataforma de Jogos da UnB</b> tem como foco solucionar os problemas anteriormente citados, por meio de um ambiente virtual gratuito. No website, os desenvolvedores poderão ter seus jogos exibidos e baixados por qualquer pessoa, assim como as estatísticas relativas aos jogos poderão ser acessadas facilmente pela comunidade acadêmica.

#### 1.3 Referências Bibliográficas

GOG.com. _Policies and General Info_. Disponível em:
https://support.gog.com/hc/en-us/categories/201526109. Acesso em 18 de Março de 2017 às 20:47.

GITHUB.com. _Index_. Disponível em:
https://github.com. Acesso em 21 de Março de 2017 às 19:42.

STEAM.com. _About_. Disponível em:
http://store.steampowered.com/about/ . 21 de Março de 2017 às 19:42.

IBM.com. _Vision Document_. Disponível em:
http://www.ibm.com/support/knowledgecenter/SSYMRC_4.0.5/com.ibm.rational.rrm.help.doc/topics/r_vision_doc.html. 21 de Março de 2017 às 19:49.

FUNPAR.UFPR.br. _Visão_. Disponível em: 
http://www.funpar.ufpr.br:8080/rup/webtmpl/templates/req/rup_vision.htm. 21 de Março de 2017 às 19:51.

ORIGIN.com. _Store_. Disponível em:
https://www.origin.com/bra/pt-br/store. 21 de Março de 2017 às 19:53.

#### 1.4 Visão Geral

<p align="justify">Este documento explica as características e objetivos do software que será construído, deixando registradas informações acerca do que se espera do produto final em vários aspectos.

- Introduz o posicionamento do software frente ao problema, usuários e mercado; 
- Descreve mais detalhadamente a participação dos envolvidos, considerando seus perfis e necessidades; 
- E, por fim, dá uma visão geral do produto em si, englobando seus recursos, restrições e faixas de qualidade. 

### 2. Posicionamento

#### 2.1 Oportunidade de Negócios

<p align="justify">A produção de jogos na Universidade de Brasília vem aumentando gradativamente nos últimos semestres. Porém, como verificado nos semestres anteriores, não há um destino concreto estabelecido para os softwares produzidos, limitando e dificultando, assim, a divulgação, legado e disponibilização deles. Dessa forma, a Plataforma de Jogos da UnB visa auxiliar os alunos a divulgar os jogos desenvolvidos para conhecimento e download, estimular a comunidade a conhecer e, principalmente, jogar os softwares desenvolvidos.

#### 2.2 Descrição do Problema

<table style="width:100%">
  <tr>
    <td align="right"><b>O problema</b></td>
    <td align="left">a ausência de um local para  armazenar, disponibilizar para download e divulgar os jogos produzidos por algumas disciplinas da Universidade de Brasília</td>
  </tr>
  <tr>
    <td align="right"><b>que afeta</b></td>
    <td align="left">os alunos da UnB que desenvolvem jogos, a comunidade acadêmica e os demais interessados em jogos eletrônicos</td>
  </tr>
  <tr>
    <td align="right"><b>cujo impacto é</b></td>
    <td align="left">a dificuldade em encontrar e reunir os jogos produzidos, a falta de divulgação dos mesmos  e a consequente perda de jogos produzidos pelas disciplinas após o término do semestre</td>
  </tr>
  <tr>
    <td align="right"><b>uma boa solução seria</b></td>
    <td align="left">um ambiente web para hospedagem, divulgação e download dos jogos desenvolvidos.</td>
  </tr>
</table>

#### 2.3 Sentença de Posição do Produto

<table style="width:100">
  <tr>
    <td align="right"><b>Para</b></td>
    <td align="left">os alunos da UnB, comunidade acadêmica e demais interessados em jogos eletrônicos</td>
  </tr>
  <tr>
    <td align="right"><b>que</b></td>
    <td align="left">necessitam de um local adequado para armazenar, divulgar e buscar os jogos desenvolvidos nas disciplinas</td>
  </tr>
  <tr>
    <td align="right"><b>o</b></td>
    <td align="left"><b>Plataforma de Jogos da UnB</b> é uma plataforma web</td>
  </tr>
  <tr>
    <td align="right"><b>que</b></td>
    <td align="left">disponibiliza um ambiente de hospedagem e divulgação para downloads</td>
  </tr>
  <tr>
    <td align="right"><b>Diferente de</b></td>
    <td align="left">Github, Gitlab e/ou dispositivos pessoais de armazenamento</td>
  </tr>
  <tr>
    <td align="right"><b>Nosso produto</b></td>
    <td align="left">oferece uma forma prática de hospedar, divulgar e realizar downloads de jogos desenvolvidos na UnB.</td>
  </tr>
</table>

### 3. Descrição dos Envolvidos e dos Usuários

#### 3.1 Resumo dos Envolvidos

|Nome| Descrição | Responsabilidade| 
|----|-----------|-----------------|
|Equipe de Desenvolvimento|Estudantes da Universidade de Brasília da disciplina de Métodos de Desenvolvimento de Software.|Desenvolver, implementar e implantar o software descrito neste documento|
|Equipe de Gestão do Projeto| Estudantes da Universidade de Brasília da disciplina de Gestão de Portfólios e Projetos de software.| Gerenciar o desenvolvimento do software, identificando possíveis problemas e apontando caminhos e soluções.|
|Clientes| Professores envolvidos com o desenvolvimento de jogos dentro da Universidade| Requisitar as funcionalidades do projeto, e vislumbrar seu escopo.

#### 3.2 Resumo dos Usuários

|Nome  |Descrição|
|:----:|---------|
|Administrador da plataforma|Pessoa que fará o upload dos jogos na Plataforma, divulgando-o e disponibilizando-o para download, e verificará a submissão de novos jogos na plataforma.|
|Comunidade Acadêmica|Alunos de graduação ou pós-graduação, professores envolvidos nas disciplinas de desenvolvimento de jogos e orientadores de trabalhos acadêmicos, que poderão utilizar a plataforma como ferramenta e/ou as estatísticas geradas por ela.|
|Comunidade|Pessoas que irão realizar o download dos jogos. Poderão contribuir com os jogos caso desejem, já que o repositório (Git) dos jogos estará disponível.|
|Desenvolvedor e/ou interessado em Jogos eletrônicos|Pessoa responsável pela correção de falhas nos jogos (“bugs”),  pelo melhoramento desses ao longo do tempo e/ou subsequente requisição para upload.

#### 3.3 Ambiente de Usuário

<p align = "justify"> O software será uma plataforma web responsiva que irá se adaptar a tamanhos de tela, ou seja, o usuário poderá acessar a plataforma pela maioria dos computadores, tablet ou smartphones que possuam um navegador compatível e acesso à internet. Embora o acesso não seja restrito a um único tipo de dispositivo, o usuário tirará mais proveito quando o fizer através de um desktop ou notebook que tenha suporte aos sistemas operacionais Windows, Linux ou MacOS, já que os jogos só poderão ser instalados nesses ambientes.

#### 3.4 Perfis dos Envolvidos

##### 3.4.1 Equipe de Gestão de Projeto

<table>
<tr>
 <th>Representantes</th> 	
	<td>Arthur Temporim<br> Artur Bersan<br> Eduardo Nunes<br> Marcelo Ferreira<br>Matheus Miranda<br></td> 
</tr>
<tr>
 <th>Descrição</th> 	
	<td>Gerentes de Projeto </td> 
</tr>
<tr>
 <th>Tipo</th> 	
	<td>Estudantes da Universidade de Brasília da disciplina de Gestão de Portfólio e Projetos de Software</td> 
</tr>
<tr>
 <th>Respondabilidades</th> 	
	<td> Realizar o planejamento, monitorar e controlar o projeto,  resolver conflitos e auxiliar a equipe de desenvolvimento.<br></td> 
</tr>
<tr>
 <th>Critérios de Sucesso</th> 	
	<td>Manter a equipe com foco nas atividades a serem desenvolvidas, garantindo o cumprimento do planejamento e das metodologias de software escolhidas a fim de entregar um produto final que atenda as necessidades do cliente e que possua padrões altos de qualidade de software.<br></td> 
</tr>
<tr>
 <th>Envolvimentos</th> 	
	<td>Alto<br></td> 
</tr>
<tr>
 <th>Comentários/problemas</th> 	
	<td>O desafio em gerenciar um projeto com clientes para que obtenha sucesso na aplicação.<br></td> 
</tr>
</table>

##### 3.4.2 Equipe de Desenvolvimento 

<table>
<tr>
 <th>Representantes</th> 	
	<td>Ícaro Aragão<br> João Robson Martins<br> Letícia de Souza<br> Rafael Bragança<br>Thiago Pereira<br> Varley Silva<br>Victor Leite<br> Vinicius Lima
</tr>
<tr>
 <th>Descrição</th> 	
	<td>Desenvolvedores</td> 
</tr>
<tr>
 <th>Tipo</th> 	
	<td>Estudantes da Universidade de Brasília, do campus do Gama matrículas na disciplina de MDS (Métodos de Desenvolvimento de Software).</td> 
</tr>
<tr>
 <th>Respondabilidades</th> 	
	<td> Desenvolver, implementar, testar e implantar a aplicação.<br></td> 
</tr>
<tr>
 <th>Critérios de Sucesso</th> 	
	<td>Realização de todo o projeto, atendendo as exigências do cliente no prazo estipulado.<br></td> 
</tr>
<tr>
 <th>Envolvimentos</th> 	
	<td>Alto<br></td> 
</tr>
<tr>
 <th>Comentários/problemas</th> 	
	<td>O desafio de lidar com novas tecnologias para a construção de uma plataforma web, incluindo também as utilizadas para auxiliar na gestão do projeto. Além do desafio de cumprimento dos prazos estabelecidos e padrões de qualidade de código.<br></td> 
</tr>
</table>

##### 3.4.3 Gerenciadores da Plataforma de Jogos da UnB 

<table>
<tr>
 <th>Representantes</th> 	
	<td> Edson Alvez da Costa Junior<br> Matheus Faria
</tr>
<tr>
 <th>Descrição</th> 	
	<td>Professores que trabalham orientando os alunos nas matérias relacionadas a jogos.</td> 
</tr>
<tr>
 <th>Tipo</th> 	
	<td>Clientes especialistas em programação e mais especificamente em programação para games.</td> 
</tr>
<tr>
 <th>Respondabilidades</th> 	
	<td> Designar os principais requisitos e as informações para elaboração do software<br></td> 
</tr>
<tr>
 <th>Critérios de Sucesso</th> 	
	<td>Ao final do processo, ter disponível uma plataforma que possa ser utilizada para hospedar jogos dos alunos e a partir deles, obter estatísticas e disponíveis para download.<br></td> 
</tr>
<tr>
 <th>Envolvimentos</th> 	
	<td>Alto<br></td> 
</tr>
<tr>
 <th>Comentários/problemas</th> 	
	<td>Expectativa de que todas as equipes envolvidas no projeto consigam realizar suas partes<br></td> 
</tr>
</table>

#### 3.5 Perfis dos Usuários 
##### 3.5.1 Desenvolvedores de jogos da UnB 

<table>
<tr>
 <th>Representantes</th> 	
	<td> Alunos
</tr>
<tr>
 <th>Descrição</th> 	
	<td>Pessoas que desenvolvem jogos na UnB</td> 
</tr>
<tr>
 <th>Tipo</th> 	
	<td>Usuário que tem conhecimentos suficientes na área de desenvolvimentos de jogos</td> 
</tr>
<tr>
 <th>Respondabilidades</th> 	
	<td> Desenvolver jogos, disponibilizar informações dos jogos para serem adicionados e divulgados na plataforma.<br></td> 
</tr>
<tr>
 <th>Critérios de Sucesso</th> 	
	<td>Ter seus jogos disponibilizados na plataforma<br></td> 
</tr>
<tr>
 <th>Envolvimentos</th> 	
	<td>Alto<br></td> 
</tr>
<tr>
 <th>Comentários/problemas</th> 	
	<td>Falta de um destino final adequado aos jogos produzidos e consequentemente ausência de uma devida divulgação  e distribuição.<br></td> 
</tr>
</table>

##### 3.5.2 Comunidade Acadêmica 
<table>
<tr>
 <th>Representantes</th> 	
	<td> Professores dos cursos de Engenharia de Software, Ciência da Computação, Engenharia de Computação, de Música e de Desenho Industrial.
</tr>
<tr>
 <th>Descrição</th> 	
	<td>Visitantes da plataforma interessados na coleta de informações e dados para fins acadêmicos; professores do curso de Música que orientam alunos no desenvolvimento de trilhas sonoras disponibilizadas na plataforma; professores do curso de Desenho Industrial que orientam alunos no desenvolvimento da arte exibida nos jogos. </td> 
</tr>
<tr>
 <th>Tipo</th> 	
	<td>Usuários que desejam utilizar os dados gerados para a produção de artigos ou pesquisas científicas.</td> 
</tr>
<tr>
 <th>Respondabilidades</th> 	
	<td> Obter os dados estatísticos do software.<br></td> 
</tr>
<tr>
 <th>Critérios de Sucesso</th> 	
	<td>Obtenção dos dados de forma clara e coesa para análise futura.<br></td> 
</tr>
<tr>
 <th>Envolvimentos</th> 	
	<td>Baixo<br></td> 
</tr>
<tr>
 <th>Comentários/problemas</th> 	
	<td>Ausência de uma coleta de dados organizada e de fácil acesso para análise estatística.<br></td> 
</tr>
</table>

##### 3.5.3 Usuários Visitantes da Plataforma 

<table>
<tr>
 <th>Representantes</th> 	
	<td> Comunidade de jogadores (gamers)
</tr>
<tr>
 <th>Descrição</th> 	
	<td>Visitantes da plataforma interessados em jogos</td> 
</tr>
<tr>
 <th>Tipo</th> 	
	<td>
Usuários que desejam fazer download de jogos grátis desenvolvidos por alunos da comunidade acadêmica da UnB.
</td> 
</tr>
<tr>
 <th>Respondabilidades</th> 	
	<td> Fazer o download de jogos, feedback dos jogos.<br></td> 
</tr>
<tr>
 <th>Critérios de Sucesso</th> 	
	<td>Realizar o download e instalação do jogo no seu computador pessoal de maneira rápida e eficaz.<br></td> 
</tr>
<tr>
 <th>Envolvimentos</th> 	
	<td>Alto<br></td> 
</tr>
<tr>
 <th>Comentários/problemas</th> 	
	<td>Baixa diversidade de jogos disponíveis para download.<br></td> 
</tr>
</table>

##### 3.5.4 Usuários Desenvolvedores

<table>
<tr>
 <th>Representantes</th> 	
	<td> Comunidade com conhecimentos de programação.
</tr>
<tr>
 <th>Descrição</th> 	
	<td>Pessoas com conhecimento na área de programação que queiram contribuir com a melhoria de jogos da plataforma</td> 
</tr>
<tr>
 <th>Tipo</th> 	
	<td> Usuário que tem conhecimentos suficientes na área de desenvolvimentos de jogos
</td> 
</tr>
<tr>
 <th>Respondabilidades</th> 	
	<td> Reportar falhas (“bugs”) encontradas nos jogos cadastrados na plataforma e realizar requisição para upload da versão melhorada.<br></td> 
</tr>
<tr>
 <th>Critérios de Sucesso</th> 	
	<td>Correção de falhas (“bugs”) de um jogo ser aceita pelo administrador<br></td> 
</tr>
<tr>
 <th>Envolvimentos</th> 	
	<td>Baixo<br></td> 
</tr>
<tr>
 <th>Comentários/problemas</th> 	
	<td>Possível dificuldade de compreensão do código escrito<br></td> 
</tr>
</table>

#### 3.6 Usuários Desenvolvedores 

|Necessidade |Solução atual| Solução proposta|
|------------|-------------|-----------------|
|Disponibilizar os jogos desenvolvidos pelos alunos da UnB para uso do público geral.| O possível cliente deve procurar pelo repositório do jogo, fazer o download e compilar o código, e caso haja dependências, ele deve resolvê-las|Empacotar os jogos para as mais diversas plataformas (windows, .rpm, .deb e etc) e disponibilizar esses jogos em uma plataforma.|
|Recuperar os jogos desenvolvidos pelos alunos da UnB e fornecê-los como base de estudos ou projetos para contribuição.|O possível aluno/contribuidor raramente sabe da existência desses projetos.| Disponibilizar os jogos com um fácil acesso ao repositório e contato com o desenvolvedor.|
|Divulgar os jogos desenvolvidos pelos alunos da UnB.|Não existe divulgação.|Disponibilizar uma breve descrição dos jogos e um vídeo na plataforma.|
|Reportar novos bugs encontrados pelos usuários.| O usuário entra em contato com o e-mail do desenvolvedor e reportar o bug encontrado.|O usuário reportaria o bug na plataforma e já seria mapeado como issue.|
|Disponibilizar dados sobre a plataforma e permitir um gerenciamento de conteúdos pelo administrador do sistema.|Não há disponibilização desses dados.|O sistema irá disponibilizar uma API e permitirá que o sistema seja gerenciado pelo administrador do sistema.|
|Ter confiabilidade nos arquivos fornecidos para download, garantido que não existem vírus, malwares ou qualquer software malicioso que possa danificar o computador dos usuários.|Não se aplica.|Utilização de Softwares de Terceiros para aplicação de verificação antes de cada pedido de Download.|
|Permitir acesso de usuários avançados diretamente aos dados (por meio de uma API).|Não se aplica.|Configurar uma API capaz de fornecer acesso há usuários sem a necessidades de acessar o sistema por meio de um browser.|

#### 3.7 Alternativas e Concorrência

##### 3.7.1 Repositórios do Github

![Github](imagem/github_page.png.format_image)

<p align="justify">O Github é uma plataforma web, open source, das mais utilizadas para versionamento e desenvolvimento conjunto de software. Com ele, pode-se realizar, de forma gratuita, upload de arquivos, documentos e conteúdos de projetos para um repositório remoto, permitindo um melhor controle e gestão de versões. Atualmente, depois de desenvolvidos, uma parte dos jogos é deixada disponível para a comunidade apenas através de forges como o git.

<p align="justify">Dessa forma, os jogos não adquirem grande visibilidade porque, no geral, ela é utilizada apenas por desenvolvedores e similares. Outro ponto a se considerar é a falta de praticidade para encontrar, baixar e instalar os jogos desenvolvidos, visto que é necessário muito conhecimento técnico além de que os jogos não ficam centralizados de forma que a navegação entre eles seja uma tarefa simples.

<p align="justify">A <b>Plataforma de Jogos UnB</b> proporcionará um ambiente específico para os jogos, de fácil navegação e utilização, permitindo o download rápido e interativo dos instaladores dos jogos para os mais diversos usuários, tanto desenvolvedores como qualquer usuário interessado em jogos eletrônicos.

##### 3.7.2 GOG

![GOG.COM](imagem/gog_page.png.format_image)

<p align="justify">O GOG.com é uma plataforma de distribuicao digital de jogos e filmes. A plataforma disponibiliza um grande acervo que os usuários podem baixar diretamente nos seus computadores.

<p align="justify">Diferentemente do GOG, a <b>Plataforma de Jogos UnB</b> disponibilizará gratuitamente todos os jogos, além de divulgar os repositórios oficiais dos jogos disponibilizados para exploração dos códigos-fonte.. Embora possua alguns jogos gratuitos, não apresenta uma real concorrência à proposta que a <b>Plataforma de Jogos UnB</b> oferece, visto que essa possui proximidade com a comunidade acadêmica e maior facilidade de inserção de jogos criados, incentivando a produção local (interna ao ambiente acadêmico).

##### 3.7.3 Steam

![Steam](imagem/steam_page.png.format_image)

<p align="justify">A Steam é uma das maiores plataformas de distribuição digital de jogos digitais em atuação no mercado. Possui uma vasta biblioteca com opções diversas de gêneros, além de proporcionar conectividade entre os usuários para modo de jogo em multijogador. 

<p align="justify">Seu foco está nos grandes títulos do mercado mas também disponibiliza alguns jogos de forma gratuita. Sobre a interface, ela possui diversos elementos que podem dificultar a interação com o usuário. 

<p align="justify"><b>A Plataforma de Jogos UnB</b> será "limpa", visualmente, e direta, proporcionando ao usuário uma interação fácil e completa. Outra diferença do sistema é a proximidade com os desenvolvedores, possibilitando fácil inserção dos jogos na plataforma.

### 4. Visão Geral do Produto

#### 4.1 Perspectiva do Produto

<p align="justify">O sistema irá oferecer uma maneira gratuita para que os alunos da UnB tenham seus jogos disponibilizados na internet. Assim, esperamos oferecer para a comunidade download gratuito de jogos desenvolvidos no ambiente acadêmico da UnB de forma prática e eficiente.

#### 4.2 Resumo dos Recursos

| Benefícios para o Cliente | Recurso de Suporte |
|---------------------------|--------------------|
| Local fácil e prático de manter seus jogos | Site online 7 dias da semana, 24 horas por dia. |
| Divulgação do jogo de forma gratuita na internet | Uma vez hospedado no servidor, o jogo fica disponível para download de forma gratuita e ilimitada. |
| Os usuários podem identificar e reportar bugs | Os bugs encontrados pelos usuários, nos jogos, podem ser reportados através da página do jogo na aplicação, possibilitando uma correção mais eficiente de erros por parte do desenvolvedor. |
| Possibilidade aos usuários de avaliar e comentar jogos | Os usuários que baixarem os jogos poderão dar um feedback através de comentários e rating, fazendo com que o desenvolvedor tenha noção da aceitação do público. |

### 5. Recursos do Produto

<p align="justify">O sistema oferece as seguintes funcionalidades ao usuário:

- **Download do jogo**: Essa funcionalidade permite ao usuário realizar o download do jogo desejado.
- **Comentar jogo**: Essa funcionalidade permite ao usuário comentar na página de um jogo específico, desde que o mesmo faça login em uma conta do Facebook. 
- **Avaliar jogo**: Essa funcionalidade permite ao usuário avaliar um jogo específico.  
- **Filtrar jogos**: Essa funcionalidade permite ao usuário filtrar jogos por gênero ou relevância.
- **Buscar jogos**: Essa funcionalidade permite ao usuário filtrar jogos por gênero ou relevância.
- **Reportar bugs**: Essa funcionalidade permite ao usuário informar aos desenvolvedores a presença de bugs no jogo.

| Recursos | Benefícios |
|----------|------------|
| Login de usuário | Facilita o procedimento de login do usuário através de uma conta do facebook já existente. |
| Download do jogo | Com um simples clique na opção de sistema operacional, o usuário poderá baixar o jogo desejado. |
| Comentar jogo | Permite ao usuário deixar seu comentário em relação a um jogo específico. |
| Avaliar jogo | Permite ao usuário avaliar um jogo de forma positiva ou negativa através de um simples clique. |
| Filtrar jogos | O usuário conseguirá encontrar os jogos desejados de maneira mais fácil e rápida utilizando os filtros de pesquisa. |
| Reportar bugs | O usuário, ao perceber algum bug no jogo, conseguirá informar aos desenvolvedores para que as devidas correções sejam feitas. |

### 6. Restrições

#### 6.1 Restrições de Design

<p align="justify">O sistema não apresentará integração online entre a aplicação e os jogos desenvolvidos, quanto a execução desses, devido a complexidade de implementação e necessidade de conexão constante com a internet, embora seja necessário conexão com a internet para uso da plataforma.

#### 6.2 Restrições Externas

<p align="justify">O software terá um limite de capacidade de suporte a uma determinada quantidade de downloads e de jogos armazenados pelo servidor utilizado para manter o website. Deverá também seguir as políticas da rede interna da UnB.

#### 6.3 Restrições de Implementação

<p align="justify">O sistema será desenvolvido em Python 3, auxiliado pelo framework web de código aberto Django, que é baseado no padrão de desenvolvimento “MTV” (Model - Template - View).

### 7. Requisitos Não-Funcionais

#### 7.1 Requisitos do Sistema

<p align="justify">A aplicação deve possibilitar acesso através de navegadores web atuais (Chrome, Firefox, Explorer), sendo necessário a conectividade à internet para acessá-la.

#### 7.2 Requisitos de Design

<p align="justify">É necessário que a aplicação possibilite uma interação do usuário de forma prática e intuitiva. Para isso o sistema contará com uma interface limpa e de fácil compreensão por parte do usuário.

#### 7.3 Requisitos de Portabilidade

<p align="justify">Não será possível definir, inicialmente, a portabilidade do software entre servidores Linux, Windows ou outros. Será possível, no entanto, garantir a portabilidade entre servidores Linux de distribuições diferentes.

#### 7.4 Requisitos de Segurança

<p align="justify">A arquitetura projetada deve garantir o sigilo dos dados dos usuários, bem como prover a verificação de possíveis softwares maliciosos nos jogos hospedados.

#### 7.5 Requisitos de Desempenho

<p align="justify">O sistema deverá retornar uma nova página para o usuário em menos de 5 segundos (caso o usuário tenha acesso constante à internet), de forma a possibilitar uma navegação pelo site de maneira agradável, fazendo com que o usuário tenha curiosidade de explorar o serviço e consequentemente conhecer novos jogos.

