----------
## Histórico  de Revisões

| Data | Versão | Descrição | Autores |
|:----:|:------:|:---------:|:-------:|
| 21/03/2017 | 1.0 | Abertura do documento | Varley Silva |
| 23/03/2017 | 1.1 | Adição do índice e dos tópicos 1, 2 e 3 | Letícia e Varley |
| 23/03/2017 | 1.2 | Início da elaboração do tópico 8 | Ícaro e Vinícius |
| 23/03/2017 | 1.3 | Início da elaboração do tópico 6 | João e Letícia |
| 24/03/2017 | 1.4 | Adição do tópico 5, revisão no diagrama de casos de uso e adição do sub-tópico 2.4 | Varley |
| 24/03/2017 | 1.5 | Início da elaboração do tópico 7 | Thiago |
| 26/03/2017 | 1.6 | Adição do tópico 6 | Victor |
| 26/03/2017 | 1.7 | Ajustes no tópico 7 | Letícia |
| 27/03/2017 | 1.8 | Descrição dos casos de uso | Letícia e Victor |
| 27/03/2017 | 1.9 | Ajustes e Revisão do tópico 8 | Letícia e Victor |
| 27/03/2017 | 2.0 | Ajuste revisão do tópico 4.3 | Rafael |
| 28/03/2017 | 2.1 | Ajuste e revisão dos tópicos 2.2 e 4.1 | Varley |
| 28/03/2017 | 2.2 | Reelaboração do tópico 7 (tamanho e desempenho) | Ícaro e João |
| 28/03/2017 | 2.3 | Reelaboração do tópico 8 ((Qualidade) e complemento do tópico 7 (tamanho e desempenho)) | Ícaro |
| 31/03/2017 | 2.4 | Revisões gerais| Thiago |
-----------

