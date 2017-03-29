---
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

----------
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

<p align="justify">Este documento apresenta uma visão geral e abrangente da arquitetura do sistema, além de utilizar uma série de visões arquiteturais diferentes para ilustrar os diversos aspectos do sistema. Sua intenção é capturar e transmitir as decisões significativas do ponto de vista da arquitetura que foram tomadas em relação ao sistema.

#### 1.2 Escopo

<p align="justify">A Plataforma de Jogos da UnB  tem como foco solucionar problemas enfrentados pelos alunos e professores da UnB relacionados às disciplinas de desenvolvimento de jogos, os quais são entregues ao final da disciplina. Dentre os problemas atualmente enfrentados, temos a ausência de um local ideal para disponibilização desses jogos e a consequente falta de divulgação dos mesmos. Dessa forma, este documento rege os paradigmas arquiteturais que serão aplicados no software, além de dar uma visão abrangente do comportamento da Plataforma de Jogos da UnB, explorando seus aspectos e peculiaridades e explicitando as tecnologias utilizadas.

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
![](imagem/arquiteturaMVT.png)

#### 2.1 Model

<p align="justify">As models do MVC e do MTV possuem responsabilidades equivalentes. Cada classe da Model se compara a uma tabela do banco de dados, enquanto as instâncias dessas classes, representam os registros dessas tabelas. Para adicionar valores ao banco, é necessário apenas defini-los nas variáveis correspondentes. Nesta camada se encontram especificações a respeito dos dados (como validar, acessar, comportamentos e as relações entre os dados).

#### 2.2 View

<p align="justify">Tendo como base a documentação do Django, a view descreve os dados que serão apresentados ao usuário. Não necessariamente a aparência dos dados, mas quais dados serão apresentados. A view descreve os dados que você (usuário) vê, não como você vê.
Dessa forma, no Django, uma "view" é a  função de callback do Python (retorno de chamada para uma URL em particular), que descreve quais dados serão apresentados (despache/renderização dos displays). Além de ser a camada que aplica as regras de negócios. Enfim, toda parte de controle.

#### 2.3 Template

<p align="justify">O template é um arquivo HTML mesclado com Django Template Language (Linguagem de Template do Django -  DTL). Essa camada tem como função retornar para o usuário a interface visual do programa, que poderá conter também linguagens focadas na apresentação do site para o usuário (javascript, css e afins).

#### 2.4 React

<p align="justify">O react será utilizado em nossa arquitetura substituindo o papel do template na arquitetura MTV. Ele será executado no browser do cliente, o cliente faz uma solicitação no template (React) e assim uma API Hashing pega uma classe (atributos e afins), transforma num arquivo JSON e depois envia para o back-end (Django).

![](imagem/react.png)

### 3. Metas e Restrições de Arquitetura

<table style="width:100%">
  <tr>
    <td align="center"><b>Metas</b></td>
    <td align="left">A aplicação deve ser eficiente e atender bem aos recursos do sistema e uma das metas da arquitetura é conseguir responder às requisições rapidamente. Além disso, atender a requisitos não funcionais como facilidade de manutenção, estruturando o código de maneira organizada, faz parte dos propósitos do sistema para que a manutenção aconteça de forma mais versátil. </td>
  </tr>
  <tr>
    <td align="center"><b>Restrições de Arquitetura</b></td>
    <td align="left">O software será funcional em navegadores que possuem acesso à internet. Será utilizado um ambiente virtual (Virtualenv), com o Python 3 e Django 1.10.6, juntamente com o framework REACT.js, para construção da interface.  Além disso, será adotado como ferramenta para o banco de dados o PostgreSQL e SQLite localmente.</td>
  </tr>
  </table>

### 4. Visão de Casos de Uso
#### 4.1 Atores

| Atores | Descrição |
|:----:|---------|
| Jogador |  |
| Administrador |  |

#### 4.2 Diagrama de Casos de Uso
#### 4.3 Descrição dos Casos de Uso

| Caso de Uso | Descrição |
|:----:|---------|
| UC01: Manter perfil de administrador|  |
| UC02: Gerenciar Jogo|  |
| UC03: Logar no sistema|  |
| UC04: Reportar bug|  |
| UC05: Visualizar jogo|  |
| UC06: Avaliar Jogo|  |
| UC07: Comentar jogo|  |
| UC08: Autenticar com rede externa|  |
| UC09: Baixar jogo|  |
| UC10: Buscar jogo|  | |

### 5. Visão Lógica

<p align="justify">A Plataforma de Jogos da UnB utiliza a base da arquitetura MTV (com o template gerenciado pelo framework React) e design responsivo, em que o site se adapta ao browser do usuário, ou seja, todos os tipos de usuários podem acessar os dados a partir do navegador. Os dois tipos de usuários, quando realizarem acesso ao site, terão contato com a view, que realizará uma requisição, executando as ações lógicas.

#### 5.1 Visão Geral

![Visão Geral da Lógica](imagem/imagem-visaogeral5.png)
