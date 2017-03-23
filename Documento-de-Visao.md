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
[7. Requisitos Não Funcionais](#7-requisitos-não-funcionais)  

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