## Sumário
[1. Introdução](#1-introdução)  
[2. Representação da Arquitetura](#2-repressentação-da-arquitetura)  
[3. Metas e Restrição da Arquitetura](#3-metas-e-restrição-da-arquitetura)  
[4. Visão de Casos de Uso](#4-visão-de-casos-de-uso)  
[5. Visão Lógica](#5-visão-lógica)  
[6. Visão-de-implementação](#6-visão-de-implementação)  
[7. Tamanho e Desempenho](#7-tamanho-e-desempenho)  
[8. Qualidade](#8-qualidade)


----------

### 1. Introdução

#### 1.1 Finalidade

<p align="justify">Este documento apresenta uma visão geral e abrangente da arquitetura do sistema, além de utilizar uma série de visões arquiteturais diferentes para ilustrar os diversos aspectos do sistema. Sua intenção é capturar e transmitir as decisões significativas do ponto de vista da arquitetura que foram tomadas em relação ao sistema e trazer uma melhor compreensão dos requisitos e forma do projeto.

#### 1.2 Escopo

<p align="justify">A Plataforma de Jogos da UnB  tem como foco solucionar problemas enfrentados pelos alunos e professores da UnB relacionados às disciplinas de desenvolvimento de jogos, os quais são entregues ao final da disciplina. Dentre os problemas atualmente enfrentados, temos a ausência de um local ideal para disponibilização desses jogos e a consequente falta de divulgação dos mesmos. Dessa forma, este documento rege os paradigmas arquiteturais que serão aplicados no software, além de dar uma visão abrangente do comportamento da Plataforma de Jogos da UnB, explorando seus aspectos e peculiaridades, explicitando as tecnologias utilizadas e também auxiliará na objetividade do desenvolvimento.

#### 1.3 Definições, acrônimos e abreviações

<p align="justify">


#### 1.4 Referências

FUNPAR.UFPR.com. Artefato: Documento de Arquitetura de Software. Disponível em:
http://www.funpar.ufpr.br:8080/rup/process/artifact/ar_sadoc.htm. Acesso em 23 de Março de 2017 às 09:07.

DOCS.DJANGOPROJECT.com. FAQ: General. Disponível em:
https://docs.djangoproject.com/en/1.10/faq/general/#django-appears-to-be-a-mvc-framework-but-you-call-the-controller-the-view-and-the-view-the-template-how-come-you-don-t-use-the-standard-names. Acesso em 23 de Março de 2017 às 10:54.

GITHUB.com. Padrões Arquiteturais MVC x Arquitetura do Django. Disponível em:
https://github.com/fga-gpp-mds/00-Disciplina/wiki/Padrões-Arquiteturais---MVC-X-Arquitetura-do-Django. Acesso em 23 de Março de 2017 às 10:55.

TUTORIALSPOINT.com. Django Overview. Disponível em:
https://www.tutorialspoint.com/django/django_overview.htm. Acesso em 23 de Março de 2017 às 11:20.  

DEPLOYMENT DIAGRAMS. Disponível em:
<https://www.ibm.com/support/knowledgecenter/SS5JSH_9.5.0/com.ibm.xtools.modeler.doc/topics/cdepd.html> . Acesso em 23/03/2017 às 23:30.

FUNDAMENTOS DE DJANGO: MINI CURSO GRATUITO.Disponível em: <https://pt.slideshare.net/CursosDevcode/fundamentos-dj-45913014>. Acesso em 23/03/2017

#### 1.5 Visão Geral

<p align="justify">Este documento contém detalhes técnicos a respeito do software a ser construído, tornando evidentes os problemas que levaram a criação do software e as soluções encontradas. A organização do documento se dá dessa forma: inicialmente irá demonstrar a representação da arquitetura, metas e restrições, visão de casos de usos, visão lógica, visão de implantação, visão de implementação, visão de dados, tamanho e desempenho e, por fim, a qualidade.

### 2. Representação da Arquitetura

<p align="justify">A  arquitetura utilizada será o MTV, própria do Django e aderente ao MVC. De acordo com o Django Book, o Django segue o padrão MVC suficientemente para ser considerado um framework MVC. Além disso, utilizaremos o React.js, uma biblioteca JavaScript para construir interfaces, o que irá colaborar com a construção de componentes testáveis e conexos.
	Funcionamento do MTV:
O MTV separa o projeto estruturalmente em três partes:

- Model
- Template
- View  

![Arquitetura MVT](imagem/arquiteturaMVT.png)
<center> <strong>Imagem 1 - </strong> Diagrama do funcionamento do MTV </center>
<center> Fonte: Fundamentos de Django: Mini curso gratuito </center>


#### 2.1 Model

<p align="justify">As models do MVC e do MTV possuem responsabilidades equivalentes. Cada classe da Model se compara a uma tabela do banco de dados, enquanto as instâncias dessas classes, representam os registros dessas tabelas. Para adicionar valores ao banco, é necessário apenas defini-los nas variáveis correspondentes. Nesta camada se encontram especificações a respeito dos dados (como validar, acessar, comportamentos e as relações entre os dados).

#### 2.2 View

<p align="justify">Tendo como base a documentação do Django, a view descreve os dados que serão apresentados ao usuário. Não necessariamente a aparência dos dados, mas quais dados serão apresentados. A view descreve os dados que você (usuário) vê, não como você vê.
Dessa forma, no Django, uma "view" é a  função de callback do Python (retorno de chamada para uma URL em particular), que descreve quais dados serão apresentados (despache/renderização dos displays). Além de ser a camada que aplica as regras de negócios. Enfim, toda parte de controle.

#### 2.3 Template

<p align="justify">O template é um arquivo HTML mesclado com Django Template Language (Linguagem de Template do Django -  DTL). Essa camada tem como função retornar para o usuário a interface visual do programa, que poderá conter também linguagens focadas na apresentação do site para o usuário (javascript, css e afins).

#### 2.4 React

<p align="justify">O react será utilizado em nossa arquitetura substituindo o papel do template na arquitetura MTV. Ele será executado no browser do cliente, o cliente faz uma solicitação no template (React) e assim uma API Hashing pega uma classe (atributos e afins), transforma num arquivo JSON e depois envia para o back-end (Django).

![Diagrama de arquitetura com o React](imagem/arquiteturaMTV-react.png)
<center> <strong>Imagem 1.1 - </strong> Representação da arquitetura que será adotada no projeto </center>
<center> Fonte: Fundamentos de Django: Mini curso gratuito </center>


### 3. Metas e Restrições de Arquitetura

<table style="width:100%">
  <tr>
    <td align="center"><b>Metas</b></td>
    <td align="left">A aplicação deve ser eficiente e atender bem aos recursos do sistema e uma das metas da arquitetura é conseguir responder às requisições rapidamente. Além disso, atender a requisitos não funcionais como facilidade de manutenção, estruturando o código de maneira organizada, faz parte dos propósitos do sistema para que a manutenção aconteça de forma mais versátil. </td>
  </tr>
  <tr>
    <td align="center"><b>Restrições de Arquitetura</b></td>
    <td align="left">O software será funcional em navegadores que possuem acesso à internet. Será utilizado um ambiente virtual (Virtualenv), com o Python 3.5 e Django 1.10.6, juntamente com o framework REACT.js, para construção da interface.  Além disso, será adotado como ferramenta para o banco de dados o PostgreSQL e SQLite localmente.</td>
  </tr>
  </table>

### 4. Visão de Casos de Uso
#### 4.1 Atores

| Atores | Descrição |
|:----:|---------|
| Jogador | O jogador consumirá os serviços providos pela plataforma e alimentará a plataforma com comentários, avaliações e relatos de bugs dos jogos. |
| Administrador |  O administrador irá gerenciar os jogos, manterá o perfil de administrador da plataforma, além de poder consumir os serviços da plataforma e poder fazer avaliações e relatos dos bugs dos jogos.|
| Verificador | O verificador irá inspecionar o jogo baixado e exibir um selo de segurança.|
| OAoth API |O OAuth autorizará o acesso das informações do jogador os identificando sem requisitar senhas e autenticará o jogador para avaliar e comentar jogos.|

#### 4.2 Diagrama de Casos de Uso

![Diagrama de Casos de Uso](imagem/diagrama-UC.png)
<center> <strong>Imagem 2 - </strong> Diagrama de
 Casos de Uso </center>



#### 4.3 Descrição dos Casos de Uso

| Caso de Uso | Descrição |
|:----:|---------|
| UC01: Manter perfil de administrador| Criação, exclusão, edição de um usuário administrador, que são os únicos usuários com autenticação feito pela plataforma. |
| UC02: Gerenciar Jogo| Criação, exclusão, edição de um usuário administrador, que são os únicos usuários com autenticação feito pela plataforma. |
| UC03: Logar no sistema| Reconhece perfil de usuário administrador já cadastrado no sistema disponibilizando permissões. |
| UC04: Reportar bug| Informa ao sistema, por parte do usuario, de algum problema encontrado no jogo.|
| UC05: Visualizar jogo| Visualização de jogo, por parte do usuario, que estejam na base de dados do sistema. |
| UC06: Avaliar Jogo| Avaliacao de jogo, por parte do usuario, que esteja na base de dados do sistema.|
| UC07: Comentar jogo| Comentar jogo, por parte do usuario, que esteja na base de dados do sistema.|
| UC08: Autenticar com rede externa| Autentica o perfil do usuario com a rede externa correspondente. |
| UC09: Baixar jogo| Baixa jogo, por parte do usuário, que esteja na base de dados do sistema. |
| UC10: Buscar jogo| Pesquisa por um jogo, por parte do usuário, que esteja na base de dados do sistema. |

### 5. Visão Lógica

<p align="justify">A Plataforma de Jogos da UnB utiliza a base da arquitetura MTV (com o template gerenciado pelo framework React) e design responsivo, em que o site se adapta ao browser do usuário, ou seja, todos os tipos de usuários podem acessar os dados a partir do navegador. Os dois tipos de usuários, quando realizarem acesso ao site, terão contato com a view, que realizará uma requisição, executando as ações lógicas.

#### 5.1 Visão Geral

![Visão Geral da Lógica](imagem/imagem-visaogeral5.png)
<center><strong>Imagem 3 - </strong> Diagrama da lógica de visão </center>

#### 5.2 Pacotes de Design Significativos do Ponto de Vista da Arquitetura

![Diagrama de Pacotes](imagem/class_diagram.png)
<center><strong>Imagem 4 - </strong> Diagrama de pacotes </center>

### 6. Visão de Implementação

#### 6.1 Visão Geral

<p align="justify">Como dito anteriormente, será adotado um sistema de arquitetura em camadas, especificamente o MTV (Model, Template, View), própria do framework Django, mas que segue, basicamente, o mesmo padrão do sistema MVC. A separação por camadas, que tal arquitetura propõe, tem por objetivo o desacoplamento da lógica entre elas, de forma que se tornem independentes, no sentido de que cada uma delas pode ser modificada sem alterar o funcionamento das outras. Além disso, essa arquitetura também facilita a modularidade do sistema.
Na arquitetura MTV, o próprio framework é quem funciona como controlador da arquitetura MTV. Dessa forma, o mesmo se torna responsável pelo funcionamento do sistema. Além de models, templates e views, o framework Django também possui o URL Dispatcher, os middlewares e os handlers, que são tratados como “Controllers”, conforme esquematizado nas imagens abaixo.

![Diagrama de Pacotes](imagem/implementation-image.png)<br>
<strong>Imagem 5 - </strong> Arquitetura MTV do Django<br>
Fonte: http://blog.chattyhive.com/wp-content/uploads/2014/01/Django_mvc.png

#### 6.2 Camadas

##### 6.2.1 Model

<p align="justify">Nesta camada são descritas as classes que definirão as tabelas do banco de dados, representando as entidades de domínio e que, por isso, tem comunicação direta com os mecanismos de persistência no banco de dados. Sendo assim, é na camada Model onde está tudo o que se refere aos dados: como acessá-los, como validá-los, seus comportamentos e os relacionamentos entre si. É onde são escritas as regras de negócio para acesso às informações, as regras para os eventos (delete, save, etc) para cada modelo e, também, regras genéricas para eventos comuns a vários modelos (sinais). Em outras palavras, toda a lógica de manipulação das informações, nesse caso, contidas no banco de dados, estará nesta camada.

##### 6.2.2 Template

<p align="justify">A camada Template é a mais externa da aplicação, resumindo-se à interface do usuário. Ela define como os dados vindos das camadas inferiores (View e Model) serão apresentados.
Neste projeto, essa camada será substituída/consumida pela biblioteca Javascript React, além de outra(s) biblioteca(s), pacote(s) e/ou módulo(s) que se faça(m) necessário(s) -- integradas ao React, por meio das quais toda a interface da aplicação será implementada.

##### 6.2.3 View

<p align="justify">Na camada View, são definidas as regras de negócio e as regras de apresentação do sistema. Contém a lógica que acessa as Models e as direciona para os Templates apropriados. Pode-se dizer que esta camada funciona como uma ponte entre models e templates, comunicando-as, e devolvendo os dados obtidos pela model à interface do usuário.

##### 6.2.4 Serializers

<p align="justify">Uma das funcionalidades do framework Django Rest, é a possibilidade de se criar APIs de comunicação entre as camadas internas da aplicação e/ou mecanismos externos à aplicação. Neste projeto, utilizar-se-á tal funcionalidade do Django Rest Framework para criação de APIs, de forma que todos as requisições realizadas pela interface gráfica, também sejam possíveis por linha de comando. Para tal, a funcionalidade de ‘Serialization’ será utilizada para converter os dados armazenados em querysets e/ou tabelas SQL (instâncias das Models) em tipos de dados nativos do Python, para então serem facilmente renderizados em JSON, XML ou outros tipos de conteúdos, ou vice-versa.

### 7. Tamanho e Desempenho

<p align="justify">Por se tratar de uma plataforma web em que os objetivos principais são servir para a divulgação e hospedagem de jogos produzidos na universidade e que inicialmente não está prevista uma grande quantidade de acessos e nem processamento de um grande volume de dados, não será necessário ser muito exigente com relação ao hardware para a hospedagem da plataforma.
Com relação ao acesso, a arquitetura foi escolhida de forma que a plataforma tenha mecanismos de armazenamento, navegação, busca e modificação de jogos suficientemente eficientes para atender à quantidade de pacotes disponibilizados e às requisições de download e upload até em hardwares menos poderosos, como smartphones e tablets.
Um ponto a ressaltar é que a eficiência na transferência desses arquivos é influenciada, também, pela velocidade da conexão do usuário com a internet e à disponibilidade do servidor.

### 8. Qualidade

<p align="justify">O uso da arquitetura MTV, que é necessária devido à utilização do framework Django, propõe uma maneira de organização das camadas da aplicação que as tornam mais independentes e torna o código mais compreensível e manutenível.
Aliado à isso, a arquitetura foi planejada de forma que fossem usadas tecnologias diferentes para o front-end e o back-end, de certa forma personalizando o MVT. Essa modularização causa um desacoplamento do código facilitando futuras trocas ou atualizações de tecnologia, além de também tornar a plataforma mais manutenível.
A tecnologia escolhida para lidar com o front-end foi a biblioteca React , que tem como foco a elaboração da parte visual da plataforma. Entre suas vantagens está  o uso do Virtual DOM, que promove ganhos no desempenho da plataforma no navegador porque otimiza o processo de modificação do DOM, alterando apenas os dados de interesse.
Optar pela utilização do React permite também a criação de componentes pequenos e reutilizáveis, o que trará uma simplificação nas atividades do projeto, resultando numa maior agilidade e consequentemente o desenvolvimento de mais funcionalidades para a aplicação durante o mesmo período de trabalho e melhora na qualidade geral do produto.
